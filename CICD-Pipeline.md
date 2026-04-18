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
| Deploy | `deploy.yml` | 手動トリガー | スタッフ UI・オーナー UI・バックエンドのデプロイ |
| Terraform | `terraform.yml` | 手動トリガー | インフラデプロイ |

---

## CI — コード品質チェック

### 概要

ワークフローファイル: `.github/workflows/ci.yml`

`main` ブランチへの PR 時に、staff-ui・owner-ui・バックエンドそれぞれで 4 つのチェックを並列に実行する。すべてのチェックが通過した後、ビルドチェックを実行する。各プロジェクトのジョブも互いに並列で実行される。

```
PR (main)
  ├── Staff UI (並列)              ├── Owner UI (並列)              ├── Backend (並列)
  │   ├── format:check             │   ├── format:check             │   ├── format:check
  │   ├── lint                     │   ├── lint                     │   ├── lint
  │   ├── typecheck                │   ├── typecheck                │   ├── typecheck
  │   └── test                     │   └── test                     │   └── test
  │         │                      │         │                      │         │
  │         ▼                      │         ▼                      │         ▼
  │   build (vite build)           │   build (vite build)           │   build (tsc)
```

### 各ステップの詳細

| ステップ | コマンド | ツール | 説明 |
|---|---|---|---|
| format:check | `prettier --check .` | Prettier | コードフォーマットの一貫性を検証する。修正は行わず差分の有無のみ確認する |
| lint | `eslint .` | ESLint (flat config) | 静的解析を実行し、構文エラーや非推奨パターンを検出する |
| typecheck | `tsc --noEmit` | TypeScript | 型チェックのみ実行する。出力ファイルは生成しない |
| test | `vitest run` | Vitest | ユニットテストを実行する |
| build | `vite build` / `tsc` | Vite / TypeScript | ビルドが正常に完了するか検証する。4 つのチェックがすべて通過した後に実行される |

### ツール構成

#### フロントエンド (staff-ui / owner-ui 共通)

設定ファイルは `staff-ui/` と `owner-ui/` それぞれに配置されているが、内容は同一である。

| ツール | 設定ファイル | 備考 |
|---|---|---|
| ESLint | `{staff-ui,owner-ui}/eslint.config.js` | typescript-eslint + eslint-plugin-solid |
| Prettier | `{staff-ui,owner-ui}/.prettierrc` | |
| Vitest | `{staff-ui,owner-ui}/vitest.config.ts` | jsdom 環境 + vite-plugin-solid |
| TypeScript | `{staff-ui,owner-ui}/tsconfig.json` | `strict: true`, `jsx: preserve`, `jsxImportSource: solid-js` |

#### バックエンド

| ツール | 設定ファイル | 備考 |
|---|---|---|
| ESLint | `backend/eslint.config.js` | typescript-eslint |
| Prettier | `backend/.prettierrc` | |
| Vitest | `backend/vitest.config.ts` | node 環境 |
| TypeScript | `backend/tsconfig.json` | `strict: true`, `types: ["node"]`, `outDir: "./dist"` |

### ESLint 共通ルール

両プロジェクトとも以下のルールを設定している。

```js
"@typescript-eslint/no-unused-vars": ["error", { argsIgnorePattern: "^_" }]
```

未使用の引数はプレフィックスに `_` を付けることで許可する。

### テストファイルの配置

テストファイルは各プロジェクトの `src/__tests__/` ディレクトリに配置する。

```
staff-ui/src/__tests__/App.test.tsx
owner-ui/src/__tests__/App.test.tsx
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

手動トリガー (`workflow_dispatch`) でブランチ・デプロイ対象・環境を選択して実行する。フロントエンドは Cloudflare Pages、バックエンドは Google Cloud Run にデプロイする。

| パラメータ | 選択肢 | 説明 |
|---|---|---|
| ブランチ | (GitHub UI で選択) | デプロイするブランチ |
| target | `staff-ui` / `owner-ui` / `backend` / `all` | デプロイ対象 |
| environment | `dev` / `stg` / `prod` | 対象環境 |

### 実行フロー

```
手動トリガー (ブランチ・target・environment を選択)
  │
  ├── Staff UI (target が staff-ui or all)
  │     npm ci → vite build → wrangler pages deploy
  │     → Cloudflare Pages: ag-opesys-{env}-staff
  │
  ├── Owner UI (target が owner-ui or all)
  │     npm ci → vite build → wrangler pages deploy
  │     → Cloudflare Pages: ag-opesys-{env}-owner
  │
  └── Backend (target が backend or all)
        WIF 認証 (google-github-actions/auth)
         → docker build --target runner
         → docker push (Artifact Registry)
         → deploy-cloudrun@v2
        → Cloud Run: ag-opesys-{env}-api
```

`all` を選択した場合、staff-ui・owner-ui・バックエンドは並列にデプロイされる。

### デプロイ先リソース名

| 環境 | Staff UI (Pages) | Owner UI (Pages) | バックエンド (Cloud Run) |
|---|---|---|---|
| dev | `ag-opesys-dev-staff` | `ag-opesys-dev-owner` | `ag-opesys-dev-api` |
| stg | `ag-opesys-stg-staff` | `ag-opesys-stg-owner` | `ag-opesys-stg-api` |
| prod | `ag-opesys-prod-staff` | `ag-opesys-prod-owner` | `ag-opesys-prod-api` |

バックエンドの Docker イメージは Artifact Registry の `{gcp-region}-docker.pkg.dev/{gcp-project}/ag-opesys-{env}-api/ag-opesys-{env}-api` リポジトリにプッシュされ、タグは `$GITHUB_SHA` を使用する。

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

### フロントエンド (staff-ui / owner-ui)

各 UI で同じコマンドを使用する。以下は `staff-ui` の例。`owner-ui` の場合は `cd owner-ui` に置き換える。

```bash
cd staff-ui   # または cd owner-ui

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

#### フロントエンド (Cloudflare Pages)

| Secret 名 | 用途 |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API トークン (Pages デプロイ用) |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare アカウント ID |

#### バックエンド (Google Cloud Run, WIF)

環境ごとの GitHub Environment (`dev` / `stg` / `prod`) に **Variables** として設定する。Service Account キーは WIF を利用するため不要。

| 名前 | 種別 | 用途 |
|---|---|---|
| `GCP_PROJECT_ID` | Variable | GCP プロジェクト ID |
| `GCP_REGION` | Variable | GCP リージョン (例: `asia-northeast1`) |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | Variable | WIF プロバイダのフルリソース名 (Terraform `workload_identity_provider` 出力) |
| `GCP_DEPLOYER_SA_EMAIL` | Variable | デプロイ用 SA のメール (Terraform `deployer_service_account_email` 出力) |

> **注意:** GitHub Environments (`dev`, `stg`, `prod`) に設定することを推奨する。`prod` には承認者 (required reviewers) を設定する。

### Terraform

Terraform 用の Secrets は [Infrastructure — 必要な GitHub Secrets](Infrastructure#必要な-github-secrets) を参照。
