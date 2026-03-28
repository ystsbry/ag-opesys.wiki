# Infrastructure

本プロジェクトのインフラストラクチャは Terraform で管理し、Cloudflare R2 を state バックエンドとして利用する。デプロイは GitHub Actions による手動トリガーで実行する。

## 目次

- [利用サービス](#利用サービス)
- [ディレクトリ構成](#ディレクトリ構成)
- [モジュール概要](#モジュール概要)
- [環境構成](#環境構成)
- [Terraform State 管理](#terraform-state-管理)
- [GitHub Actions によるデプロイ](#github-actions-によるデプロイ)
- [ローカルでの実行方法](#ローカルでの実行方法)

---

## 利用サービス

| サービス | 用途 |
|---|---|
| Cloudflare Workers | バックエンド API のホスティング |
| Auth0 | 認証・認可 |
| Neon | データベース (PostgreSQL) |
| Cloudflare R2 | Terraform state の保管 |

## ディレクトリ構成

```
infra/
├── .gitignore
├── modules/                        # 再利用可能なモジュール
│   ├── cloudflare/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── auth0/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── neon/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
└── environments/                   # 環境ごとのエントリーポイント
    ├── dev/
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── outputs.tf
    │   └── terraform.tfvars.example
    ├── stg/
    └── prod/
```

## モジュール概要

### cloudflare

Cloudflare Workers Script のデプロイを管理する。

| リソース | 説明 |
|---|---|
| `cloudflare_workers_script.api` | Workers スクリプトのデプロイ |

カスタムドメインや Workers Route はコメントアウトで用意済み。必要に応じて有効化する。

### auth0

Auth0 のアプリケーションと API リソースサーバーを管理する。

| リソース | 説明 |
|---|---|
| `auth0_client.spa` | SPA 用アプリケーション (OIDC 準拠) |
| `auth0_resource_server.api` | API リソースサーバー |

callback URL、logout URL、web origins は環境ごとに異なる値を設定する。

### neon

Neon プロジェクト・ブランチ・エンドポイント・データベース・ロールを管理する。

| リソース | 説明 |
|---|---|
| `neon_project.main` | Neon プロジェクト (リージョン: aws-ap-northeast-1) |
| `neon_branch.main` | メインブランチ |
| `neon_endpoint.main` | コンピュートエンドポイント (read_write) |
| `neon_database.main` | データベース |
| `neon_role.app` | アプリケーション用ロール |

---

## 環境構成

| 環境 | 用途 | フロントエンド URL |
|---|---|---|
| dev | ローカル開発 | `http://localhost:3000` |
| stg | ステージング検証 | `https://stg.ag-opesys.example.com` |
| prod | 本番 | `https://ag-opesys.example.com` |

各環境は同一のモジュールを参照し、環境固有の値（URL、リソース名のサフィックス等）のみが異なる。

---

## Terraform State 管理

Terraform state は Cloudflare R2 に保管する。R2 は S3 互換 API を提供するため、Terraform の `s3` backend を使用する。

### バケット構成

- **バケット名:** `ag-opesys-tfstate`
- **state ファイルパス:**
  - dev: `dev/terraform.tfstate`
  - stg: `stg/terraform.tfstate`
  - prod: `prod/terraform.tfstate`

### backend 設定

各環境の `main.tf` に以下の backend ブロックが定義されている。

```hcl
backend "s3" {
  bucket                      = "ag-opesys-tfstate"
  key                         = "<環境名>/terraform.tfstate"
  region                      = "auto"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_region_validation      = true
  skip_requesting_account_id  = true
  skip_s3_checksum            = true
  use_path_style              = true
}
```

### R2 バケットの事前作成

Terraform state を保管するための R2 バケットは、Terraform 管理外で事前に作成する必要がある。

```bash
# Wrangler CLI で作成
npx wrangler r2 bucket create ag-opesys-tfstate
```

また、R2 の API トークン（S3 互換）を Cloudflare ダッシュボードから発行する。

---

## GitHub Actions によるデプロイ

### ワークフロー概要

ワークフローファイル: `.github/workflows/terraform.yml`

手動トリガー (`workflow_dispatch`) で環境とアクションを選択して実行する。

| パラメータ | 選択肢 | 説明 |
|---|---|---|
| environment | `dev` / `stg` / `prod` | 対象環境 |
| action | `plan` / `apply` | 実行するアクション |

### 実行フロー

```
手動トリガー
  ↓
terraform init
  ↓
terraform fmt -check
  ↓
terraform validate
  ↓
terraform plan -out=tfplan
  ↓
(action が apply の場合のみ)
terraform apply tfplan
```

### 必要な GitHub Secrets

リポジトリの Settings > Secrets and variables > Actions、または GitHub Environments (`dev`, `stg`, `prod`) に以下の Secrets を登録する。

#### R2 バックエンド用

| Secret 名 | 説明 |
|---|---|
| `R2_ACCESS_KEY_ID` | R2 API トークンの Access Key ID |
| `R2_SECRET_ACCESS_KEY` | R2 API トークンの Secret Access Key |

#### Cloudflare

| Secret 名 | 説明 |
|---|---|
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare アカウント ID |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API トークン |
| `CLOUDFLARE_ZONE_ID` | Cloudflare ゾーン ID |

#### Auth0

| Secret 名 | 説明 |
|---|---|
| `AUTH0_DOMAIN` | Auth0 テナントドメイン (例: `example.us.auth0.com`) |
| `AUTH0_CLIENT_ID` | Auth0 管理 API クライアント ID |
| `AUTH0_CLIENT_SECRET` | Auth0 管理 API クライアントシークレット |
| `AUTH0_API_IDENTIFIER` | Auth0 API 識別子 (audience) |

#### Neon

| Secret 名 | 説明 |
|---|---|
| `NEON_API_KEY` | Neon API キー |

### 運用上の注意

- `plan` で差分を確認してから `apply` を実行すること
- `prod` 環境への apply は必ずチームでレビューを行うこと
- GitHub Environments を使用し、`prod` には承認者 (required reviewers) を設定することを推奨する

---

## ローカルでの実行方法

### 前提条件

- Terraform >= 1.5.0
- 各サービスの認証情報

### 手順

```bash
# 1. 対象環境のディレクトリに移動
cd infra/environments/dev

# 2. tfvars ファイルを作成
cp terraform.tfvars.example terraform.tfvars
# terraform.tfvars に認証情報を記入

# 3. R2 バックエンドへの接続に必要な環境変数を設定
export AWS_ACCESS_KEY_ID="<R2 Access Key ID>"
export AWS_SECRET_ACCESS_KEY="<R2 Secret Access Key>"
export AWS_ENDPOINT_URL_S3="https://<Cloudflare Account ID>.r2.cloudflarestorage.com"

# 4. 初期化
terraform init

# 5. 差分確認
terraform plan

# 6. 適用
terraform apply
```
