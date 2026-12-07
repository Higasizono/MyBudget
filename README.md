# 家計簿アプリ（MyBudget）

収入・支出を記録し、月ごとの集計と予算の消化状況をグラフで確認できる家計簿アプリ。
フルスタック開発の学習を目的としたスクール課題リポジトリ。

## 概要

| 項目 | 内容 |
|------|------|
| 背景・目的 | データの集計（月別・カテゴリ別）とグラフ表示、REST API を通したデータの保存を実践的に身につけるスクール課題 |
| 対象ユーザー | 本人のみ（外部公開なし、認証なし） |
| 利用環境 | Web ブラウザ（PC のみ、最小画面幅 1024px 以上） |

## 現在のフェーズ

HTML・CSS・JavaScript だけで作るプロトタイプ（`prototype/index.html`）の段階。データはブラウザの `localStorage` に保存する。

プロトタイプが確定したら、次の構成に移す予定。

| レイヤー | 予定している技術 |
|----------|------------------|
| フロントエンド | Vue 3 / TypeScript / Vite |
| バックエンド | Python / FastAPI |
| データベース | MySQL 8 |
| インフラ | AWS（EC2 / RDS for MySQL）/ Nginx / Terraform |

## ディレクトリ構成

```
.
├── docs/       # 要件定義などのドキュメント
└── prototype/  # HTML・CSS・JavaScript のプロトタイプ
```

## プロトタイプの開き方

サーバーは不要。`prototype/index.html` をブラウザで直接開く。

```bash
open prototype/index.html
```

## ドキュメント

| ドキュメント | 説明 |
|-------------|------|
| [要件定義書](docs/requirements.md) | プロジェクト概要・非機能要件・スコープ外 |
| [機能一覧](docs/features.md) | 機能ID（C-xx / T-xx / G-xx / S-xx / M-xx / D-xx）と概要の一覧 |
| [画面要件](docs/screen-requirements.md) | 画面一覧・表示要件・インタラクション仕様・入力チェック |

## 開発フロー

Issue 駆動で開発する（`type/issue番号-説明` 形式のブランチ名、PR 経由でマージ、main への直接 push は禁止）。詳細は [CLAUDE.md](CLAUDE.md) を参照。
