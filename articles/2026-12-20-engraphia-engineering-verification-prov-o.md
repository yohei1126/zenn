---
title: "ReqIF・STEP AP242・CalculiX を完全オフラインで検証し、W3C PROV-O で根拠をつなぐ engraphia の設計"
emoji: "🔗"
type: "tech"
topics: ["rust", "ontology", "graph", "cae", "provenance"]
published: false
---

ReqIF の要件定義、STEP AP242 の CAD 製品構造、CalculiX の CAE 解析結果は、それぞれ別ファイル・別 ID で存在します。この 3 種をそのまま LLM に渡して「この要件は満たしているか」と尋ねると、ID の推測結合や根拠のたどれない合否判定が混入します。

そこで、明示マッピングと LinkML オントロジーで異種 3 ファイルを組込みグラフデータベース Relate に格納し、固定の Intent JSON から `ontographia`（commit `f354418a`）が決定論的に生成した Cypher 25 クエリを実行したうえで、合否判定（`pass` / `fail` / `not_evaluated`）と 2 系統の W3C PROV-O 来歴グラフの結合までを完全オフラインで通す `engraphia`（commit `5ca98a74`、Epic #1 / #2〜#7 完了時点）を Rust で実装しました。

## 異種 3 ファイルから結合 PROV-O までの全体構成

`engraphia` は外部 API や常駐データベースに依存せず、1 コマンドの実行で回答 JSON と結合済みの RDF Turtle を出力します。処理の各段階は決定論的に設計されており、同じ入力ファイルとオプションを与えればバイト単位で同一の結果を返します。

```html-embed
<style>
  .eng-flow {
    --bg: #f8fafc;
    --card: #ffffff;
    --border: #cbd5e1;
    --text: #0f172a;
    --muted: #475569;
    --accent: #0f766e;
    --accent-bg: #f0fdfa;
    --arrow: #64748b;
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", sans-serif;
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px;
    color: var(--text);
    box-sizing: border-box;
    width: 100%;
  }
  [data-theme="dark"] .eng-flow {
    --bg: #0f172a;
    --card: #1e293b;
    --border: #334155;
    --text: #f1f5f9;
    --muted: #94a3b8;
    --accent: #2dd4bf;
    --accent-bg: #134e4a;
    --arrow: #94a3b8;
  }
  .eng-flow-title {
    font-size: 13px;
    font-weight: 700;
    margin: 0 0 12px;
    color: var(--text);
  }
  .eng-grid {
    display: flex;
    align-items: stretch;
    gap: 8px;
  }
  .eng-step {
    flex: 1;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px;
    font-size: 12px;
    line-height: 1.45;
  }
  .eng-step.highlight {
    border-color: var(--accent);
    background: var(--accent-bg);
  }
  .eng-step-num {
    font-size: 11px;
    font-weight: 700;
    color: var(--accent);
    margin-bottom: 4px;
  }
  .eng-step-name {
    font-weight: 700;
    margin-bottom: 4px;
  }
  .eng-step-desc {
    color: var(--muted);
    font-size: 12px;
  }
  .eng-arrow {
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--arrow);
    font-size: 16px;
    font-weight: 700;
    flex-shrink: 0;
  }
  .eng-foot {
    margin-top: 10px;
    font-size: 12px;
    color: var(--muted);
    border-top: 1px dashed var(--border);
    padding-top: 8px;
  }
  @media (max-width: 640px) {
    .eng-grid {
      flex-direction: column;
      gap: 6px;
    }
    .eng-arrow {
      transform: rotate(90deg);
      font-size: 14px;
      height: 16px;
    }
  }
</style>
<div class="eng-flow" role="img" aria-label="engraphia のオフライン検証パイプライン">
  <div class="eng-flow-title">engraphia オフライン検証パイプライン（commit 5ca98a74）</div>
  <div class="eng-grid">
    <div class="eng-step">
      <div class="eng-step-num">1. 入力と明示結合</div>
      <div class="eng-step-name">3 形式 + mapping</div>
      <div class="eng-step-desc">STEP AP242 / ReqIF / CalculiX と SHA-256 付き <code>mapping.json</code></div>
    </div>
    <div class="eng-arrow" aria-hidden="true">→</div>
    <div class="eng-step">
      <div class="eng-step-num">2. グラフ化</div>
      <div class="eng-step-name">LinkML + Relate</div>
      <div class="eng-step-desc">スキーマ拘束し、全ノード・辺に元ファイルと SHA-256 を保持</div>
    </div>
    <div class="eng-arrow" aria-hidden="true">→</div>
    <div class="eng-step">
      <div class="eng-step-num">3. 決定論的クエリ</div>
      <div class="eng-step-name">Intent + ontographia</div>
      <div class="eng-step-desc">3 本の Intent JSON から <code>$param_0</code> バインドの Cypher 25 を生成</div>
    </div>
    <div class="eng-arrow" aria-hidden="true">→</div>
    <div class="eng-step highlight">
      <div class="eng-step-num">4. 判定と来歴結合</div>
      <div class="eng-step-name">Verdict + PROV-O</div>
      <div class="eng-step-desc">Rust で合否判定し <code>--prov-joined</code> で両グラフを 1 本に結合</div>
    </div>
  </div>
  <div class="eng-foot">外部通信なし・LLM 呼び出しなし。欠落リンクは推測せず <code>UnlinkedReport</code> と <code>not_evaluated</code> で明示します。</div>
</div>
```

