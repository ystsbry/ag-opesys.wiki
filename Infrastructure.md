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
| Google Cloud Run | バックエンド API のホスティング |
| Google Artifact Registry | バックエンド Docker イメージの保管 |
| Workload Identity Federation (GCP) | GitHub Actions → GCP の鍵なし認証 |
| Cloudflare Pages | フロントエンド (staff-ui / owner-ui) のホスティング ※Wrangler で直接デプロイ |
| Auth0 | 認証・認可 |
| Neon | データベース (PostgreSQL) |
| Cloudflare R2 | Terraform state の保管 |

## ディレクトリ構成

```
infra/
├── .gitignore
├── modules/                        # 再利用可能なモジュール
│   ├── gcp/
│   │   ├── main.tf                 # Cloud Run / Artifact Registry / WIF / IAM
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

### gcp

Cloud Run サービス、Artifact Registry、デプロイ用サービスアカウント、および GitHub Actions 用 Workload Identity Federation を管理する。

| リソース | 説明 |
|---|---|
| `google_artifact_registry_repository.api` | バックエンド Docker イメージの保管先 (Docker format) |
| `google_cloud_run_v2_service.api` | バックエンド API を実行する Cloud Run サービス |
| `google_cloud_run_v2_service_iam_member.public` | `allUsers` に `roles/run.invoker` を付与（パブリック公開） |
| `google_service_account.deployer` | GitHub Actions が impersonate するデプロイ用 SA |
| `google_artifact_registry_repository_iam_member.deployer_writer` | デプロイ SA に Artifact Registry 書き込み権限 |
| `google_project_iam_member.deployer_run_admin` | デプロイ SA に Cloud Run 管理権限 |
| `google_project_iam_member.deployer_sa_user` | デプロイ SA に `roles/iam.serviceAccountUser` |
| `google_iam_workload_identity_pool.github` | GitHub Actions 用 WIF プール |
| `google_iam_workload_identity_pool_provider.github` | GitHub の OIDC プロバイダ (repository 条件付き) |
| `google_service_account_iam_member.github_wif` | 指定リポジトリに対して SA impersonation を許可 |

Cloud Run サービスのコンテナイメージは GitHub Actions の deploy ワークフローが更新する。Terraform 側は `lifecycle.ignore_changes` でイメージ差分を無視し、CI と競合しないようにしている。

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
| `neon_database.main` | データベース |
| `neon_role.app` | アプリケーション用ロール |

---

## 環境構成

| 環境 | 用途 | フロントエンド URL |
|---|---|---|
| dev | ローカル開発 | `http://localhost:3000` |
| stg | ステージング検証 | `https://stg.ag-opesys.example.com` |
| prod | 本番 | `https://ag-opesys.example.com` |

各環境は同一のモジュールを参照し、環境固有の値（URL、リソース名のサフィックス、GCP プロジェクト等）のみが異なる。

Cloud Run の URL は GCP が自動で発行する `*.run.app` を利用する（カスタムドメイン割当は必要に応じて後付けで設定する）。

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

### 必要な GitHub Secrets / Variables

リポジトリの Settings > Secrets and variables > Actions、または GitHub Environments (`dev`, `stg`, `prod`) に以下を登録する。

#### R2 バックエンド用 (Secrets)

| Secret 名 | 説明 |
|---|---|
| `R2_ACCESS_KEY_ID` | R2 API トークンの Access Key ID |
| `R2_SECRET_ACCESS_KEY` | R2 API トークンの Secret Access Key |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare アカウント ID (R2 エンドポイント URL 構築に使用) |

#### GCP Terraform 用 (Variables / Secrets)

Terraform ワークフローは GCP に対しても WIF で認証する。初回ブートストラップ時のみ、GCP 側で WIF プール・プロバイダ・デプロイ用 SA を手動作成する必要がある（chicken-and-egg 問題を避けるため。詳細は[ブートストラップ手順](#ブートストラップ初回のみ)参照）。

| 名前 | 種別 | 説明 |
|---|---|---|
| `GCP_PROJECT_ID` | Variable | GCP プロジェクト ID |
| `GCP_REGION` | Variable | GCP リージョン (例: `asia-northeast1`) |
| `GCP_TERRAFORM_WORKLOAD_IDENTITY_PROVIDER` | Variable | Terraform 用 WIF プロバイダのフルリソース名 |
| `GCP_TERRAFORM_SA_EMAIL` | Variable | Terraform 用デプロイ SA のメール |

#### Cloudflare Pages デプロイ用 (Secrets)

| Secret 名 | 説明 |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API トークン (Pages デプロイ用) |

#### Auth0 (Secrets)

| Secret 名 | 説明 |
|---|---|
| `AUTH0_DOMAIN` | Auth0 テナントドメイン (例: `example.us.auth0.com`) |
| `AUTH0_CLIENT_ID` | Auth0 管理 API クライアント ID |
| `AUTH0_CLIENT_SECRET` | Auth0 管理 API クライアントシークレット |
| `AUTH0_API_IDENTIFIER` | Auth0 API 識別子 (audience) |

#### Neon (Secrets)

| Secret 名 | 説明 |
|---|---|
| `NEON_API_KEY` | Neon API キー |

### ブートストラップ（初回のみ）

Terraform の `modules/gcp` は GitHub Actions 用の WIF プール・プロバイダ・デプロイ SA 自体を管理するため、初回だけは GCP 側で**同等の資材を手動で作成**し、それを使って Terraform を apply する必要がある。Terraform apply 後は、ワークフローから利用するリソースを Terraform 管理のものに差し替える。

推奨手順:

1. GCP プロジェクトを作成し、課金と Artifact Registry / Cloud Run / IAM API を有効化する
2. 手動で「Terraform 専用」の WIF プール・プロバイダ・SA を作成する（`roles/owner` 相当を付与）
3. その SA を使って `terraform apply` を実行する
4. 以降のアプリデプロイは `modules/gcp` が作成した SA を利用する

### 運用上の注意

- `plan` で差分を確認してから `apply` を実行すること
- `prod` 環境への apply は必ずチームでレビューを行うこと
- GitHub Environments を使用し、`prod` には承認者 (required reviewers) を設定することを推奨する

---

## ローカルでの実行方法

### 前提条件

- Terraform >= 1.5.0
- `gcloud` CLI にログイン済み（`gcloud auth application-default login`）
- 各サービスの認証情報

### 手順

```bash
# 1. 対象環境のディレクトリに移動
cd infra/environments/dev

# 2. tfvars ファイルを作成
cp terraform.tfvars.example terraform.tfvars
# terraform.tfvars に GCP プロジェクト ID、GitHub リポジトリ、各認証情報を記入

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
