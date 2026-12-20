# zenn

[Zenn](https://zenn.dev/yohei) 向けの記事原稿と執筆企画を管理するリポジトリです（**Zenn 専用**）。

LinkedIn 向けの英語記事・投稿下書きは、別リポジトリ [yohei1126/writing](https://github.com/yohei1126/writing/tree/main/linkedin) の `linkedin/` で管理します。

## テーマ

知識グラフ・オントロジー・Graph RAG・AI エージェントを軸に、次の領域の設計と実装を扱います。

- サプライチェーン影響分析と論理フェデレーション（Graph Contract / Bridge Keys）
- オントロジー駆動の根拠付き検索（Ontographia / Priora）
- 製造業の設計・品証・製造データ統合、PLM、Open Dataspaces（ODS）
- マルチモーダルデータ基盤、ロボティクス、HPC など隣接する技術領域

記事は Problem / Design / Build の三部作を基本構成とします。

## リポジトリの見方

| パス | 内容 |
| :--- | :--- |
| `articles/` | Zenn 公開原稿（front matter 付き Markdown） |
| `instructions/` | 連載企画・執筆計画・設計メモ |
| `images/` | 記事用画像 |
| `diagram-sources/` | 図のソース |
| `slides/` | 登壇資料 |
| `books/` | Zenn 本 |

記事は [Zenn @yohei](https://zenn.dev/yohei) で公開しています。エージェント向けのファイル索引と執筆ルールは [AGENTS.md](AGENTS.md) にあります。

## 執筆・プレビュー

```bash
npm install
npx zenn preview
```

記事は `articles/` に `YYYY-MM-DD-slug.md` 形式で配置します。連載の背景や用語は `instructions/` の企画メモを参照してください。

## 関連リポジトリ

- [yohei1126/writing](https://github.com/yohei1126/writing) — LinkedIn など Zenn 以外の記事・投稿
- [yohei1126/supply-chain-impact-analysis-agent](https://github.com/yohei1126/supply-chain-impact-analysis-agent) — サプライチェーン影響分析エージェントのコンパニオン実装

## ライセンス・公開

記事本文の著作権は著者に帰属します。公開先: [Zenn @yohei](https://zenn.dev/yohei)