依存しているリポジトリと参照コミットは次の 2 本です。

- `edgesentry/engraphia`: `5ca98a747276eb1435af0b2268d54b04df9a0535`（`main`、#2〜#7 完了時点）
- `edgesentry/ontographia`: `f354418ae65a25d0e912591d5d41e70ed8c1bfb3`（`engraphia` の `Cargo.toml` / `Cargo.lock` でピン留め、`ontographia#231` のクエリ来歴を含む）

なお、来歴 IRI の一部には `priora_snapshot_iri` や `priora_node_iri` といった `ontographia-core::prov` が提供する共通命名規約を使います。

## 異種 3 ファイルのパースと明示マッピングの設計

`engraphia` のサンプルデータはすべて自作または自己生成のファイルで、ライセンスは Apache-2.0、`samples/manifest.json` に全 6 ファイルの `source`・`license`・`sha256` を記録しています。

| ファイル | 形式 | パーサー / 生成元 | SHA-256（先頭 12 桁） |
| --- | --- | --- | --- |
| `samples/step/bracket_assembly.step` | STEP AP242 (ISO 10303-21) | `ruststep`（手書きサンプル） | `adfc524fe6ad` |
| `samples/reqif/bracket_requirements.reqif` | ReqIF 1.0 | `reqrs`（手書きサンプル） | `6c68dc10d0df` |
| `samples/calculix/plate.inp` | CalculiX 入力デック | 自作パーサー（手書きサンプル） | `cca70dc6b21b` |
| `samples/calculix/plate.dat` | CalculiX テキスト結果 | CalculiX 2.24 で生成（CI 外） | `a3222dced6df` |
| `samples/calculix/plate.frd` | CalculiX 結果ファイル | CalculiX 2.24 で生成（CI 外） | `9a7f9b4512a9` |
| `samples/mapping.json` | 結合識別子の明示定義 | `serde_json`（手書きサンプル） | `91d0266149bd` |

### CalculiX 生成条件の記録と再現性

CI 上では CalculiX（`ccx`）を実行しません。代わりに、生成済みの `.dat` と `.frd` をリポジトリにコミットし、ソルバー条件を `samples/manifest.json` の `calculix_generation` に残しています。

- 対象モデル: 片持ち板 `100 x 10 x 5 mm`、`C3D8` 要素 4 個、節点 20 個（単位系 `mm, N, MPa`）
- 材料・境界条件: `STEEL`（`E = 210000 MPa`、`nu = 0.3`）、`NSET FIXED`（節点 1, 6, 11, 16）の自由度 1〜3 を固定、`NSET TIP`（節点 5, 10, 15, 20）に `-z` 方向へ合計 `-100 N`（1 節点あたり `-25 N`）の集中荷重
- 実行結果の再現性: `.dat` は再生成してもバイト単位で一致します。一方、`.frd` のヘッダには実行日時が入るため、再生成すると数値が同一でも SHA-256 が変化する点を `result_note` に明記しています。

`plate.dat` の `TIP` 節点変位（`vx = ±5.260949E-03`、`vy = ±6.753911E-06`、`vz = -1.404739E-01 mm`）から計算される最大変位ノルムは `0.14057238068413694 mm` です。

