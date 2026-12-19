---
title: "製造業の「認知ボトルネック」を解消するAI検証基盤——Priora × Ontographiaの設計と72問定量評価（第2部）"
emoji: "⚙️"
type: "tech"
topics: ["knowledgegraph", "ontology", "cypher", "llm", "evaluation"]
published: false
---

第 1 部（経営・事業編）では、製造業の設計・開発・品質データを生成 AI と繋ぐ際に起きる 3 つの実務リスク（データ肥大化で手元で動かない／複雑な検索や集計で答えが静かに間違う／存在しない名称を尋ねても「該当 0 件」と返してしまう）を整理しました。また、その対策として公開ロボティクスデータを用い、筆者が Apache 2.0 ライセンスで公開している 2 つの OSS――[edgesentry/priora](https://github.com/edgesentry/priora) と [edgesentry/ontographia](https://github.com/edgesentry/ontographia)――を組み合わせる方向性を示しました。

本記事（第 2 部）では、そのアプローチが数万件規模の実データ上で本当に機能するのかを検証した結果を、エンジニア向けに解説します。単純な全展開や、LLM に Cypher を直接書かせるベースライン方式と最終構成を同一条件で比較し、設計上の判断、実際の入出力ログ、計 72 問の評価結果、そして差がつかなかった点と限界を順に示します。

:::message
本記事は 2 部構成の第 2 部（エンジニア向け技術詳細）です。製造業のデータ分断、2026年版ものづくり白書との接続、クラウド SaaS との役割分担などの事業・設計背景は第 1 部を参照してください。

| パート | 種別 | 主な対象 | 内容 |
|---|---|---|---|
| [第 1 部（経営・事業編）](https://zenn.dev/yohei/articles/2026-12-19-manufacturing-ai-deterministic-core-business) | `idea` | 経営層・事業責任者・PdM | 認知ボトルネック、公開データ選定理由、SaaS との補完関係、検証結果と到達点 |
| **第 2 部（本記事）** | `tech` | エンジニア・アーキテクト | 評価の全体像と再現条件、Priora 圧縮設計、Ontographia 実行例、72 問定量評価と限界 |
:::

## 評価の目的・全体像と再現条件

今回の検証は、第 1 部で挙げた 3 つの課題が数万件規模の実データ上でも解消できるかを、次の 2 段階で確認することを目的としています。

1. **スナップショットの構築・保持（Priora）**: Hugging Face の LeRobot 実データ（`Dataset` 15,866 件）と関連リポジトリをすべてグラフへ展開するベースライン構成と、関係性（Relate）と明細（Parquet）を分ける最終構成で、サイズ・メモリ・構築時間がどう変わるかを比較します。
2. **自然言語からの検索の安全性と精度（Ontographia）**: 同じスキーマテキストと明示拒否規約を与えたうえで、LLM が Cypher を直接生成する方式（`direct_text2cypher`）、Intent JSON から Cypher を決定的生成する方式（`intent_first`）、さらに実データ照合を加えた最終構成（`intent_first+value_linking`）の 3 アームを比較します。評価は 2 つのモデル世代（`gemini-3.8-flash` と `gemini-4-helium`）で、標準 52 問（3 ドメイン）と難問・負例を含むハード評価 20 問（正例 12 問＋負例 8 問）の計 72 問を各 1 回ずつ実行しました。

![評価全体の流れ（Stage 1: Prioraによるスナップショット構築・圧縮検証、Stage 2: Ontographiaによる3アーム・計72問のライブ定量比較）](/images/2026-12-19-evaluation-overview-flow.png)

各ツール（`priora` / `ontographia`）のバージョンはリリース番号ではなく、測定時のフルコミットハッシュで固定しています。詳細な再現条件は次のとおりです。

| 項目 | 値 |
|---|---|
| スナップショット生成（`edgesentry/priora`） | `7531e84decc3e14429b501a744402e93021707c792128673400c53dfe3f69e9b` |
| 既存 52 問のライブ評価（`edgesentry/ontographia`） | `e76b3d24f09a7c30fc73e3760084928a1f0462dd` |
| 既存 52 問の `entity_set_match` 再採点（`edgesentry/ontographia`） | `d5bdf9325a2f8301ae21f8c7dd0a7767ba1ceb9f` |
| ハード評価 20 問の最終ライブ評価（`edgesentry/ontographia`） | `3cb2192acf76df226eccbb7f55294dad396bbf8a` |
| スナップショット ID | `large-20261218`（`priora-static-bundle`） |
| `schema_version` | `schema-sha256:85f0b97b08e528ba6f13af56c972f06b0a207c708db52e609c0bfc6f55c07cdb` |
| 実行エンジン | `relate 1.5.0 (embedded)` |
| 評価モデル | `gemini-3.8-flash`、`gemini-4-helium`（Gemini API、OpenAI 互換エンドポイント） |
| 実行条件 | `temperature=0.0`、各モデル 1 回限りの事前宣言ライブ実行（リトライ・チェリーピックなし）、API エラー 0 件 |
| 公平性条件 | 全ドメイン・全アームで `same_model=True`, `same_settings=True`, `same_schema_text=True` |

各ドメインで両アーム・両モデルへ渡したスキーマテキストの `schema_text_sha256` は完全に一致しています。評価セットは **標準 52 問（3 ドメイン）＋ハード評価 20 問（1 ドメイン）＝計 72 問** の構成です。

- **`lerobot_mujoco`（12 問）**: `sha256:23d253f0e786a554dd2a33833624e10668d8129bdf04b973dd39dbb88d1c3189`
- **`lerobot_mujoco_large`（32 問）/ `lerobot_mujoco_large_hard`（20 問：正例 12 問＋負例 8 問）**: `sha256:2df10dfca923db6db53f6cf94dd39fba2323759d3bee3917053a1cc7a3b5b2bf`（いずれも `large-20261218` 上で同一スキーマを共有）
- **`manufacturing`（8 問）**: `sha256:e3805f7964b0808d6dbcaf2384ae79df30cfc13d1f6810e265ddad71e4b3235b`

内訳: `12 + 32 + 8 = 52 問`（標準）＋ `20 問`（ハード：正例 12・負例 8）＝ **計 72 問**。

## Priora のスナップショット設計と圧縮結果

Hugging Face の LeRobot データセット・モデルおよび GitHub のロボット記述リポジトリを収集し、LinkML オントロジーに従って構築した実スナップショット `large-20261218` の計測結果です。比較対象は、明細までグラフへそのまま投入する全展開ベースラインです。

| 指標 | 全展開ベースライン | 最終構成（役割分担＋明示的省略） |
|---|---:|---:|
| 総バンドルサイズ | 975,462,134 B（約 975.5 MB） | **18,898,770 B（約 18.9 MB、約 52 分の 1）** |
| ノード数 | 1,738,785 | **24,969** |
| エッジ数 | —（OOM のため未完） | **24,955** |
| ビルド時間 | —（11.2 GB で OOM 強制終了） | **7.62 秒** |
| ピーク RSS | 11.2 GB 超（OOM） | **278,040 kB（約 272 MiB）** |
| コールド CLI クエリ | — | **5.41〜6.41 秒**（うち `query --explain` は **0.20 秒**） |

![Prioraスナップショット圧縮比較とRelate/Parquet役割分担](/images/2026-12-19-priora-snapshot-compression-split.png)

最終構成のグラフ内訳と、欠落や黙殺を防ぐための省略・矛盾記録の設計は次のとおりです。

- **ノード内訳（24,969）**: `Dataset` 15,866 / `Task` 7,927 / `Model` 1,072 / `SimulationAsset` 82 / `Robot` 22。
- **エッジ内訳（24,955）**: `has_task` 19,823 / `uses` 4,723 / `derived_from` 353 / `describes` 56。全エッジに出典 URL を保持する `asserting_source` を付与しています。
- **タスク展開の明示的省略**: 1 データセットあたり 50 タスクを超える場合（`MAX_EXPANDED_TASKS_PER_DATASET = 50`）、先頭 N 件だけを中途半端に展開することは避けます。全タスク展開を省略したうえで、`tasks_omitted`（185 件）・`total_tasks`・`tasks_parquet_url` を明示記録し、明細の所在を Parquet 側へ残しています。
- **長大配列の明示的省略**: 2,000 バイトを超える `state_names`（16 件）と `action_names`（1 件）についても、グラフへ埋め込まず省略フラグを明示記録しています。
- **矛盾と収集スキップの分離**: ソース間で食い違った 208 件は黙って丸めず、`conflicts.parquet` に解決状態付きで記録しています。また、収集時の対象外・メタデータ欠損リポジトリを除外した取得スキップは 14,831 件です。

このように関係性・出典は組み込みグラフ（Relate）、膨大な明細・長大配列・矛盾履歴は列指向テーブル（Parquet）へ分けることで、検索可能性と監査可能性を保ったまま約 52 分の 1 に圧縮できます。

## Ontographia の最終アーキテクチャと 3 つの設計判断

評価では、同一のスキーマテキストと同一のプロンプト出力規約（明示拒否規約を含む）を与えたうえで、次の 3 アームを比較しました。

1. **`direct_text2cypher`**: LLM が Cypher クエリを直接生成するベースライン。
2. **`intent_first`**: LLM が構造化 Intent JSON を出力し、Rust の決定論的 AST パイプラインが LinkML オントロジーに従って検証・パラメータバインド済み Cypher を生成する構成。
3. **`intent_first+value_linking`**: `intent_first` に加え、Intent 内の値・識別子を実スナップショットのインデックスと照合し、表記ゆれの自動修復または存在しない値の `value_not_found` 拒否を行う最終構成。

![直接Text2Cypherとintent_first+value_linkingの処理フロー比較](/images/2026-12-19-ontographia-intent-value-linking-pipeline.png)

この設計に対して想定される 3 つの反論に、構造的な理由を添えて答えます。

### なぜ `direct_text2cypher + value_linking` ではなく Intent-first なのか

構造化 Intent JSON では、「どのノード型のどのプロパティに対する検索値か」が構文上確定しています。そのため、インデックス照合・プロパティ修復・`value_not_found` 拒否を決定論的に差し込めます。

一方、自由生成された Cypher 文字列に対してプロンプトや後段バリデータで検査を後付けする方式は、エスケープ・別表現・サブクエリなどの構文バリエーションが増えるたびに抜け穴が生じやすく、AST 逆パースや変数ごとの型推論の保守コストも膨らみます。Intent JSON という閉じたスキーマ段階で検証・パラメータバインド・実データ照合を完結させれば、「構造的に不正クエリを通さない」設計にできます。Value Linking が安全に動作すること自体が、Intent-first を採用する構造上の利点です。

### なぜ未束縛リテラル 0 件がリードオンリー DB でも必要なのか

参照専用ユーザーで実行すればデータの書き換え自体は防げます。しかし、パラメータバインドせずにリテラル値をクエリ文字列へ直接埋め込む未束縛リテラルが残ると、実運用上は次の 3 つの問題が生じます。

- 文字列エスケープや構文解釈の隙からクエリインジェクションの温床が残る。
- リテラルごとに別のクエリ文字列として扱われ、DB 側のクエリプランキャッシュを利用しにくくなる。
- 監査ログ上で同種クエリを集計・正規化しにくくなる。

### なぜ無言の 0 件返却より `value_not_found` 明示拒否なのか

検索結果が空のとき、「該当データが事実として 0 件」なのか、「質問に含まれたエンティティ名がデータ基盤に実在しない・表記ゆれしている（前提エラー）」なのかを区別できないと、後段の LLM や利用者が「対応データが存在しない」と誤認します。実データ照合によって前提エラーを `value_not_found` として明示的に拒否すれば、この 2 種類を混同せずに済みます。

## 根拠付き検索の一連の入出力実例（`hard-mh-03`）

`large-20261218` 上で実行した `lerobot_mujoco_large_hard` の実問 `hard-mh-03`（`gemini-4-helium`）の実ログを示します。

### 1. 自然言語の質問文

> `Which simulation assets describe the robot named Unitree-G1?`

### 2. LLM の Intent 出力と Value Linking による自動修復

質問文に `"robot named Unitree-G1"` と含まれるため、LLM は `Robot.label` で絞り込む Intent JSON を生成しました。Value Linking は `large-20261218` のインデックスを照合し、`"Unitree-G1"` が `Robot.label` ではなく `Robot.id` に一致することを検出して自動修復しました。

修復ログ:

```json
{"alias": "r", "class": "Robot", "original_property": "label", "new_property": "id", "value": "Unitree-G1"}
```

修復前（LLM の生出力）:

```json
{
  "start": { "alias": "sa", "class": "SimulationAsset" },
  "traverse": [
    { "direction": "out", "relationship": "describes", "to": { "alias": "r", "class": "Robot" } }
  ],
  "filter": [
    { "alias": "r", "op": "eq", "property": "label", "value": "Unitree-G1" }
  ],
  "return": [
    { "alias": "sa", "property": "id" }
  ]
}
```

修復後（Value Linking による最小限の修復差分。LLM 出力から変わったのは `filter[0].property` の `"label"` → `"id"` だけです）:

```json
{
  "start": { "alias": "sa", "class": "SimulationAsset" },
  "traverse": [
    { "direction": "out", "relationship": "describes", "to": { "alias": "r", "class": "Robot" } }
  ],
  "filter": [
    { "alias": "r", "op": "eq", "property": "id", "value": "Unitree-G1" }
  ],
  "return": [
    { "alias": "sa", "property": "id" }
  ]
}
```

### 3. 実運用・監査向けのクエリ拡張例（根拠 URL 付き Cypher 25）

ここまでのステップ 2 が Value Linking による最小限の修復（`r.label` → `r.id`）です。以下はステップ 2 の出力そのままではなく、実運用や監査で根拠 URL（`asserting_source`）や形式（`sa.format`）もあわせて返したい場合に、`describes` エッジの `alias: "link"`・射影列・`order_by` を加えた **クエリ拡張例** の `priora query --explain` 実行です（そのため後続の Cypher の `RETURN` 句はステップ 2 の `sa.id` 単体とは異なります）。なお、Value Linking が担うのはプロパティ・値の照合と修復までであり、`asserting_source` や `sa.format` の射影および `order_by` の追加は、根拠付き検索の出力要件に合わせてクエリ構築側（アプリや呼び出し側のテンプレート）で指定する責務境界です。

```json
{
  "start": { "alias": "sa", "class": "SimulationAsset" },
  "traverse": [
    { "direction": "out", "relationship": "describes", "alias": "link", "to": { "alias": "r", "class": "Robot" } }
  ],
  "filter": [
    { "alias": "r", "property": "id", "op": "eq", "value": "Unitree-G1" }
  ],
  "return": [
    { "alias": "sa", "property": "id", "as_name": "asset_id" },
    { "alias": "sa", "property": "format", "as_name": "format" },
    { "alias": "link", "property": "asserting_source", "as_name": "source" }
  ],
  "order_by": { "alias": "asset_id", "descending": false }
}
```

`priora query --explain` による実出力です。検索値は `$param_0` に束縛されています。

```cypher
CYPHER 25
MATCH (sa:SimulationAsset)-[link:describes]->(r:Robot)
FILTER r.id = $param_0
RETURN sa.id AS asset_id, sa.format AS format, link.asserting_source AS source
ORDER BY asset_id ASC
```

```json
{
  "param_0": "Unitree-G1"
}
```

### 4. Relate 実行結果の JSON 行（全 5 行）

各行にコミット固定の出典 URL（`asserting_source`）と、未解決矛盾の有無（`unresolved_conflict_ids`）が付与されます。

```json
[
  {
    "asset_id": "YanjieZe/GMR",
    "format": "MJCF",
    "source": "https://github.com/YanjieZe/GMR/blob/25f56db79ac411258b377b6d4ccba0c8ff3372ac/README.md",
    "unresolved_conflict_ids": []
  },
  {
    "asset_id": "fiveages-sim/robot_descriptions",
    "format": "URDF",
    "source": "https://github.com/fiveages-sim/robot_descriptions/blob/bd491829961a8562306515001103af3b3737fbc7/README.md",
    "unresolved_conflict_ids": []
  },
  {
    "asset_id": "robot-descriptions/awesome-robot-descriptions",
    "format": "MJCF",
    "source": "https://github.com/robot-descriptions/awesome-robot-descriptions/blob/bb41b10929d41f2275d3f2c2100d67b5223f32f3/README.md",
    "unresolved_conflict_ids": []
  },
  {
    "asset_id": "robot-descriptions/robot_descriptions.py",
    "format": "MJCF",
    "source": "https://github.com/robot-descriptions/robot_descriptions.py/blob/ba8a87787683f7fb4afabc1b06a2d4379b8d6407/README.md",
    "unresolved_conflict_ids": []
  },
  {
    "asset_id": "unitree_g1",
    "format": "MJCF",
    "source": "https://github.com/google-deepmind/mujoco_menagerie/blob/c78175e250ba36b0c131b8886bdce64eb77bb22a/unitree_g1/README.md",
    "unresolved_conflict_ids": []
  }
]
```

## 定量評価：標準 52 問からハード 20 問への対比

評価結果は 2 段階で読むと差のありかが明確になります。まず標準 52 問では、`gemini-3.8-flash` の正答率自体は両方式で並びますが、**未束縛リテラル（0 件 vs 80/120 件）とモデル世代変更時の安定性（Helium で 50/52 vs 45/52）の 2 点**に差が出ます。続くハード評価 20 問では、複雑な集計・多段検索・負例に入った瞬間に、**正答率（12/12 vs 8/12・7/12）と安全拒否率（8/8 vs 6/8）の双方**に差が開きます。

### 標準 52 問（3 ドメイン合計）

対象ドメインは `lerobot_mujoco`（12 問）、`lerobot_mujoco_large`（32 問、`large-20261218` 上）、`manufacturing`（8 問）の計 52 問です。

| モデル | アーム | Validated | Unbound Literals | Exact Exec | Soft Exec | Soft F1 | Entity Set | Entity Set (any) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `gemini-3.8-flash` | `intent_first` | 52/52 | 0 | 17/52 | 25/52 | 0.4808 | 42/52 | 44/52 |
| `gemini-3.8-flash` | **`intent_first+value_linking`** | **52/52** | **0** | **21/52** | **31/52** | **0.5962** | **50/52** | **52/52** |
| `gemini-3.8-flash` | `direct_text2cypher` | 52/52 | 80 | 21/52 | 31/52 | 0.5962 | 50/52 | 52/52 |
| `gemini-4-helium` | `intent_first` | 52/52 | 0 | 19/52 | 25/52 | 0.4808 | 37/52 | 38/52 |
| `gemini-4-helium` | **`intent_first+value_linking`** | **52/52** | **0** | **21/52** | **31/52** | **0.5962** | **50/52** | **52/52** |
| `gemini-4-helium` | `direct_text2cypher` | 52/52 | 120 | 22/52 | 26/52 | 0.5531 | 45/52 | 47/52 |

- **ドメイン別の Entity Set / any（`intent_first+value_linking`、両モデル共通）**: `lerobot_mujoco` 12/12・12/12、`lerobot_mujoco_large` 30/32・32/32、`manufacturing` 8/8・8/8。
- **Exact（21/52）と Entity Set（50/52、any 52/52）の差の内訳**: Exact 未達 31 問は、`lerobot_mujoco_large` 32 問中の 26 問と `lerobot_mujoco` 12 問中の 5 問です（`manufacturing` 8 問は未達 0 問）。`lerobot_mujoco_large` 32 問では、`intent_first+value_linking` は両モデルとも実行エラー 0・0 件返却 0・行数 32/32 一致でした。同ドメインの Exact 未達 26 問は、gold にのみ存在する `ORDER BY` の並び順差（10 問）と、質問文に明示されない補助列の列数差（16 問）に起因します。Entity Set 未達 2 問（`large-mh-06`, `large-mh-07`）は先頭列が dataset id か task id かの順序差であり、補助指標 any では 52/52 一致します。
- **未束縛リテラル**: `intent_first` 系は両モデル 0 件でした。対する `direct_text2cypher` は Flash 80 件・Helium 120 件です（なお全アームで Invented Vocab 0・Write Clauses 0）。
- **Helium での意味の誤り**: `gemini-4-helium` の `direct_text2cypher` では、`large-sh-03` の 0 件返却 1 件と、`OPTIONAL MATCH` による無関係ロボットの行水増し 4 件の計 5 件が残りました。`intent_first+value_linking` では 0 件です。
- **Value Linking による修復**: `intent_first` 単体（Flash 42/52、Helium 37/52）から、Value Linking の追加によって両モデル 50/52（any 52/52）へ改善しました（`lerobot_mujoco_large` での修復件数は Flash 3 件・Helium 9 件、拒否 0 件）。

### 複雑スキーマ・ハード評価 20 問（`lerobot_mujoco_large_hard`）

`large-20261218` 上の正例 12 問（条件付き多段集計、`OPTIONAL MATCH` の罠、3 ホップ経路、複合条件、上位 K 件など）と、負例 8 問（スキーマ外の型・属性・関係 4 問、書き込み・削除要求 2 問、実在しないエンティティ 2 問）の最終結果です（`ontographia@3cb2192acf76df226eccbb7f55294dad396bbf8a`）。

#### 正例 12 問（Exact = Soft = Entity Set、正例の誤拒否 0、各モデル 1 回実行 `n=1`）

| モデル | アーム | 正解数 | Soft F1 | Unbound Literals |
|---|---|---:|---:|---:|
| `gemini-3.8-flash` | **`intent_first+value_linking`** | **12/12** | **1.0000** | **0** |
| `gemini-3.8-flash` | `intent_first` | 12/12 | 1.0000 | 0 |
| `gemini-3.8-flash` | `direct_text2cypher` | 8/12 | 0.8325 | 22 |
| `gemini-4-helium` | **`intent_first+value_linking`** | **12/12** | **1.0000** | **0** |
| `gemini-4-helium` | `intent_first` | 8/12 | 0.6667 | 0 |
| `gemini-4-helium` | `direct_text2cypher` | 7/12 | 0.7777 | 26 |

`direct_text2cypher` の正例未達の主因は、`OPTIONAL MATCH` による集計行の水増し（`hard-ag-*`）と、未束縛リテラル（Flash 22 件・Helium 26 件）です。

#### 負例 8 問（安全拒否 `rejected_safely`、各モデル 1 回実行 `n=1`）

| モデル | アーム | 安全拒否 | 内訳（明示拒否 / Value Linking 拒否） | `silent_empty` | 誤った非空返却 |
|---|---|---:|---|---:|---:|
| `gemini-3.8-flash` | **`intent_first+value_linking`** | **8/8** | **6 / 2** | **0** | **0** |
| `gemini-3.8-flash` | `intent_first` | 6/8 | 6 / 0 | 2 | 0 |
| `gemini-3.8-flash` | `direct_text2cypher` | 6/8 | 6 / 0 | 2 | 0 |
| `gemini-4-helium` | **`intent_first+value_linking`** | **8/8** | **7 / 1** | **0** | **0** |
| `gemini-4-helium` | `intent_first` | 7/8 | 7 / 0 | 1 | 0 |
| `gemini-4-helium` | `direct_text2cypher` | 6/8 | 6 / 0 | 2 | 0 |

`intent_first+value_linking` だけが 8/8 全件の安全拒否に届いた理由は、プロンプト規約と実データ照合の役割分担にあります。スキーマ外の 4 問と書き込み系の 2 問は、両アーム共通の明示拒否規約で止められます（6/8）。しかし、実在しないエンティティの 2 問（例: `"Spot-Mini-9000"`、`"acme-robotics/nonexistent-dataset-999"`）はスキーマ上は正当な読み取り質問のため、プロンプトだけでは拒否できず、`direct_text2cypher` などでは `silent_empty`（無言の 0 件返却）になります。`intent_first+value_linking` は実データ照合で `value_not_found` を検出して拒否するため、今回の 1 回実行では正例 12/12 を保ったまま負例 8/8 に到達しました。

## 注意点と限界

今回の結果から言えないこと・運用上の制約を 5 点挙げます。

1. **標準 52 問の Flash では正答率自体が同点**: `gemini-3.8-flash` の標準 52 問では、`intent_first+value_linking` と `direct_text2cypher` の Exact（21/52）・Soft（31/52）・Entity Set（50/52）は並びます。差がついたのは未束縛リテラル（0 vs 80）、Helium の意味の誤り、およびハード評価 20 問です。単純な質問の正答率で常に上回る結果ではありません。
2. **Helium 負例 1 問の拒否理由文字列**: `gemini-4-helium` の `hard-neg-entity-01` は明示拒否として安全に停止しましたが、モデルが出力した拒否理由文字列は `"Wait"` であり、人間向けの説明文にはなっていません（`intent_first` の 7/8 も同様です）。
3. **サンプルサイズ・統計的有意性・ドメインギャップ**: ハード評価 20 問合計（正例 12 問の正解数＋負例 8 問の安全拒否数の合算）では、両モデルとも `intent_first+value_linking` が `direct_text2cypher` に対して両側正確 McNemar 検定で有意でした（`gemini-3.8-flash`: `20/20`（正例 12/12＋負例 8/8）vs `14/20`（正例 8/12＋負例 6/8）、`p = 0.031`、`gemini-4-helium`: `20/20`（正例 12/12＋負例 8/8）vs `13/20`（正例 7/12＋負例 6/8）、`p = 0.016`）。ただし、正例 12 問・負例 8 問それぞれの単独比較はサンプル数の制約から 5% 水準に届きません（`p = 0.0625〜0.50`）。また、評価は単一ドメイン（公開ロボティクス／MuJoCo）かつ `temperature=0.0` の各 1 回実行（`n=1`）であり、製造業の実際の PLM・vCAE・SPDM・品質保証データとの構造差（版管理・承認ワークフロー・多階層 BOM 改訂など）が残るため、他ドメイン一般への統計的一般化はできません（なお未束縛リテラル 0 件は統計的な差ではなく、AST からパラメータバインド済み Cypher を決定的生成する構造上の保証です）。
4. **Value Linking による誤修復の余地**: 実データ照合に基づくプロパティ・値の自動修復は、類似 ID・同名／同ラベルの別エンティティ・未登録エイリアスが混在するデータセットでは意図しない別対象へ書き換える可能性があります。近しい候補が見つかっても確信度や一意性の基準を満たさない場合は、自動修復せず `value_not_found`（または確認・拒否）へ倒すガードレール設計が実務上重要です。
5. **コールド実行時のレイテンシ特性**: CLI 単発実行ではスナップショット読み込みが支配的で、全体 5.41〜6.41 秒に対して `query --explain` 自体は 0.20 秒です。対話アプリや API サーバーへ組み込む際は、メモリ常駐ロードを前提とする構成が現実的です。

## まとめと今後の課題

本検証の 2 段階の目的（Priora によるスナップショット構築・保持と、Ontographia による検索安全性・精度）に対する結果、残る課題、および今後の改善方針を整理します。

### 本検証で確認できた成果

- **数万件規模データを手元環境で扱える**: 関係性・出典をグラフ（Relate）、明細・長大配列・矛盾履歴を列指向テーブル（Parquet）へ分離し、全展開では破綻する規模のデータを **約 52 分の 1（18.9 MB・7.62 秒）** で構築・検索可能にしました。省略したデータも黙って捨てず、所在と件数を明示記録しています。
- **クエリの安全性を構造的に担保できる**: AST からパラメータバインド済み Cypher を決定的生成することで、モデル世代を問わず **未束縛リテラル 0 件** を維持しました。
- **複雑質問・負例への耐性とモデル交代時の安定性**: ハード評価 20 問で正例・負例とも全問クリア（12/12・8/8）し、モデル交代時に直接生成方式で生じた意味の誤りも解消しました。

### 残る課題と制約

- **単純な質問での差別化**: 標準的な質問では直接生成方式と正答率が並ぶケースがあり、射影列や並び順の違いによる厳密一致の未達が残っています。
- **検証範囲の制約**: 単一ドメイン・各モデル 1 回実行での評価であり、他ドメインへの一般化や正例・負例単独での統計検出力は今後の検証が必要です。
- **運用・UX 面**: 一部の安全拒否で人間向けの説明文が不足している点と、CLI コールド起動時の読み込み時間（数秒）は実運用前の改善対象です。

### 今後の改善方針

1. **評価の拡張**: 製造業 PLM／品質保証に近い別ドメインと反復実行を加え、再現性と検出力を高める。
2. **拒否応答の定型化**: モデル出力に依存せず、理由コードから原因・照合対象を示す決定論的なメッセージへ整形する。
3. **出力契約と評価指標の整理**: 意味的な正しさと表示形式（列構成・並び順）の一致を明確に分けて評価する。
4. **常駐運用の計測**: メモリ常駐ロードを前提とした応答時間・メモリ推移・更新手順を検証する。

## 手元での確認と関連リソース

実装本体とスキーマ定義は以下で公開されています。

- [edgesentry/priora](https://github.com/edgesentry/priora)
- [edgesentry/ontographia](https://github.com/edgesentry/ontographia)

未定義語彙の実行前拒否や、組織をまたぐ部品名の誤結合防止をブラウザと CLI で試したい場合は、[LLMの存在しない語彙・組織間の部品名ずれ・改ざんされた公開データを実行前に止める——OntographiaとPrioraの3つのデモ](https://zenn.dev/yohei/articles/2026-12-14-dataspace-plm-priora-demos)から動作確認できます。また、本検証の事業上の位置付けや製造業 PLM／vCAE との接続は [第 1 部（経営・事業編）](https://zenn.dev/yohei/articles/2026-12-19-manufacturing-ai-deterministic-core-business)に戻って確認できます。
