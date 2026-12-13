---
title: "オントロジー制約で境界を守る3つの検証デモ——SAMM照会・2組織BOM突合・Prioraスナップショット検査"
emoji: "🧪"
type: "tech"
topics: ["dataspace", "ontology", "knowledgegraph", "plm", "priora"]
published: false
---

前回の記事[知識グラフの制約から読み解く日独の産業データ空間——Catena-X・SAP・Siemensと日本のODS・Lean PLM](https://zenn.dev/yohei/articles/2026-12-13-jp-de-dataspace-lean-plm-culture)では、企業間や工程間の境界に「制約としてのオントロジー」を置き、内部の柔軟性と境界の厳格さを両立させる設計思想を整理しました。本記事では、その設計が実際のコードと画面でどう動くのかを、公開中の 3 つのデモ（[ODS Showcase](https://demo.edgesentry.io/ods/) および [plm-relate-ontographia-demo リポジトリ](https://github.com/edgesentry/plm-relate-ontographia-demo)）を通して示します。

扱うのは、単一語彙を扱う **Demo 1（SAMM Aspect Model 照会）**、組織間の部品表を突き合わせる **Demo 2（2 組織 BOM/BOP 差分検知）**、そして公開スナップショットの受け入れ検査を行う **Demo 3（`priora` 連携）** の 3 つです。あわせて、これらのデモをブラウザ上で動かして記事用に検証する過程で見つかった表示崩れや状態管理の問題と、その修正内容も記録します。

:::message
本記事のデモはすべて静的ブラウザアプリ（`@edgesentry/ontographia-wasm` と遅延ロードの `@relate/relate-wasm`）およびローカル CLI で再現できます。ただし、Demo 3 のブラウザ版は現時点では Stage 1（フィクスチャ先行）であり、ライブの公開バケット URL への接続は Stage 2 として今後の課題に残しています。
:::

## Demo 1：単一語彙の発見と安全な照会

Demo 1 の目的は、外部に公開された SAMM（Semantic Aspect Meta Model）の語彙をカタログから見つけ出し、その語彙に存在しない項目をクエリ実行前に遮断することです。

オフライン再現（Stage 1）では静的カタログから、コンテナ起動時（Stage 2）ではローカルの ODS L4 Discovery Service（JSON-RPC の `findDomainApplication`）から、対象のインスタンス定義（`UASL_Instance.ttl`）が参照する `urn:samm:` 識別子を辿ります。解決された `UASL_AspectModel.ttl` は、ファイル名の一致ではなく `a samm:Aspect` 宣言の一意性と SHA-256 ダイジェストで特定したうえで、`Ontographia` の SAMM アダプタへ読み込みます。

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

たとえばドローン発着ポートを問い合わせる妥当な Intent（`uasl-landing-ports.json`）を渡すと、Ontographia は `UaslReservationListItemEntity` と `PortListElementEntity` の定義に沿ってパラメータ化 Cypher 25 を組み立て、サンプルグラフから 2 件のポート（`South Heliport`、`East Rooftop Pad`）を返します。一方、モデルに存在しない関係名 `landsAt` を含む Intent（`uasl-unknown-term.json`）を渡すと、データベースへ到達する前に `validation error: unknown relationship: landsAt`（CLI 終了コード `3`）で停止します。

<!-- SCREENSHOT: Demo 1 の正常実行（Cypher 25・パラメータ・結果テーブル）と、未定義語彙 `landsAt` の構造化拒否アラートの対比 -->
![Demo 1 正常実行と未定義語彙の事前拒否](/images/2026-12-14-demo1-valid-vs-reject.png)

<!-- VIDEO: Demo 1 で Valid Intent 実行後に Unknown-Term Intent で即座に拒否される一連の流れ（短い GIF 3MB 未満、または YouTube 埋め込み） -->

未知語を「推論で補って動かす」のではなく実行前に止めることで、LLM や呼び出し側が作り出した存在しないプロパティ名・関係名による誤照会を防げます。

## Demo 2：2 組織間の PLM 突合・差分検知

Demo 2 は、Demo 1 の決定論的照会を製造業の PLM（[FarmBot Genesis v1.7](https://github.com/FarmBot-Docs/farmbot-genesis) の公開ドキュメントを題材に、IVI Lean PLM の文脈へ拡張したもの）へ適用したデモです。

まず Stage 1 では、単一組織（`org-a-farmbot`）のグラフ・部品出典・Lean PLM 形式エクスポートの SHA-256 を検証したうえで、EBOM・組立手順（BOP）・梱包リスト間の不整合ルール（R1〜R9）を実行します。続く Stage 2 では、仕様や数量に意図的な差分を加えた組織 B（`org-b-farmbot`）を加え、**明示的な部品マッピング表**（`org-a-to-org-b.parts.json`）を介して両組織を突き合わせます。

```text
org-a グラフ (SHA-256 検証) ──┐
                               ├──(org-a-to-org-b.parts.json: 148 エントリ)──▶ 派生グラフ生成 (458 nodes / 308 edges)
org-b グラフ (SHA-256 検証) ──┘                                                      │
  ※ R6 の名称ベース推定は組織間へ適用しない                                         ▼
  ※ 矛盾・重複のあるマッピング表は exit 3 で停止                    QuantityDifference / AbsenceDifference / UnmappedPart
```

ここで重要な設計上の制約は、**部品名の一致による自動結合（暗黙の推定）を組織間で一切行わない**点です。実際、`Supergland` は組織 A・組織 B の双方に同名で存在しますが、マッピング表にエントリがないため結合せず、双方とも `UnmappedPart` として報告されます。逆に `Seed Bin`（組織 A）と `Seed Container`（組織 B）のように名称が異なっていても、マッピング表で対応づけられていれば数量差（`1` vs `2`）を `QuantityDifference` として機械的に検出します。

CLI（`npm run ods:bom-check:two-org -- --comparison org-a-vs-org-b`）とブラウザ版（`/ods/` の Demo 2 タブ）は同じ純粋 JS エンジン（`cross-org-core.mjs`）を共有しており、欠落差（`AbsenceDifference`）・数量差（`QuantityDifference`）・未マッピング（`UnmappedPart`）のそれぞれに、マッピング表の行番号と両組織の出典ファイルパス・実行済み Cypher を紐づけて返します。全社・全組織のデータベースを 100% 画一化しなくても、協調領域の対照表だけを明示して決定論的に差分を炙り出せるため、現場固有の運用を残す Lean PLM の考え方と噛み合います。

<!-- SCREENSHOT: Demo 2 Stage 2 の 2 組織突合結果（件数サマリと QuantityDifference / AbsenceDifference / UnmappedPart の根拠テーブル） -->
![Demo 2 Stage 2 の 2 組織 BOM/BOP 突合結果](/images/2026-12-14-demo2-two-org-diff.png)

<!-- VIDEO: Demo 2 で Stage 1（単一組織検査）から Stage 2（2 組織突合）へ切り替える操作フロー（短い GIF 3MB 未満、または YouTube 埋め込み） -->

なお、このツールが出力するのは「両組織の文書がどこで食い違っているか」の事実と証跡までであり、どちらの文書が正しいかの最終判断は人間と業務プロセスへ委ねています。

## Demo 3：公開スナップショットの検証と出典付き照会（`priora` 連携）

Demo 3 は、カタログ探索と改ざん検知のパターンをロボティクス資産（SO-101 公開データセットのメタデータ）のスナップショット検索へ適用した例です。

先述のとおり、現在の Demo 3 は **Stage 1（フィクスチャ先行）** として構成されています。ブラウザの Demo 3 タブでは、コミット済みのカタログ（`catalog.json`）をライブ検索し、スナップショット内の `manifest.json` と 4 つの Parquet ファイル（`nodes.parquet`、`edges.parquet`、`conflicts.parquet`、`search-index.parquet`）を取得して、Web Crypto API（`crypto.subtle.digest`）で全ファイルの SHA-256 をライブ検証します。一方、Parquet に対する実際の `priora query` 実行はネイティブバイナリ（`priora v0.1.8`）を要するため、ブラウザ上ではビルド／コミット時に実 `priora` で生成した JSON 成果物（`so101-query-result.json`）を表示し、CI テストで `ods:priora-query --query SO-101 --json` の出力と完全一致することを継続監視しています。

```text
[1. カタログ検索] "SO-101" ──▶ so101-public (一致なしは推測せず exit 2 で停止)
       │
[2. 受け入れ検査] manifest.json & *.parquet の SHA-256 を全件検証
       │            └── 1 バイトでも改ざんがあればクエリ結果を遮断（Simulate tamper で再現可）
       ▼
[3. 出典付き返却] priora query 結果（Dataset ID / SPDX License / Asserting Source / Unresolved Conflicts）
```

返却される結果行には、データセット ID に加えて **SPDX ライセンス**（`MIT`、`Apache-2.0`）、主張元の **根拠 URL**（`asserting_source`）、そして解決されていない **未解決の競合**（例：`conflict:so101-table-clean-mujoco-fps`）が隠さず含まれます。外部から取得したスナップショットを無条件に信用せず、まずチェックサムで受け入れ検査を通し、再利用時に判断材料となるライセンスや未解決の競合をそのまま返す設計です。

<!-- SCREENSHOT: Demo 3 で SO-101 の Web Crypto SHA-256 検証が通過し、SPDX・根拠 URL・Unresolved Conflicts が表示された画面 -->
![Demo 3 Web Crypto 検証通過と出典・競合・SPDX 表示](/images/2026-12-14-demo3-verified-results.png)

<!-- SCREENSHOT: Demo 3 で Simulate tamper を有効にし、nodes.parquet の 1 バイト改ざんで結果表示が遮断された画面 -->
![Demo 3 改ざんシミュレーションによる結果遮断](/images/2026-12-14-demo3-tamper-reject.png)

<!-- VIDEO: Demo 3 で正常検索・検証通過 → Simulate tamper ON で即座に遮断 → Not-Found 拒否を確認する一連の流れ（短い GIF 3MB 未満、または YouTube 埋め込み） -->

## 執筆・検証プロセスでわかったこととデモの修正

記事の執筆に合わせて `/ods/` 画面と各 CLI をヘッドレスブラウザ（Playwright）と実機コマンドで通して検証したところ、機能テストが通っていても「読者に画面で見せる・1 カットで伝える」段階でいくつかの問題が見つかりました。ここでは、実際に確認して修正した点だけを挙げます。

### 1. 長い URL・SHA-256・Cypher の折り返し漏れによる情報欠落

Demo 3 の結果テーブルでは、根拠 URL（`asserting_source`）に 110 文字を超える Hugging Face のファイル URL が入ります。修正前の CSS では `.ods-table td code` に折り返し指定がなく、`.ods-table th` も常に `white-space: nowrap` だったため、スマートフォン幅（390px）や狭いウィンドウでテーブルが横スクロールし、右端の `Unresolved Conflicts` 列（今回のデモで見せたい競合情報）や検証済み SHA-256 テーブルが画面外へ切れていました（実測で `scrollWidth: 550 > clientWidth: 324`）。

同様に、Demo 1 のコンパイル済み Cypher を表示する `pre` ブロックも `white-space: pre` のみで横スクロールが発生しうる状態でした。`src/ods/styles.css` に `.ods-table td`・`td code`・`.ods-panel pre` の折り返し指定（`overflow-wrap: anywhere` / `word-break: break-all` / `white-space: pre-wrap`）とモバイル幅でのヘッダ折り返しを追加したところ、390px 幅でも横スクロールなし（`scrollWidth === 324`）で根拠 URL・SPDX・競合がすべて 1 画面に収まるようになりました。

### 2. Demo 2 の状態累積による 1 カット撮影の視認性低下

Demo 2 のタブで「Run Stage 1」を実行したあとに続けて「Run Stage 2」を実行すると、Stage 1 の単一組織テーブルが画面上部に残ったまま、その下に Stage 2 の 2 組織突合テーブルが積み上がる挙動になっていました。ブラウザで順に試す操作としては自然ですが、Stage 2 の画面だけを 1 カットで切り出そうとすると、関係のない Stage 1 の一覧が画面の大半を占めてしまいます。

そこで `src/ods/App.tsx` を修正し、`runDemo2Stage1` 実行時に `demo2Stage2` を、`runDemo2Stage2` 実行時に `demo2Stage1` をクリアするように改めました。これにより、単一組織の検証画面と 2 組織突合の画面を 1 クリックで切り替えながら独立して確認・撮影できるようになりました。

### 3. 静的サイトでの再現性と CI ドリフト検知の両立

ブラウザだけで完結する静的デモ（Cloudflare Workers Assets）として配布する場合、ブラウザに持ち込める処理（Ontographia WASM、遅延ロードの Relate WASM、Web Crypto API による SHA-256 照合）と、ローカル CLI に残す処理（`priora` ネイティブバイナリの任意 Intent 実行や Docker 上の ODS L4 Discovery Service 連携）の境界を明確に切る必要がありました。

Demo 3 で採用した「カタログ検索とチェックサム検証はブラウザ上で毎回ライブ実行し、静的成果物として同梱した `priora` クエリ結果は CI テスト（`demo3-web-drift.test.mjs`）で実 CLI の出力と突き合わせて乖離を検知する」構成は、静的ホスティングの制約下で説明の誠実さと再現性を保つ実用的な落としどころでした。

## 実践から得た 3 つの持ち帰りポイント

前回記事の設計思想と、今回の 3 つのデモ実装・検証を通じて確認できた実務上の要点を 3 つにまとめます。

1. **「語彙にない質問」を実行前に止めるガードレールを置く**
   Demo 1 が示すとおり、SAMM Aspect Model のような公開語彙であっても、そのまま検索対象にするだけでは誤照会を防げません。Intent JSON をオントロジーと照合して未定義語彙を実行前に拒否する層を挟むことで、データスペースの接続仕様と AI 利用側の安全性を切り離して担保できます。
2. **組織間の突合は「明示的なマッピング表」だけに限定する**
   Demo 2 で部品名による自動結合を禁止したように、異なる組織や部門のデータを扱うときは「誰がどの対応を認めたか」をマッピング表として固定し、表にないものは `UnmappedPart` として残す方が、誤結合によるサイレントなデータ汚染を防げます。
3. **外部スナップショットは受け入れ検査と「未解決の競合」をセットで返す**
   Demo 3 のように、受け取ったファイルをまずチェックサムで検証し、さらに根拠 URL・SPDX ライセンス・未解決の競合を結果に添えて返すことで、下流の利用者やエージェントが「そのまま使ってよいデータか、人手で確認すべき競合があるか」を判断できる状態を保てます。

まずは [ODS Showcase](https://demo.edgesentry.io/ods/) で Demo 1 の拒否挙動や Demo 3 の改ざんシミュレーションをブラウザ上で触り、手元で任意の Intent や Discovery Service 連携を試したくなった段階で [plm-relate-ontographia-demo](https://github.com/edgesentry/plm-relate-ontographia-demo) の CLI スクリプト（`ods:samm-query`、`ods:bom-check:two-org`、`ods:priora-query`）を動かしてみてください。