### ID の推測結合を禁じ、`mapping.json` で明示する理由

STEP・ReqIF・CalculiX の 3 形式には、互いを参照する共通 ID が存在しません。たとえば STEP の板部品は `PRODUCT` エンティティ `#20`（`ENG-PLATE`）、ReqIF の要件は `SPEC-OBJECT` の `ENG-REQ-001`、CalculiX の解析ケースは `*HEADING` と `.frd` の `1U` ヘッダにある `ENG-CCX-PLATE-STATIC-001` です。

もし文字列の類似度や LLM による推測でこれらをつなぐと、似た名前の別部品や別解析ケースを誤結合しても外部から気づけません。そこで `engraphia` では、**入力ファイル内に書かれていない関係（`applies_to` / `analyzes` / `verifies`）は `samples/mapping.json` のみに記述する**方針を採っています。

グラフ構築時には、入力ファイル由来の辺（`has_part` / `has_attribute` / `has_boundary_condition`）にはその元ファイルのパス・内部識別子・SHA-256 を、`mapping.json` 由来の辺には `samples/mapping.json`・決定論的なエントリ識別子・同ファイルの SHA-256 を格納します。

この設計は欠落データの扱いにもそのまま反映されます。リブ部品 `ENG-RIB`（`#30`）に適用される要件 `ENG-REQ-003` は、閾値（`MaxDisplacementMm`）も検証用の解析ケース（`analysis_verifies_requirement`）も持ちません。`engraphia` はこれを推測で補完したり黙って `pass` / `fail` に倒したりせず、グラフ構築時の `UnlinkedReport` と回答時の `not_evaluated` として出力します。

## オントロジー拘束クエリと決定論的な合否判定

データモデル全体は `ontology/engineering.linkml.yaml` で定義し、`ontographia-adapters` の LinkML アダプタで読み込みます。定義されているクラスは 6 種（`Assembly`、`Part`、`PartAttribute`、`Requirement`、`Analysis`、`BoundaryCondition`）、関係は 6 種（`has_part`、`has_attribute`、`applies_to`、`analyzes`、`verifies`、`has_boundary_condition`）です。すべてのクラスと関係に `source_file`・`source_identifier`・`source_sha256` の必須プロパティを持たせています。

### 3 本の固定 Intent JSON と Cypher 25 コンパイル

グラフの検索には LLM による自由記述の Cypher 生成を使わず、`intents/` に置いた 3 本の固定 Intent JSON を使います。

- `intents/requirement_by_id.json`: `Requirement` ノード 1 件の閾値と出典情報を取得
- `intents/parts_for_requirement.json`: `applies_to`（外向き）を辿り、対象 `Part` を取得
- `intents/analyses_verifying_requirement.json`: `verifies`（内向き）を辿り、検証する `Analysis` の最大変位と出典情報を取得

各 Intent JSON のフィルタ値はプレースホルダ `"$requirement_id"` になっており、`src/intent_query.rs` が実行時に引数へ差し替えたうえで、`ontographia-core` の `validate_intent` → `build_ast` → `emit_query(Dialect::Cypher25, ...)` を通します。スキーマに存在しないクラス名やプロパティ名が混入していれば、Relate に渡る前の検証段階でエラーになります。

`analyses_verifying_requirement.json` を `ENG-REQ-001` でコンパイルすると、次のパラメータバインド付き Cypher 25 クエリが生成されます（後述の `--prov-joined` 出力の `otg:cypher` より抜粋）。

```cypher
CYPHER 25
MATCH (requirement:Requirement)<-[:verifies]-(analysis:Analysis)
FILTER requirement.id = $param_0
RETURN requirement.id AS requirement_id, requirement.max_displacement_mm AS requirement_max_displacement_mm, requirement.source_file AS requirement_source_file, requirement.source_identifier AS requirement_source_identifier, requirement.source_sha256 AS requirement_source_sha256, analysis.id AS analysis_id, analysis.maximum_displacement_mm AS analysis_maximum_displacement_mm, analysis.source_file AS analysis_source_file, analysis.source_identifier AS analysis_source_identifier, analysis.source_sha256 AS analysis_source_sha256
ORDER BY analysis.id ASC
```

このクエリを `$param_0 = "ENG-REQ-001"` とともに組込みのインメモリ Relate へ渡して実行します。

