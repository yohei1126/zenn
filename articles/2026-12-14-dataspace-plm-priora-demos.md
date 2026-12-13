---
title: "LLMの存在しない語彙・組織間の部品名ずれ・改ざんされた公開データを実行前に止める——OntographiaとPrioraの3つのデモ"
emoji: "🧪"
type: "tech"
topics: ["dataspace", "ontology", "knowledgegraph", "plm", "priora"]
published: true
---

LLM に照会を組み立てさせると、データに存在しない関係名を作り出すことがあります。組織をまたいで部品表を突き合わせると、名前が同じでも別の部品だったり、名前が違っても同じ部品だったりします。外部から取得した公開データのスナップショットは、途中で書き換わっていても、ライセンスが不明でも、取り込む側の画面ではそのまま使えてしまいます。どれも、気付かないうちに誤った結果が下流へ渡るという点で共通しています。

この 3 つの問題に対して、EdgeSentry が開発しているオープンソースの [Ontographia](https://github.com/edgesentry/ontographia) と [Priora](https://github.com/edgesentry/priora) を組み合わせ、問題のある入力を実行前に決定論的に止めるデモを 3 つ作りました。ブラウザで動く [Ontographia & Priora — Deterministic Guardrails Demo](https://demo.edgesentry.io/ods/) と、同じ処理を手元で再現できる CLI（[plm-relate-ontographia-demo](https://github.com/edgesentry/plm-relate-ontographia-demo)）を公開しています。

まずは 3 つのデモを通して操作した動画をご覧ください。

https://youtu.be/crKrPXSYfd8

## デモが前提にしている設計と、2 つのツールの位置づけ

前回の記事[知識グラフの制約から読み解く日独の産業データ空間——Catena-X・SAP・Siemensと日本のODS・Lean PLM](https://zenn.dev/yohei/articles/2026-12-13-jp-de-dataspace-lean-plm-culture)では、企業間や工程間の境界に「制約としてのオントロジー」を置き、内部の柔軟性と境界での厳格さを両立させる設計を整理しました。Open Data Spaces や Lean PLM の説明はそちらに譲り、本記事ではその設計を実装したときに何が止まり、何が返るのかを示します。

Ontographia と Priora は、EdgeSentry が独自に開発している独立したオープンソースツールです。Open Data Spaces や Lean PLM の公式ツールではなく、SAMM や OWL/Turtle といった公開仕様や、そこで整理された考え方と組み合わせて使うことを想定しています。

2 つのツールの役割は次のとおりです。

- **Ontographia**：オントロジーを読み込み、LLM や呼び出し側が出力した Intent JSON（何を照会したいかを表す構造化データ）をオントロジーと照合し、パラメータ化された Cypher 25 にコンパイルします。LLM に生の Cypher を書かせず、オントロジーにない語彙を含む Intent はコンパイル前に拒否します。
- **Priora**：公開メタデータから集めたスナップショット（manifest と Parquet ファイル群）を、グラフサーバーを立てずに照会するローカル CLI です。照会結果の各行に、その関係を主張した出典 URL と未解決の競合を添えて返します。

グラフ照会の実行には、Neo4j が開発しているオープンソースの組み込みグラフデータベース Relate を使っています。Relate は WebAssembly 版も提供しているため、サーバーを置かずにブラウザのタブ内と CLI の両方で同じ Cypher を実行できます。詳細は [Relate の公式サイト](https://relatedb.ai/)と [GitHub リポジトリ](https://github.com/relatedb/relate)を参照してください。

:::message
3 つのデモはすべて、静的ブラウザアプリ（`@edgesentry/ontographia-wasm` と遅延ロードの `@relate/relate-wasm`）とローカル CLI で再現できます。Demo 3 のブラウザ版では、コミット済みフィクスチャを使うモードに加えて、公開中のスナップショットを `https://snapshots.edgesentry.io` から直接取得して検証するモードを選べます。
:::

## Demo 1：LLM が作り出した語彙で照会が走ってしまう問題

LLM に照会の意図を組み立てさせると、もっともらしいが語彙に存在しない関係名やプロパティ名が混ざることがあります。グラフデータベースはそうした名前を含む Cypher もエラーにせず実行し、空の結果を返すことが多いため、呼び出し側は「該当データがない」のか「照会自体が誤っている」のかを区別できません。

Demo 1 では、外部に公開された SAMM（Semantic Aspect Meta Model）の語彙をカタログから見つけ、その語彙にない項目を含む照会をクエリ実行前に遮断します。オフライン再現（Stage 1）では静的カタログから、コンテナ起動時（Stage 2）ではローカルの ODS L4 Discovery Service（JSON-RPC の `findDomainApplication`）から、インスタンス定義（`UASL_Instance.ttl`）が参照する `urn:samm:` 識別子を辿ります。

辿った先の Aspect Model（`UASL_AspectModel.ttl`）は、ファイル名の一致では選びません。`a samm:Aspect` 宣言が一意であることと SHA-256 ダイジェストの一致を確かめてから、Ontographia の SAMM アダプタへ読み込みます。ファイル名だけで選ぶと、同名の別ファイルや差し替えられたファイルを読み込んでも気付けないためです。

```text
[1. カタログ / Discovery Service]
  service URI ──(dcterms:conformsTo)──▶ urn:samm:com.uasl.service:1.2.0#UaslService
                                              │
[2. Aspect Model 読込と検証]                  ▼
  UASL_AspectModel.ttl (SHA-256 照合) ──▶ Ontographia SAMM アダプタ
                                              │
[3. Intent JSON 検証・コンパイル]              ▼
  ├── 妥当な Intent (uasl-landing-ports.json) ──▶ パラメータ化 Cypher 25 生成 → Relate 実行
  └── 未定義語彙 (uasl-unknown-term.json)     ──▶ "unknown relationship: landsAt" で実行前拒否 (exit 3)
```

妥当な Intent はパラメータ化された Cypher 25 にコンパイルされ、Relate で実行されて結果表が返ります。一方、語彙にない関係名 `landsAt` を含む Intent は、Cypher を生成する前に `unknown relationship: landsAt` という構造化エラーで拒否され、CLI は終了コード 3（語彙不整合などの検証・入力エラー）で止まります。

![Demo 1 正常実行と未定義語彙の事前拒否](/images/2026-12-14-demo1-valid-vs-reject.png)

未知の語を推測で補って実行するのではなく、実行前に拒否してどの語が語彙にないかを返すため、呼び出し側は空の結果と誤った照会を区別できます。LLM の出力を受け取る側にこの層を置いておけば、データ空間の接続仕様とは別に、照会の安全性を確かめられます。

## Demo 2：組織をまたぐ部品表を名前で結合すると起きる誤結合

組織 A と組織 B が同じ製品の部品表をそれぞれ管理していると、同じ部品に別の名前が付いていたり、別の部品に同じ名前が付いていたりします。部品名の一致で自動的に結合すると、前者は差分の見落としに、後者は誤った結合につながり、どちらもエラーにならないまま下流のデータを汚します。

Demo 2 では、Demo 1 と同じ Ontographia による決定論的な照会を、[FarmBot Genesis v1.7](https://github.com/FarmBot-Docs/farmbot-genesis) の公開ドキュメントを題材にした PLM データへ適用しました。Stage 1 では、単一組織（`org-a-farmbot`）のグラフ・部品出典・エクスポートファイルの SHA-256 を検証したうえで、EBOM・組立手順（BOP）・梱包リストのあいだの不整合ルール（R1〜R9）を実行します。

Stage 2 では、仕様や数量に意図的な差分を加えた組織 B（`org-b-farmbot`）を用意し、明示的な部品マッピング表（`org-a-to-org-b.parts.json`）を介して両組織を突き合わせます。**部品名の一致による自動結合は組織間では一切行いません。**単一組織内で使う名称ベースの推定ルール（R6）も、組織間には適用しない設計です。

```text
org-a グラフ (SHA-256 検証) ──┐
                               ├──(org-a-to-org-b.parts.json: 148 エントリ)──▶ 派生グラフ生成 (458 nodes / 308 edges)
org-b グラフ (SHA-256 検証) ──┘                                                      │
  ※ R6 の名称ベース推定は組織間へ適用しない                                         ▼
  ※ 矛盾・重複のあるマッピング表は exit 3 で停止                    QuantityDifference / AbsenceDifference / UnmappedPart
```

実際の結果から 2 つの例を挙げます。`Supergland` は組織 A と組織 B の双方に同じ名前で存在しますが、マッピング表にエントリがないため結合せず、双方とも `UnmappedPart` として報告されます。逆に、組織 A の `Seed Bin` と組織 B の `Seed Container` は名前が異なりますが、マッピング表で対応づけられているため、数量の差（`1` と `2`）を `QuantityDifference` として検出します。マッピング表そのものに矛盾や重複がある場合は、突合を始める前に終了コード 3（マッピング不整合などの検証・入力エラー）で止まります。

CLI（`npm run ods:bom-check:two-org -- --comparison org-a-vs-org-b`）とブラウザ版は同じ JavaScript のエンジン（`cross-org-core.mjs`）を共有しています。欠落差（`AbsenceDifference`）・数量差（`QuantityDifference`）・未マッピング（`UnmappedPart`）のそれぞれに、マッピング表の行番号、両組織の出典ファイルパス、実行した Cypher が紐づいて返ります。

![Demo 2 Stage 2 の 2 組織 BOM/BOP 突合結果](/images/2026-12-14-demo2-two-org-diff.png)

この方式なら、両組織のデータベースを一つの形式に揃えなくても、協調する範囲の対応表だけを明示すれば差分を機械的に取り出せます。ただし、このツールが出力するのは「両組織の文書がどこで食い違っているか」という事実と証跡までです。どちらの文書が正しいかは、人と業務プロセスが判断します。

## Demo 3：外部の公開スナップショットをそのまま信用すると何が起きるか

公開データセットのメタデータを集めたスナップショットを外部から取得して使う場合、ファイルが途中で書き換わっていないか、再利用してよいライセンスか、出典同士で食い違う主張がないかを、取り込む側で確かめる必要があります。照会結果だけを受け取ると、こうした判断材料が手元に残りません。

Demo 3 では、Priora が公開しているロボティクス資産（SO-101 の公開データセットのメタデータ）のスナップショットをブラウザから HTTPS で直接取得し、受け入れ検査を通してから出典付きで照会します。カタログに一致するスナップショットがない場合は、近い候補を推測で返さず、終了コード 2（該当スナップショットなし）で止まります。

```text
[1. カタログ検索] "SO-101" ──▶ so101-public (一致なしは推測せず exit 2 で停止)
       │
[2. 受け入れ検査] ポインタ・manifest.json・全 *.parquet の SHA-256 を Web Crypto で検証
       │            └── 1 バイトでも改ざんがあればクエリ結果を遮断（Simulate tamper で再現可）
       ▼
[3. 出典付き返却] priora query 結果（Dataset ID / SPDX License / Asserting Source / Unresolved Conflicts）
```

返却される結果行には、データセット ID に加えて SPDX 形式に正規化したライセンス（`Apache-2.0`、ライセンス表記がない場合は `NOASSERTION`）、その関係を主張した出典 URL（`asserting_source`）、解決されていない競合の ID（`unresolved_conflict_ids`、なければ `none`）が含まれます。**未解決の競合を隠さずに結果へ含める**ことで、下流の利用者やエージェントは、そのまま使ってよいデータか、人が確認すべき競合があるかを判断できます。

![Demo 3 ライブ公開スナップショットの取得・Web Crypto 検証通過とブラウザ内 Parquet 照会結果](/images/2026-12-14-demo3-verified-results.png)

ブラウザ版で「Simulate tamper」を有効にすると、取得した `nodes.parquet` をメモリ上で 1 バイト書き換えた状態を再現できます。この場合は SHA-256 が一致しないため、照会は実行されず、結果も表示されません。

## Demo 3 のブラウザ版がライブの公開スナップショットを検証して照会する流れ

Demo 3 のブラウザ版には、コミット済みフィクスチャを使う「Offline Fixture (CI)」と、公開中のスナップショットを取得する「Live Public Snapshot (snapshots.edgesentry.io)」の 2 つのモードがあります。初期表示は Offline Fixture です。

Live Public Snapshot に切り替えると、ブラウザはまず `https://snapshots.edgesentry.io/v1/latest/manifest.json` にあるポインタを HTTPS で取得し、ポインタが指すスナップショットの `manifest.json` と Parquet ファイル（`nodes.parquet`、`edges.parquet`、`conflicts.parquet`、`search-index.parquet`、`skipped.parquet`）を取得します。取得したファイルは、照会の前に Web Crypto API（`crypto.subtle.digest`）で SHA-256 を計算し、記録されたダイジェストと照合します。ポインタに記録されたダイジェストと `manifest.json` が食い違う場合や、ファイルが 1 つでも一致しない場合は、照会を実行せずに結果を遮断します。

検証を通過した Parquet は、ブラウザのメモリ上でそのまま照会します。そのため、表示される結果表はビルド時に生成した成果物ではなく、取得して検証したスナップショットをブラウザ内で照会した結果です。結果表には、`asserting_source`、未解決の競合、SPDX 形式に正規化したライセンスが行ごとに並びます。

一方、Offline Fixture モードでは、カタログ検索とチェックサム検証をブラウザで毎回実行したうえで、結果表にはビルド時に実際の `priora` で生成した JSON 成果物を表示します。外部ネットワークを使えない CI やオフライン環境でも決定論的に同じ結果を再現しつつ、ブラウザ側の改ざん検知ゲート（Simulate tamper を含む）を毎回通すための構成です。この成果物が CLI の `ods:priora-query --query SO-101 --json` の出力と一致し続けていることは、CI のテストで確認しています。

## ブラウザと CLI で 3 つのデモを試す手順

最初に [Ontographia & Priora — Deterministic Guardrails Demo](https://demo.edgesentry.io/ods/) を開き、Demo 1 で妥当な Intent と未定義語彙を含む Intent を順に実行して、拒否のされ方を比べてみてください。続いて Demo 2 で Stage 1 と Stage 2 を切り替え、`Supergland` が `UnmappedPart` として残ることを確認し、Demo 3 で Live Public Snapshot に切り替えて公開スナップショットの取得・検証とブラウザ内の照会結果を確認し、Simulate tamper を有効にして結果が遮断されることを確かめられます。

手元で任意の Intent や Discovery Service との連携を試す場合は、[plm-relate-ontographia-demo](https://github.com/edgesentry/plm-relate-ontographia-demo) をクローンし、次の CLI スクリプトを実行します。手順は同リポジトリの `ods/README.md` にまとめています。

- `npm run ods:samm-query`：Demo 1（SAMM 語彙の照会と未定義語彙の拒否）
- `npm run ods:bom-check:two-org -- --comparison org-a-vs-org-b`：Demo 2（2 組織の部品表突合）
- `npm run ods:priora-query -- --query SO-101 --json`：Demo 3（スナップショットの検証と出典付き照会）

自分のオントロジーや公開データで同じ仕組みを使いたい場合は、[Ontographia](https://github.com/edgesentry/ontographia) と [Priora](https://github.com/edgesentry/priora) のリポジトリから始めてください。
