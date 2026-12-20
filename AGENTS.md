# AGENTS.md

エージェント向け索引。このリポジトリで作業する前に読む。`README.md` は人間向けのハイレベル概要、本ファイルはエージェント向けのファイル索引と作業ルールを担う。

- `README.md` には現在どの連載を進めているか（進行状況・公開状況）を書かない。連載の終了や開始のたびに更新が必要になるため。
- 詳細なファイル索引・用語・執筆ルールは本ファイルに集約する。

## リポジトリの目的

**Zenn 専用**の連載原稿（`articles/`）と執筆企画（`instructions/`）の管理。主題は **エンタープライズ向け Graph RAG / 論理フェデレーション / Graph Contract**。題材は **サプライチェーン影響分析**（ebom / routing / sourcing）を起点に、オントロジー駆動の根拠付き検索（Ontographia / Priora）、製造業の設計・品証・製造、PLM、ODS、マルチモーダル、ロボティクスへ広がる。

LinkedIn 向け英語記事・投稿は本リポジトリ外: [yohei1126/writing](https://github.com/yohei1126/writing/tree/main/linkedin)（`linkedin/`）。

ODS（Open Dataspaces）接続は Season 3 以降の企画。宣伝記事ではなく **実装者視点のマッピングと摩擦の記録** が貢献方針。

## 最初に読むファイル

| 優先 | パス | 用途 |
| :---: | :--- | :--- |
| 1 | タスクに応じた企画ファイル（下記「instructions 索引」） | 連載の背景・用語・執筆方針 |
| 2 | 対象記事のシリーズ（下記「記事シリーズ索引」） | 既存原稿の確認 |
| 3 | `README.md` | 人間向け概要 |

## ディレクトリと gitignore

| パス | コミット | 説明 |
| :--- | :---: | :--- |
| `articles/` | ○ | 公開原稿。front matter 必須 |
| `instructions/` | ○ | 企画メモ・設計メモ。記事執筆の正本 |
| `images/` | ○ | 記事画像 |
| `diagram-sources/` | ○ | 図のソース（SVG 等） |
| `slides/` | ○ | 登壇資料（`slides/**/*.pdf` は gitignore） |
| `books/` | ○ | Zenn 本 |
| `raw/` | × | 外部資料 md/PDF（ODS, LanceDB 等）。ローカルのみ |
| `analytics/` | × | 調査・分析メモ。ローカルのみ |

## instructions 索引

### 連載企画・設計（Season 0–5）

| 対象 | ファイル | 内容 |
| :--- | :--- | :--- |
| Season 0 | `instructions/season0-ontology-kg-series-plan.md` | 知識グラフとオントロジーの源流（企画） |
| Season 0 | `instructions/season0-part1-outline.md`, `season0-part2-outline.md`, `season0-part3-outline.md` | 第1–3部アウトライン |
| Season 2 実装整合 | `instructions/supply-chain-neo4j-migration-plan.md` | LanceDB → Neo4j 移行設計 |
| Season 2 実装整合 | `instructions/plan-20260706-01.md` | 第3部と実装リポジトリのアライメント |
| Season 2 レビュー | `instructions/supply-chain-series-articles-review.md`, `feedback-20260707-01.md` | 第1・2部のレビュー記録 |
| Season 3 索引 | `instructions/season3-trusted-federation-series-plan.md` | Season 3 テーマ総覧・ODS インサイト・執筆順 |
| Season 3A | `instructions/season3-production-trust-series-plan.md` | 社内本番運用（Evidence・監査・契約進化） |
| Season 3B / Epilogue / 4 | `instructions/season3-b2b-ods-connection-plan.md` | B2B / ODS / L4 OSS 接続 |
| ODS 世界観 | `instructions/ods-owa-vs-cwa-worldview.md` | OWA/CWA・セマンティック Web 系譜 |
| Season 4 | `instructions/plan-ontology-kg-modern-3articles.md` | オントロジー活用レベル（L0–L5）3部作 |
| Season 5 | `instructions/season5-design-qa-mfg-sample-implementation.md` | 設計・品証・製造マルチモーダル知見統合のサンプル実装指示 |

### 別シリーズ・書籍・登壇

| 対象 | ファイル | 内容 |
| :--- | :--- | :--- |
| World Model × Lance | `instructions/season-wm-lance-series-plan.md` | 独立シリーズ企画（Lance / LanceDB / DuckDB） |
| World Model × Lance | `instructions/plan-multimodal-lance-duckdb-article.md` | マルチモーダルデータ基盤 2部作の執筆企画 |
| World Model × Lance | `instructions/LANCE.md` | 製造 ML 向け Lance 記事構成案 |
| Zenn 本 | `instructions/zenn-book-meaning-layer-series-plan.md` | 「意味の層」書籍構成案 |
| MLOps 勉強会 | `instructions/plan-mlops-meetup-meaning-layer-graph-talk.md` | 発表企画（20分） |
| MLOps 勉強会 | `instructions/script-mlops-meetup-meaning-layer-graph-talk.md` | 発表原稿 |
| MLOps 勉強会 | `slides/mlops-meaning-layer-2026/` | スライド（Marp / プレビュー HTML） |
| Python Asia 2027 | `instructions/plan-python-asia-2027-proposals.md` | セッション提案書（3案） |
| 過去の執筆指示 | `instructions/INSTRUCTIONS-2025-07-02.md`, `instructions-2025-08-15.md` | 2025 年の登壇・執筆メモ |

## 記事シリーズ索引（`articles/`）

| シリーズ | 記事ファイル |
| :--- | :--- |
| Season 1（仮想グラフ） | `2026-05-30-vkg-strategy-what.md`, `2026-05-30-vkg-strategy2.md`, `2026-05-30-vkg-strategy3.md` |
| Season 2（論理フェデレーション） | `2026-06-06-supply-chain-impact-analysis-agent.md`, `...agent2.md`, `...agent3.md` |
| Season 3（プラットフォーム・オントロジー） | `2026-06-17-databricks-genie-ontology-ontorank.md`, `2026-06-24-snowflake-cortex-sense-genie-ontology.md` |
| Season 4（オントロジー活用レベル） | `2026-06-28-kg-ontology-redefinition.md`（第1部）, `2026-06-28-kg-ontology-modern-architecture.md`（第2部）, `2026-06-28-kg-ontology-implementation-walkthrough.md`（第3部） |
| Season 5（設計・品証・製造） | `2026-07-20-design-qa-mfg-knowledge-silos.md`（第1部）, `2026-07-20-design-qa-mfg-multimodal-model.md`（第2部）, `2026-07-20-design-qa-mfg-shift-left.md`（第3部） |
| Ontographia | `2026-09-08-ontographia-template-cost.md`（第1部）, `2026-09-08-ontographia-intent-first-design.md`（第2部）, `2026-09-08-ontographia-eval-and-roadmap.md`（第3部）, `2026-10-22-ontographia-release-findings.md`（第4部） |
| マルチモーダル / Lance | `2026-0217-lance-opendal.md`, `2026-0218-lance-opendal.md`, `2026-07-06-multimodal-data-foundation-lance-duckdb.md`, `2026-07-13-multimodal-lance-duckdb-query-surfaces.md` |
| 製造業 AI 検証 / PLM / データスペース | `2026-12-13-jp-de-dataspace-lean-plm-culture.md`, `2026-12-14-dataspace-plm-priora-demos.md`, `2026-12-19-manufacturing-ai-verification-core.md`, `2026-12-19-priora-ontographia-72q-eval.md`, `2026-12-20-engraphia-offline-verification-prov-o.md`, `2026-12-20-manufacturing-ai-verifiable-review.md` |
| HPC | `2026-09-25-hpc-workload-design-part1-fundamentals.md`, `2026-09-25-hpc-workload-design-part2-google-cloud.md` |
| ロボティクス / Physical AI | `2026-10-16-physical-ai-grok-cursor-mac-worker.md`, `2026-11-03-so101-sponge-paper-real-robot-walls.md`, `2026-12-23-antigravity-mujoco-apple-mps-dev-env.md`, `2026-12-23-so101-act-vs-classical-control.md` |
| ツール / OSS | `2026-10-25-md-deck-from-chat-to-release.md` |
| 単発（2025–2026） | `articles/2025-11-19-*.md`, `articles/2026-01-31-*.md`, `articles/2026-05-19-*.md`, `articles/2026-05-24-*.md`, `articles/2026-05-25-*.md`, `articles/20250815_why_graph_rag.md` |
| 過去記事（2019–2024） | `articles/2019-*.md`〜`articles/2024-*.md`（Snowflake・データ基盤・キャリア等） |

記事の一覧は `ls articles/` または glob で確認する。各記事の `published` は front matter を参照。

## 外部リポジトリ（リポジトリ外）

| パス / URL | 役割 |
| :--- | :--- |
| `github.com/yohei1126/supply-chain-impact-analysis-agent` | Season 2 コンパニオン実装（Neo4j, Graph Contract, tools） |
| `github.com/yohei1126/writing`（`linkedin/`） | LinkedIn 英語記事・投稿下書き |
| `github.com/yohei1126/agent-skills`（`visual-color/`, `visual-diagram/`） | 配色と図のスキル。参照は main の blob URL |
| `github.com/yohei1126/md-deck` | Markdown からスライド PDF を生成する OSS |
| `github.com/edgesentry/ontographia` | Ontographia（Intent-first・決定論的 Cypher・評価） |
| `github.com/edgesentry/priora` | Priora（グラフ / Parquet スナップショット） |
| `github.com/yohei1126/so101-manipulation` | SO-101 古典制御・MuJoCo 検証 |
| `github.com/yohei1126/lerobot-so101-pick-and-place` | SO-101 模倣学習（ACT）実装 |
| `/Users/yoheionishi/work/open-dataspaces/` | ODS L4 OSS クローン（SDK-for-semantics, L4-discovery-*, L4-crawler-service 等） |

## 核心用語（シリーズ ↔ ODS）

| シリーズ | ODS / DPQM |
| :--- | :--- |
| Graph Contract Identity | Ontology Product / OSI |
| Bridge Keys, Federation Joins | DAD / Discovery |
| registry, Quality Gates | IUC / Usage Control |
| プランナー → 決定論的 Cypher | Ontology Query → Data Query |
| `ontology/schema.py` (Pydantic) | Closed 側意味・Data Product |
| `graph_contract.yaml` | 社内意味契約 + Federation Joins |

**Graph Contract** は実装では `ontology/contract/graph_contract.yaml`（旧 `graph_context.yaml` からリネーム済み）。

## 記事執筆ルール

- 応答・記事本文は **日本語**
- **日本語技術文書の推敲規範**: 記事の執筆および推敲時には、必ず `~/.agents/skills/japanese-tech-writing/SKILL.md` の規範を適用する（パラグラフライティング、論証の厳密さ・ツッコミどころの排除、読み手の負荷管理、LLM特有の空句・過剰な修飾や擬人化の排除、冗長の排除）。
- **Zenn 記事の推敲規範**: 記事本文の執筆および推敲時には、`~/.agents/skills/zenn-article/SKILL.md` も適用する。
- **PR 前レビュー**: `articles/` 配下のファイルを追加または変更する PR を開く前、およびその PR を更新する前に、記事本文へ `japanese-tech-writing` と `zenn-article` のレビューを適用する。未レビューの下書きを PR の先端コミットにしない。
- **配色**: カバー、図、記事画像で配色が必要なときは [visual-color/SKILL.md](https://github.com/yohei1126/agent-skills/blob/main/visual-color/SKILL.md) に従う。スキル本文をこのリポジトリへコピーしない。
- **図**: カバー、図、記事画像を描くときは [visual-diagram/SKILL.md](https://github.com/yohei1126/agent-skills/blob/main/visual-diagram/SKILL.md) に従う。スキル本文をこのリポジトリへコピーしない。
- 連載は **Problem / Design / Build** の型を維持
- 新 Season 執筆前に該当 `instructions/*.md` を読み、用語を企画メモに合わせる
- ODS 記事: ODP 網羅・IPA 逐語解説・法務詳細は **やらない**（`season3-b2b-ods-connection-plan.md` §9）
- Season 3A 完成前に B2B/ODS 本編を混ぜない（Epilogue は 1 段落の伏線まで）
- `instructions/` の更新はユーザー明示時のみ（記事執筆タスクで企画変更が必要なら提案して確認）
- git commit はユーザー明示時のみ
- `raw/`, `analytics/` は gitignore。参照用にローカルで読む

## ODS・調査素材（ローカル）

| パス | 内容 |
| :--- | :--- |
| `raw/ods/` | ODS-RAM, ODP (L2/L3/L4), 入門ガイド, Developer Guide の md |
| `analytics/ods/sdk-for-semantics-overview.md` | L4 SDK 実装の仕組み |
| `raw/lancedb/` | World Model × Lance の論文・ブログ要約 |

## プレビュー

```bash
npm install
npx zenn preview
```

## タスク別クイックパス

| タスク | 読むもの |
| :--- | :--- |
| **記事の執筆・推敲全般** | `~/.agents/skills/japanese-tech-writing/SKILL.md`（文章規範）、`~/.agents/skills/zenn-article/SKILL.md`（Zenn 記事体裁）。`articles/` を変える PR の前に両方で本文をレビューする |
| 配色（カバー・図・記事画像） | [visual-color/SKILL.md](https://github.com/yohei1126/agent-skills/blob/main/visual-color/SKILL.md) |
| 図（カバー・図・記事画像） | [visual-diagram/SKILL.md](https://github.com/yohei1126/agent-skills/blob/main/visual-diagram/SKILL.md) |
| Season 2 記事修正 | `plan-20260706-01.md`, コンパニオン repo, agent/agent2/agent3 |
| Season 3A 執筆 | `season3-production-trust-series-plan.md` |
| ODS / B2B 執筆 | `season3-b2b-ods-connection-plan.md`, `ods-owa-vs-cwa-worldview.md`, `raw/ods/`, `analytics/ods/` |
| Season 0 執筆 | `season0-ontology-kg-series-plan.md`, part outlines |
| Season 4 執筆 | `plan-ontology-kg-modern-3articles.md`, 第1–3部記事 |
| Season 5 サンプル実装 | `season5-design-qa-mfg-sample-implementation.md`, 第1–3部記事 |
| マルチモーダル / Lance 執筆 | `season-wm-lance-series-plan.md`, `plan-multimodal-lance-duckdb-article.md`, `raw/lancedb/` |
| Ontographia 記事修正 | `articles/2026-09-08-ontographia-*.md`, `articles/2026-10-22-ontographia-release-findings.md`, `edgesentry/ontographia` |
| 製造業 AI 検証 / PLM 記事 | `articles/2026-12-19-*.md`, `articles/2026-12-20-*.md`, `articles/2026-12-13-*.md`, `articles/2026-12-14-*.md` |
| ロボティクス / SO-101 記事 | `articles/2026-11-03-*.md`, `articles/2026-12-23-*.md`, `so101-manipulation`, `lerobot-so101-pick-and-place` |
| 用語の古典的背景 | Season 0 企画、Season 1 第3部 |

## 成功基準（Season 3 全体）

- Graph Contract / Bridge Keys が OSI/DAD/IUC の **別名再発明** に見えない
- 「Bridge Key を社外に渡すだけ」が IUC 的に **不十分** と説明できる
- L4 OSS 接続で仕様外の **摩擦** を1つ以上記録できる

詳細: `instructions/season3-trusted-federation-series-plan.md` §4