### 閾値比較を Rust コードに残した理由

数値の大小比較や `NaN` / `Infinity` のチェックを LLM やクエリ文字列に委ねると、丸め誤差や例外ケースの扱いが不透明になります。`src/verdict.rs` の `verdict_for_analysis` と `evaluate_requirement_verdict` では、閾値と解析最大変位が有限数値であることを確認したうえで、`maximum_displacement_mm <= threshold` なら `pass`、超過なら `fail`、閾値または検証解析の欠落および非有限値なら理由文字列付きの `not_evaluated` を返します。

複数解析が紐づく場合は、1 件でも `fail` があれば全体の `overall_verdict` を `fail` にし、次に `not_evaluated`、すべて `pass` のときだけ `pass` とします。

### 3 要件の実測 CLI 出力

`engraphia`（`5ca98a74`）をオフライン実行して得られた 3 件の JSON 出力は次のとおりです（いずれも `tests/expected/` とバイト一致を確認済み）。

まず閾値 `0.20 mm` の `ENG-REQ-001` です。最大変位 `0.14057238068413694 mm` が閾値以下のため `pass` になります。

```json
{
  "requirement": {
    "id": "ENG-REQ-001",
    "max_displacement_mm": 0.2,
    "source": {
      "source_file": "samples/reqif/bracket_requirements.reqif",
      "source_identifier": "ENG-REQ-001",
      "source_sha256": "6c68dc10d0df0f38b1fb087206f5670bf68e6e093828c78c0095ade1a689e819"
    }
  },
  "parts": [
    {
      "part_id": "ENG-PLATE",
      "requirement_max_displacement_mm": 0.2,
      "source": {
        "source_file": "samples/step/bracket_assembly.step",
        "source_identifier": "#20",
        "source_sha256": "adfc524fe6ad2d52f1f93502e35cfc5f9c747d93f82cfe145b02bf2164fe11ac"
      }
    }
  ],
  "analyses": [
    {
      "analysis_id": "ENG-CCX-PLATE-STATIC-001",
      "maximum_displacement_mm": 0.14057238068413694,
      "requirement_max_displacement_mm": 0.2,
      "source": {
        "source_file": "samples/calculix/plate.inp",
        "source_identifier": "ENG-CCX-PLATE-STATIC-001",
        "source_sha256": "cca70dc6b21b2f381ea718391a3bbc4bdfeebc3a1ea584599e15c250e8265bf0"
      },
      "verdict": "pass"
    }
  ],
  "overall_verdict": "pass"
}
```

次に閾値 `0.10 mm` の `ENG-REQ-002` です。同じ解析ケースを参照しながら閾値を超えるため `fail` になります。

```json
{
  "requirement": {
    "id": "ENG-REQ-002",
    "max_displacement_mm": 0.1,
    "source": {
      "source_file": "samples/reqif/bracket_requirements.reqif",
      "source_identifier": "ENG-REQ-002",
      "source_sha256": "6c68dc10d0df0f38b1fb087206f5670bf68e6e093828c78c0095ade1a689e819"
    }
  },
  "parts": [
    {
      "part_id": "ENG-PLATE",
      "requirement_max_displacement_mm": 0.1,
      "source": {
        "source_file": "samples/step/bracket_assembly.step",
        "source_identifier": "#20",
        "source_sha256": "adfc524fe6ad2d52f1f93502e35cfc5f9c747d93f82cfe145b02bf2164fe11ac"
      }
    }
  ],
  "analyses": [
    {
      "analysis_id": "ENG-CCX-PLATE-STATIC-001",
      "maximum_displacement_mm": 0.14057238068413694,
      "requirement_max_displacement_mm": 0.1,
      "source": {
        "source_file": "samples/calculix/plate.inp",
        "source_identifier": "ENG-CCX-PLATE-STATIC-001",
        "source_sha256": "cca70dc6b21b2f381ea718391a3bbc4bdfeebc3a1ea584599e15c250e8265bf0"
      },
      "verdict": "fail"
    }
  ],
  "overall_verdict": "fail"
}
```

最後に、閾値も検証解析も持たない `ENG-REQ-003` です。`analyses` は空配列になり、理由文字列とともに `not_evaluated` が返ります。

