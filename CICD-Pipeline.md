# CI/CD パイプライン

本プロジェクトの CI/CD は GitHub Actions で構成する。PR 時のコード品質チェック、AI によるコードレビュー、アプリケーションデプロイ、Terraform によるインフラデプロイの 4 種類のパイプラインがある。

## 目次

- [パイプライン一覧](#パイプライン一覧)
- [CI — コード品質チェック](#ci--コード品質チェック)
- [AI コードレビュー](#ai-コードレビュー)
- [Deploy — アプリケーションデプロイ](#deploy--アプリケーションデプロイ)
- [Terraform デプロイ](#terraform-デプロイ)
- [ローカルでの実行方法](#ローカルでの実行方法)
- [必要な GitHub Secrets](#必要な-github-secrets)

---

## パイプライン一覧

| ワークフロー | ファイル | トリガー | 用途 |
|---|---|---|---|
| CI | `ci.yml` | PR (main) | format・lint・typecheck・test・build |
| Claude Code Review | `claude-code-review.yml` | PR / `@claude review` コメント | AI コードレビュー |
| Claude Security Review | `claude-sec-review.yml` | PR / `@claude sec-review` コメント | AI セキュリティレビュー |
| Claude Reply | `claude-reply.yml` | PR レビューコメント `@claude reply` | AI レビュー返信 |
| Deploy | `deploy.yml` | 手動トリガー | フロントエンド・バックエンドのデプロイ |
| Terraform | `terraform.yml` | 手動トリガー | インフラデプロイ |

---

## CI — コード品質チェック

### 概要

ワークフローファイル: `.github/workflows/ci.yml`

`main` ブランチへの PR 時に、フロントエンド・バックエンドそれぞれで 4 つのチェックを並列に実行する。すべてのチェックが通過した後、ビルドチェックを実行する。フロントエンドとバックエンドのジョブも互いに並列で実行される。

```
PR (main)
  ├── Frontend (並列)                    ├── Backend (並列)
  │   ├── format:check  (Prettier)      │   ├── format:check  (Prettier)
  │   ├── lint           (ESLint)       │   ├── lint           (ESLint)
  │   ├── typecheck      (tsc --noEmit) │   ├── typecheck      (tsc --noEmit)
  │   └── test           (Vitest)       │   └── test           (Vitest)
  │         │                           │         │
  │         ▼                           │         ▼
  │   build (vite build)                │   build (wrangler build)
```

### 各ステップの詳細

| ステップ | コマンド | ツール | 説明 |
|---|---|---|---|
| format:check | `prettier --check .` | Prettier | コードフォーマットの一貫性を検証する。修正は行わず差分の有無のみ確認する |
| lint | `eslint .` | ESLint (flat config) | 静的解析を実行し、構文エラーや非推奨パターンを検出する |
| typecheck | `tsc --noEmit` | TypeScript | 型チェックのみ実行する。出力ファイルは生成しない |
| test | `vitest run` | Vitest | ユニットテストを実行する |
| build | `vite build` / `wrangler build` | Vite / Wrangler | ビルドが正常に完了するか検証する。4 つのチェックがすべて通過した後に実行される |

### ツール構成

#### フロントエンド

| ツール | 設定ファイル | 備考 |
|---|---|---|
| ESLint | `frontend/eslint.config.js` | typescript-eslint + eslint-plugin-solid |
| Prettier | `frontend/.prettierrc` | |
| Vitest | `frontend/vitest.config.ts` | jsdom 環境 + vite-plugin-solid |
| TypeScript | `frontend/tsconfig.json` | `strict: true`, `jsx: preserve`, `jsxImportSource: solid-js` |

#### バックエンド

| ツール | 設定ファイル | 備考 |
|---|---|---|
| ESLint | `backend/eslint.config.js` | typescript-eslint |
| Prettier | `backend/.prettierrc` | |
| Vitest | `backend/vitest.config.ts` | node 環境、`cloudflare:workers` はモックでエイリアス |
| TypeScript | `backend/tsconfig.json` | `strict: true`, `types: ["@cloudflare/workers-types"]` |

### ESLint 共通ルール

両プロジェクトとも以下のルールを設定している。

```js
"@typescript-eslint/no-unused-vars": ["error", { argsIgnorePattern: "^_" }]
```

未使用の引数はプレフィックスに `_` を付けることで許可する。

### テストファイルの配置

テストファイルは各プロジェクトの `src/__tests__/` ディレクトリに配置する。

```
frontend/src/__tests__/App.test.tsx
backend/src/__tests__/health.test.ts
```

---

## AI コードレビュー

### Claude Code Review

ワークフローファイル: `.github/workflows/claude-code-review.yml`

PR が作成・更新されたとき、または PR コメントで `@claude review` と記述したときに実行される。

**レビュー観点:**

- コードの可読性・保守性
- ロジックの正確性
- パフォーマンス上の問題
- エラーハンドリング

レビューコメントは日本語で出力される。

### Claude Security Review

ワークフローファイル: `.github/workflows/claude-sec-review.yml`

PR が作成・更新されたとき、または PR コメントで `@claude sec-review` と記述したときに実行される。

**レビュー観点:**

- OWASP Top 10（インジェクション、XSS、CSRF 等）
- 認証・認可の不備
- 機密情報の漏洩（ハードコードされたシークレット、ログ出力等）
- 入力バリデーションの不足
- 依存パッケージの既知の脆弱性

問題が見つからなかった場合も、確認した項目が報告される。

### Claude Reply

ワークフローファイル: `.github/workflows/claude-reply.yml`

PR のレビューコメントに `@claude reply` を含めると、該当箇所のコードを確認し修正内容の妥当性を判断して返信する。

### 使い方まとめ

| コマンド | 場所 | 動作 |
|---|---|---|
| (自動) | PR 作成・更新時 | コードレビュー + セキュリティレビューが自動実行 |
| `@claude review` | PR コメント | コードレビューを手動でトリガー |
| `@claude sec-review` | PR コメント | セキュリティレビューを手動でトリガー |
| `@claude reply` | PR レビューコメント | コメントへの AI 返信をトリガー |

---

## Deploy — アプリケーションデプロイ

### 概要

ワークフローファイル: `.github/workflows/deploy.yml`

手動トリガー (`workflow_dispatch`) でブランチ・デプロイ対象・環境を選択して実行する。フロントエンドは Cloudflare Pages、バックエンドは Cloudflare Workers にデプロイする。

| パラメータ | 選択肢 | 説明 |
|---|---|---|
| ブランチ | (GitHub UI で選択) | デプロイするブランチ |
| target | `frontend` / `backend` / `both` | デプロイ対象 |
| environment | `dev` / `stg` / `prod` | 対象環境 |

### 実行フロー

```
手動トリガー (ブランチ・target・environment を選択)
  │
  ├── Frontend (target が frontend or both)
  │     npm ci → vite build → wrangler pages deploy
  │     → Cloudflare Pages: ag-opesys-{env}
  │
  └── Backend (target が backend or both)
        npm ci → wrangler deploy
        → Cloudflare Workers: ag-opesys-{env}-api
```

`both` を選択した場合、フロントエンドとバックエンドは並列にデプロイされる。

### デプロイ先リソース名

| 環境 | フロントエンド (Pages) | バックエンド (Workers) |
|---|---|---|
| dev | `ag-opesys-dev` | `ag-opesys-dev-api` |
| stg | `ag-opesys-stg` | `ag-opesys-stg-api` |
| prod | `ag-opesys-prod` | `ag-opesys-prod-api` |

### 運用上の注意

- `prod` 環境へのデプロイは GitHub Environments に承認者 (required reviewers) を設定することを推奨する
- デプロイ前に CI のチェックが通過していることを確認すること

---

## Terraform デプロイ

ワークフローファイル: `.github/workflows/terraform.yml`

Terraform によるインフラデプロイの詳細は [Infrastructure](Infrastructure) を参照。

---

## ローカルでの実行方法

CI と同じチェックをローカルで実行できる。

### フロントエンド

```bash
cd frontend

# フォーマットチェック（修正なし）
npm run format:check

# フォーマット修正
npm run format

# Lint
npm run lint

# 型チェック
npm run typecheck

# テスト
npm run test
```

### バックエンド

```bash
cd backend

# フォーマットチェック（修正なし）
npm run format:check

# フォーマット修正
npm run format

# Lint
npm run lint

# 型チェック
npm run typecheck

# テスト
npm run test
```

> **注意:** `format` コマンドはファイルを直接修正する。CI では `format:check` を使用しており、修正は行わない。

---

## 必要な GitHub Secrets

CI ワークフローに追加の Secrets は不要である。

### AI コードレビュー

| Secret 名 | 用途 |
|---|---|
| `ANTHROPIC_API_KEY` | Claude Code Review / Security Review / Reply で使用する Anthropic API キー |

### Deploy

| Secret 名 | 用途 |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API トークン |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare アカウント ID |

> **注意:** Terraform ワークフローと同じ Secrets を使用する。GitHub Environments (`dev`, `stg`, `prod`) に設定することを推奨する。

### Terraform

Terraform 用の Secrets は [Infrastructure — 必要な GitHub Secrets](Infrastructure#必要な-github-secrets) を参照。
