# CLAUDE.md

このファイルは、Claude Code がこのリポジトリで作業する際のガイドラインです。

## プロジェクト概要

React製のシンプルなタスクボードアプリ。テキスト入力でのタスク追加、チェックボックスでの完了/未完了切り替え、削除、完了済みタスクのグレー表示に対応。タスクはブラウザのlocalStorageに保存され、リロードしても消えない。

## デプロイ先

https://crowdfunding0my-sketch.github.io/task-board/

- `main`ブランチへのpushをトリガーに、GitHub Actions（[.github/workflows/deploy.yml](.github/workflows/deploy.yml)）が自動でビルド&デプロイする。
- 手動でのデプロイ操作は不要。pushすれば数十秒後に反映される。

## 技術スタック

- **フレームワーク**: React 18
- **ビルドツール**: Vite 5（`@vitejs/plugin-react`）
- **言語**: JavaScript（JSX）。TypeScriptは未導入
- **スタイリング**: 素のCSS（`App.css` / `index.css`）。CSS-in-JSやUIライブラリは未使用
- **状態管理**: Reactの`useState` / `useEffect`のみ（外部ライブラリなし）
- **永続化**: ブラウザの`localStorage`
- **Lint**: `eslint`を依存関係に含むが、設定ファイルは未整備（`npm run lint`は現状未使用）
- **CI/CD**: GitHub Actions（`actions/upload-pages-artifact` + `actions/deploy-pages`）でGitHub Pagesに自動デプロイ

## Git運用ルール

- **コードに変更を加えるたびに、コミットしてGitHubにプッシュすること。**
  - 変更（新機能追加・修正・リファクタリングなど）が完了したら、そのまま作業を留めず、都度コミット→プッシュまで行う。
  - 変更を溜め込んで後でまとめてプッシュすることは避ける。
- コミットメッセージは変更内容が分かるように簡潔に記述する（日本語・英語どちらでも可）。
- push前に `git status` / `git diff` で差分を確認し、意図しない変更が含まれていないかチェックする。
- force push（`git push --force`）や `git reset --hard` などの破壊的操作は、明示的な指示がない限り行わない。
- 認証情報や `.env` など秘匿情報を含むファイルはコミットしない。

## 開発コマンド

```bash
npm install      # 依存関係のインストール
npm run dev       # 開発サーバー起動（http://localhost:5173）
npm run build     # 本番ビルド（distに出力）
npm run preview   # ビルド後の成果物をローカルでプレビュー
```

## コーディング規約

- **ディレクトリ構成**: `src/`直下にエントリーポイント（`main.jsx`）とコンポーネント（`App.jsx`）、対応するスタイルシート（`App.css`）を配置。コンポーネントが増える場合は`src/components/`を切って分割する。
- **コンポーネントファイル名**: `PascalCase.jsx`（例: `App.jsx`、`TaskItem.jsx`）。1ファイル1コンポーネントを基本とする。
- **スタイルシート**: コンポーネントと同名の`.css`（例: `App.jsx` ↔ `App.css`）をペアで配置し、対応関係を分かりやすくする。
- **関数コンポーネント**: アロー関数ではなく`function ComponentName() { ... }`形式の関数宣言を使う（`App.jsx`に準拠）。
- **イベントハンドラ / 更新関数**: `handleSubmit`のようなDOMイベント直結の関数は`handle`接頭辞、`toggleTask` / `deleteTask`のような状態操作を表す関数は動詞から始める命名にする。
- **state**: `useState`のみで足りる範囲は素の`useState`を使い、外部の状態管理ライブラリは導入しない（現状の規模では不要なため）。
- **CSSクラス名**: `kebab-case`（例: `task-item`、`task-form`、`delete-button`）。状態を表すクラスは`completed`のように単独の形容詞を付与する。