```json
{
  "requirement": {
    "id": "ENG-REQ-003",
    "max_displacement_mm": null,
    "source": {
      "source_file": "samples/reqif/bracket_requirements.reqif",
      "source_identifier": "ENG-REQ-003",
      "source_sha256": "6c68dc10d0df0f38b1fb087206f5670bf68e6e093828c78c0095ade1a689e819"
    }
  },
  "parts": [
    {
      "part_id": "ENG-RIB",
      "requirement_max_displacement_mm": null,
      "source": {
        "source_file": "samples/step/bracket_assembly.step",
        "source_identifier": "#30",
        "source_sha256": "adfc524fe6ad2d52f1f93502e35cfc5f9c747d93f82cfe145b02bf2164fe11ac"
      }
    }
  ],
  "analyses": [],
  "overall_verdict": {
    "not_evaluated": {
      "reason": "requirement has no max_displacement_mm threshold and no verifying analysis"
    }
  }
}
```

## 2 つの W3C PROV-O グラフの 1:1 結合

`engraphia` の #6 では、入力ファイルと合否判定を結ぶ W3C PROV-O グラフを出力できるようにしました。続く #7 では、`ontographia`（`f354418a`、#231）が追加したクエリ単位の W3C PROV-O 来歴を `--prov-joined` で 1 本の RDF Turtle に結合しています。

2 つのグラフが担う範囲は次のとおりです。

- **`engraphia` 側の来歴**: 元ファイル（`engraphia:filePath` / `engraphia:sha256`）→ 各ノード（要件・部品・解析）→ `#evaluation` アクティビティ → `#verdict` エンティティ（`engraphia:verdict`）
- **`ontographia` 側の来歴**: 3 本のクエリ実行それぞれについて、`#intent`（`otg:contentJson` / `otg:contentHash`）→ `#validation`（`otg:validationStatus`）→ `#query`（`otg:cypher` / `otg:parametersJson`）→ `#execution` → `#answer`（`otg:contentHash` / `otg:rowCount`）

```mermaid
flowchart LR
  subgraph ENGRAPHIA["engraphia 側来歴 (#6)"]
    File["元ファイル\n(STEP / ReqIF / plate.inp)"]
    Node["共通ノード IRI\npriora_node_iri(...)"]
    Eval["#evaluation\n(prov:Activity)"]
    Verdict["#verdict\n(engraphia:verdict)"]
    Node -->|"prov:wasDerivedFrom"| File
    Eval -->|"prov:used"| Node
    Verdict -->|"prov:wasGeneratedBy"| Eval
  end

  subgraph OTG["ontographia 側来歴 (#231)"]
    Intent["#intent\n(otg:contentJson)"]
    Val["#validation\n(otg:validationStatus)"]
    Query["#query\n(otg:cypher)"]
    Exec["#execution\n(prov:Activity)"]
    Ans["#answer\n(otg:contentHash)"]
    Val -.->|"validation-activity 経由"| Intent
    Query -->|"prov:wasDerivedFrom"| Val
    Exec -->|"prov:used"| Query
    Ans -->|"prov:wasGeneratedBy"| Exec
  end

  Eval -->|"prov:used"| Ans
  Verdict -->|"prov:wasDerivedFrom"| Ans
  Exec -->|"prov:used"| Node
```

結合の仕組みはシンプルです。`src/prov.rs` が `ontographia-core::prov` の `priora_snapshot_iri` と `priora_node_iri` をそのまま呼び出して共通の IRI を作り、`src/query_prov.rs` の `emit_joined_provenance` が `src/turtle_merge.rs` を使って 2 つのグラフを `BTreeMap` / `BTreeSet` ベースの単一グラフへマージします。そのうえで、各クエリの `#answer` IRI に対して `#evaluation` から `prov:used`、`#verdict` から `prov:wasDerivedFrom` を張ります。

また、来歴出力時に `ontographia` 側で再検証した Cypher 文字列が Relate で実際に実行した Cypher 文字列と一致するかを確認しており、食い違いがあればエラーで停止します。

### 実測した結合 Turtle の抜粋（`ENG-REQ-001`）

`--prov-joined --generated-at 2026-12-20T00:00:00Z` を付けて実行すると、212 行・22,057 バイトの Turtle が出力されます（`rio_turtle` でのパースおよび重複トリプルなしを `tests/joined_provenance.rs` で検証済み）。以下は `#evaluation`、`#verdict`、および `analyses_verifying_requirement.json` に対応する 1 クエリ分の抜粋です。

```turtle
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix otg: <https://edgesentry.io/ontographia/ontology/provenance#> .
@prefix engraphia: <https://edgesentry.io/engraphia/ontology/provenance#> .

<https://edgesentry.io/engraphia/provenance/snapshots/engraphia-samples/requirements/ENG-REQ-001#evaluation> a prov:Activity ;
    prov:used <https://edgesentry.io/ontographia/provenance/queries/sha256-0beacb42192754ed1157b9958dcfac9381391c594a367722eb8be7d9db2ecf54#answer>,
        <https://edgesentry.io/ontographia/provenance/queries/sha256-307df0206280b62b7ede5f2e0c643d9eabf1e734352831258a4eed88b50adc99#answer>,
        <https://edgesentry.io/ontographia/provenance/queries/sha256-362ef6aaddebde5d230efa7aebe7666f4c92be94d7991ff779190f3a1e400431#answer>,
        <https://edgesentry.io/priora/ontology/lineage/snapshots/engraphia-samples/nodes/ENG-CCX-PLATE-STATIC-001>,
        <https://edgesentry.io/priora/ontology/lineage/snapshots/engraphia-samples/nodes/ENG-PLATE>,
        <https://edgesentry.io/priora/ontology/lineage/snapshots/engraphia-samples/nodes/ENG-REQ-001>,
        <https://edgesentry.io/priora/ontology/lineage/snapshots/engraphia-samples> ;
    prov:wasAssociatedWith <https://edgesentry.io/engraphia/tools/engraphia/0.1.0> .

<https://edgesentry.io/engraphia/provenance/snapshots/engraphia-samples/requirements/ENG-REQ-001#verdict> a prov:Entity ;
    dcterms:identifier "ENG-REQ-001:verdict" ;
    engraphia:verdict "pass" ;
    prov:generatedAtTime "2026-12-20T00:00:00Z"^^xsd:dateTime ;
    prov:wasDerivedFrom <https://edgesentry.io/ontographia/provenance/queries/sha256-0beacb42192754ed1157b9958dcfac9381391c594a367722eb8be7d9db2ecf54#answer>,
        <https://edgesentry.io/ontographia/provenance/queries/sha256-307df0206280b62b7ede5f2e0c643d9eabf1e734352831258a4eed88b50adc99#answer>,
        <https://edgesentry.io/ontographia/provenance/queries/sha256-362ef6aaddebde5d230efa7aebe7666f4c92be94d7991ff779190f3a1e400431#answer>,
        <https://edgesentry.io/priora/ontology/lineage/snapshots/engraphia-samples/nodes/ENG-CCX-PLATE-STATIC-001>,
        <https://edgesentry.io/priora/ontology/lineage/snapshots/engraphia-samples/nodes/ENG-REQ-001> ;
    prov:wasGeneratedBy <https://edgesentry.io/engraphia/provenance/snapshots/engraphia-samples/requirements/ENG-REQ-001#evaluation> .

<https://edgesentry.io/ontographia/provenance/queries/sha256-307df0206280b62b7ede5f2e0c643d9eabf1e734352831258a4eed88b50adc99#query> a prov:Entity ;
    otg:cypher "CYPHER 25\nMATCH (requirement:Requirement)<-[:verifies]-(analysis:Analysis)\nFILTER requirement.id = $param_0\nRETURN requirement.id AS requirement_id, requirement.max_displacement_mm AS requirement_max_displacement_mm, requirement.source_file AS requirement_source_file, requirement.source_identifier AS requirement_source_identifier, requirement.source_sha256 AS requirement_source_sha256, analysis.id AS analysis_id, analysis.maximum_displacement_mm AS analysis_maximum_displacement_mm, analysis.source_file AS analysis_source_file, analysis.source_identifier AS analysis_source_identifier, analysis.source_sha256 AS analysis_source_sha256\nORDER BY analysis.id ASC" ;
    otg:parametersJson "{\"param_0\":\"ENG-REQ-001\"}" ;
    prov:generatedAtTime "2026-12-20T00:00:00Z"^^xsd:dateTime ;
    prov:wasDerivedFrom <https://edgesentry.io/ontographia/provenance/queries/sha256-307df0206280b62b7ede5f2e0c643d9eabf1e734352831258a4eed88b50adc99#validation> .
```

このグラフを辿ることで、`ENG-REQ-001` の `pass` 判定が「どのファイルのどの SHA-256 を読み、どの LinkML スキーマに対してどの Cypher 25 クエリを検証・実行し、何行の結果から判定を出したか」までを 1 本の RDF グラフ内で追跡できます。

## 捨てた選択肢、オフライン検証、現在の限界

設計時に採らなかった選択肢は 2 つあります。

1. LLM による曖昧なエンティティ解決: 「`plate` と `ENG-PLATE` と `ENG-CCX-PLATE-STATIC-001` はたぶん同じ対象」と推測させる設計です。今回は誤結合が判定結果を直接壊すため、`samples/mapping.json` に明示されたリンク以外は接続しない方針にしました。
2. 自由記述の Text2Cypher: 質問文から Cypher を直接生成させる設計です。スキーマ外のラベルや意図しない結合条件が紛れ込んでも検出の手間が大きく、同じ質問でクエリ文字列や結果行数が揺れるため、固定 Intent JSON をオントロジー検証に通してから決定論的にコンパイルする構成を採りました。

### オフラインテストと CI

GitHub Actions（`.github/workflows/ci.yml`）では、`cargo fetch --locked` の後に `cargo build --locked --offline`・`cargo test --locked --offline`・`cargo fmt --check`・`cargo clippy --locked --offline --all-targets -- -D warnings` を実行します。Linux 環境であれば、テスト段階を `unshare -rn cargo test --locked --offline` でネットワーク名前空間ごと切り離して確認することもできます。

今回の記事執筆にあたり、`5ca98a74` をクリーンにチェックアウトした macOS 環境で `cargo test --locked --offline` を実行した結果は **71 テスト全件通過**（失敗 0・無視 0）でした。内訳はユニットテスト 1 件と結合テスト 70 件（`analysis_verdicts` 2、`format_parsers` 11、`identifiers_and_formats` 16、`joined_provenance` 6、`linkml_and_relate` 4、`manifest_integrity` 7、`ontographia_query_verdict` 12、`prov_o_and_cli` 12）です。

### 現在の限界と次の拡張

`5ca98a74` 時点の `engraphia` には、次の制約があります。

- 対象ファイルは最小の自作・自己生成サンプル（STEP / ReqIF / CalculiX の 3 形式、板とリブの 2 部品）です。実規模のマルチボディ CAD アセンブリや数万行の解析メッシュでの性能は未計測です。
- 変位の閾値と解析結果はどちらも mm 単位を前提としています。ReqIF と解析結果で単位が異なるケース（たとえば `um` や `m`）の変換や検証にはまだ対応していません。

次の拡張として、`engraphia#12` で QIF 検査結果（測定実測値）の取り込みと、UCUM v2.3 による単位正規化が計画されています。これが加わると、要件・CAD・CAE 解析・実測検査の 4 形式を単位整合を保ったまま同じ来歴グラフ上で扱えるようになります。

## 手元での再現コマンド

依存クレートをロックファイル通りに取得した後、外部通信なしでテストと CLI 実行を確認できます。

```bash
git clone https://github.com/edgesentry/engraphia.git
cd engraphia
git checkout 5ca98a747276eb1435af0b2268d54b04df9a0535

cargo fetch --locked
cargo test --locked --offline

# 合否判定 JSON の出力（ENG-REQ-001 / ENG-REQ-002 / ENG-REQ-003）
cargo run --offline -- --samples-dir samples --intents-dir intents --requirement ENG-REQ-001
cargo run --offline -- --samples-dir samples --intents-dir intents --requirement ENG-REQ-002
cargo run --offline -- --samples-dir samples --intents-dir intents --requirement ENG-REQ-003

# 結合 W3C PROV-O Turtle の出力
cargo run --offline -- \
  --samples-dir samples \
  --intents-dir intents \
  --requirement ENG-REQ-001 \
  --prov-joined \
  --generated-at 2026-12-20T00:00:00Z
```

リポジトリは [edgesentry/engraphia](https://github.com/edgesentry/engraphia) および [edgesentry/ontographia](https://github.com/edgesentry/ontographia) で公開されています。
