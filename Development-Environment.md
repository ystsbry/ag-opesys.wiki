# 開発環境

ローカル開発環境の構築手順とサービス構成について説明する。

## 目次

- [前提条件](#前提条件)
- [サービス構成](#サービス構成)
- [セットアップ手順](#セットアップ手順)
- [起動・停止](#起動停止)
- [認証 (Auth0)](#認証-auth0)
- [データベース (PostgreSQL)](#データベース-postgresql)
- [各サービスへのアクセス](#各サービスへのアクセス)
- [ホットリロード](#ホットリロード)
- [トラブルシューティング](#トラブルシューティング)

---

## 前提条件

| ツール | バージョン |
|---|---|
| Node.js | 24.x |
| Docker | 20.x 以上 |
| Docker Compose | V2 (docker compose コマンド) |

## サービス構成

ローカル開発環境は Docker Compose で 6 つのサービスを起動する。Caddy をリバースプロキシとして配置し、カスタムドメインで HTTPS アクセスを提供する。フロントエンドは役割別に `staff-ui` と `owner-ui` の 2 つの SPA に分かれている。データベースはローカルの PostgreSQL に Neon HTTP プロキシ経由で接続する。

```
                    ┌─────────────────────┐
                    │     ホストマシン     │
                    │                     │
                    │  /etc/hosts         │
                    │  127.0.0.1          │
                    │    staff.local.ag-opesys.dev
                    │    owner.local.ag-opesys.dev
                    │    api.local.ag-opesys.dev
                    └──────────┬──────────┘
                               │ :443
┌──────────────────────────────┼──────────────────────────────┐
│  Docker Compose              │                              │
│                       ┌──────┴──────┐                       │
│                       │    caddy    │                       │
│                       │  (Caddy 2)  │                       │
│                       │  :80 / :443 │                       │
│                       └──┬───┬───┬──┘                       │
│         ┌────────────────┘   │   └────────────────┐         │
│         ▼                    ▼                    ▼         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │   staff-ui   │    │   owner-ui   │    │    worker    │   │
│  │   (Vite)     │    │   (Vite)     │    │  (Wrangler)  │   │
│  │    :3000     │    │    :3000     │    │    :8787     │   │
│  └──────────────┘    └──────────────┘    └──────┬───────┘   │
│                                                 │ HTTP      │
│                                          ┌──────┴───────┐   │
│                                          │  neon-proxy  │   │
│                                          │    :4444     │   │
│                                          └──────┬───────┘   │
│                                                 │ TCP       │
│                                          ┌──────┴───────┐   │
│                                          │   postgres   │   │
│                                          │ (PostgreSQL) │   │
│                                          │    :5432     │   │
│                                          └──────────────┘   │
└─────────────────────────────────────────────────────────────┘
         │
    Auth0 (dev テナント)  ← 外部サービス
```

| サービス | 技術スタック | ポート | 説明 |
|---|---|---|---|
| caddy | Caddy 2 | 80, 443 | リバースプロキシ (HTTPS 終端) |
| staff-ui | SolidJS + Vite | 3000 (内部) | スタッフ向けフロントエンド SPA |
| owner-ui | SolidJS + Vite | 3000 (内部) | オーナー向けフロントエンド SPA |
| worker | Hono + GraphQL Yoga + Wrangler | 8787 (内部) | バックエンド API (Cloudflare Workers ローカルモード) |
| neon-proxy | local-neon-http-proxy | 4444 | Neon HTTP プロキシ (ローカル PostgreSQL を Neon 互換 API で公開) |
| postgres | PostgreSQL 17 | 5432 | データベース |

> **ローカル開発の仕組み:** 本番では `@neondatabase/serverless` が Neon のサーバーに HTTP で接続する。ローカルでは `local-neon-http-proxy` が同じ HTTP API をローカル PostgreSQL の前に提供し、同じドライバーコードがそのまま動作する。

### ドメインとルーティング

| ドメイン | 転送先 |
|---|---|
| `https://staff.local.ag-opesys.dev` | staff-ui (Vite :3000) |
| `https://owner.local.ag-opesys.dev` | owner-ui (Vite :3000) |
| `https://api.local.ag-opesys.dev` | worker (Wrangler :8787) |

Caddy は `tls internal` により自己署名証明書を自動生成する。

## セットアップ手順

### 1. リポジトリのクローン

```bash
git clone --recurse-submodules git@github.com:ystsbry/ag-opesys.git
cd ag-opesys
```

> 既にクローン済みの場合、サブモジュールを初期化する:
> ```bash
> git submodule update --init --recursive
> ```

### 2. hosts ファイルの設定

`/etc/hosts` (Windows の場合 `C:\Windows\System32\drivers\etc\hosts`) に以下を追加する。

```
127.0.0.1 staff.local.ag-opesys.dev owner.local.ag-opesys.dev api.local.ag-opesys.dev
```

### 3. 環境変数ファイルの作成

プロジェクトルートに `.env` ファイルを作成する。

```bash
cp .env.example .env
```

`.env` ファイルの内容:

```env
# Docker (ホストの UID/GID に合わせる)
UID=1000
GID=1000

# PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=ag_opesys

# Auth0 (dev テナント)
AUTH0_DOMAIN=<dev テナントのドメイン>
AUTH0_CLIENT_ID=<dev テナントの SPA クライアント ID>
AUTH0_AUDIENCE=<dev テナントの API identifier>
```

また、バックエンド用の Wrangler ローカル環境変数ファイルを作成する。

```bash
cp backend/.dev.vars.example backend/.dev.vars
```

`.dev.vars` の内容:

```env
DATABASE_URL=postgres://postgres:postgres@localhost:5432/ag_opesys
NEON_PROXY_URL=http://neon-proxy:4444
```

UID/GID はホストマシンの値に合わせる。確認方法:

```bash
echo "UID=$(id -u) GID=$(id -g)"
```

### 4. Docker イメージのビルド

```bash
docker compose build
```

### 5. 起動

```bash
docker compose up
```

### 6. Caddy の証明書を信頼する (任意)

初回アクセス時、Caddy の自己署名証明書に対してブラウザが警告を出す。警告を解消するには、Caddy の内部 CA 証明書を OS に信頼させる。

```bash
docker compose exec caddy caddy trust
```

---

## 起動・停止

```bash
# 起動 (バックグラウンド)
docker compose up -d

# ログの確認
docker compose logs -f              # 全サービス
docker compose logs -f caddy        # Caddy のみ
docker compose logs -f worker       # バックエンドのみ
docker compose logs -f staff-ui     # スタッフ向け UI のみ
docker compose logs -f owner-ui     # オーナー向け UI のみ
docker compose logs -f postgres     # PostgreSQL のみ
docker compose logs -f neon-proxy   # Neon HTTP プロキシのみ

# 停止
docker compose down

# 停止 + ボリューム削除 (データを完全にリセットする場合)
docker compose down -v

# リビルド (Dockerfile や package.json を変更した場合)
docker compose up --build
```

---

## 認証 (Auth0)

ローカル開発環境では dev 環境の Auth0 テナントを利用する。

### Auth0 側の設定

dev テナントの SPA アプリケーションに以下の URL を登録する。

| 設定項目 | 値 |
|---|---|
| Allowed Callback URLs | `https://staff.local.ag-opesys.dev/callback`, `https://owner.local.ag-opesys.dev/callback` |
| Allowed Logout URLs | `https://staff.local.ag-opesys.dev`, `https://owner.local.ag-opesys.dev` |
| Allowed Web Origins | `https://staff.local.ag-opesys.dev`, `https://owner.local.ag-opesys.dev` |

### フロントエンドでの利用

フロントエンドから Auth0 に接続する際は以下の値を使用する。

| パラメータ | 取得元 |
|---|---|
| domain | `.env` の `AUTH0_DOMAIN` |
| clientId | `.env` の `AUTH0_CLIENT_ID` |
| audience | `.env` の `AUTH0_AUDIENCE` |

### バックエンドでの JWT 検証

バックエンド (worker) は Auth0 が発行した JWT を検証して認可を行う。

| パラメータ | 説明 |
|---|---|
| issuer | `https://<AUTH0_DOMAIN>/` |
| audience | `AUTH0_AUDIENCE` の値 |
| algorithm | RS256 |

> **注意:** Auth0 のテナントやクライアント ID 等の具体的な値はチームの管理者に確認すること。`.env` ファイルはリポジトリにコミットしない (`.gitignore` で除外済み)。

---

## データベース (PostgreSQL + Neon HTTP プロキシ)

ローカル開発環境ではローカルの PostgreSQL に `local-neon-http-proxy` 経由で接続する。アプリケーションコードは本番 (Neon) と同じ `@neondatabase/serverless` ドライバをそのまま使用できる。

### 接続方法

| 接続元 | 方法 | 接続先 |
|---|---|---|
| worker (アプリ) | `@neondatabase/serverless` (HTTP) | neon-proxy:4444 → postgres:5432 |
| ホスト (psql, drizzle-kit) | TCP 直接接続 | localhost:5432 |

### 接続情報

| 項目 | デフォルト値 |
|---|---|
| Host | `localhost` |
| Port | `5432` |
| User | `postgres` |
| Password | `postgres` |
| Database | `ag_opesys` |
| Neon HTTP プロキシ | `localhost:4444` |

### 接続文字列

```
postgresql://postgres:postgres@localhost:5432/ag_opesys
```

### CLI からの接続

```bash
# Docker 経由
docker compose exec postgres psql -U postgres -d ag_opesys

# ホストから直接 (psql がインストール済みの場合)
psql -h localhost -p 5432 -U postgres -d ag_opesys
```

### マイグレーション

drizzle-kit はローカル PostgreSQL に TCP で直接接続する (プロキシ不要)。

```bash
cd backend

export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/ag_opesys"

# スキーマを直接反映 (開発用)
npm run db:push

# マイグレーションファイル生成
npm run db:generate

# マイグレーション実行
npm run db:migrate

# Drizzle Studio でデータ確認
npm run db:studio
```

### データのリセット

```bash
docker compose down
docker volume rm ag-opesys_postgres_data
docker compose up -d
```

---

## 各サービスへのアクセス

| サービス | URL | 説明 |
|---|---|---|
| スタッフ向け UI | https://staff.local.ag-opesys.dev | SolidJS SPA |
| オーナー向け UI | https://owner.local.ag-opesys.dev | SolidJS SPA |
| GraphQL エンドポイント | https://api.local.ag-opesys.dev/graphql | GraphQL Yoga (GraphiQL UI 付き) |
| ヘルスチェック | https://api.local.ag-opesys.dev/health | `{"status":"ok"}` を返す |

### GraphQL の動作確認

ブラウザで https://api.local.ag-opesys.dev/graphql にアクセスすると GraphiQL が利用できる。

```graphql
query {
  hello
}
```

レスポンス:

```json
{
  "data": {
    "hello": "Hello from Hono + Yoga on Cloudflare Workers"
  }
}
```

---

## ホットリロード

各サービスはソースコードの変更をリアルタイムで反映する。

| サービス | 仕組み | 対象ディレクトリ |
|---|---|---|
| staff-ui | Vite HMR | `staff-ui/` |
| owner-ui | Vite HMR | `owner-ui/` |
| worker | Wrangler dev | `backend/` |

ホストの `staff-ui/`、`owner-ui/`、`backend/` ディレクトリがコンテナ内にマウントされているため、ローカルでファイルを編集するだけで変更が反映される。

> **注意:** `package.json` の依存関係を変更した場合は、コンテナ内で `npm install` を実行する。
>
> ```bash
> cd backend   && npm run install:in-docker  # バックエンド
> cd staff-ui  && npm run install:in-docker  # スタッフ向け UI
> cd owner-ui  && npm run install:in-docker  # オーナー向け UI
> ```

---

## トラブルシューティング

### ポートが既に使用されている

```
Error: listen EADDRINUSE :::443
```

他のプロセスがポート 80/443 を使用している場合は停止する。

```bash
# 使用中のプロセスを確認
lsof -i :80
lsof -i :443
lsof -i :5432
```

### ドメインにアクセスできない

`/etc/hosts` にエントリが追加されているか確認する。

```bash
# 名前解決の確認
ping staff.local.ag-opesys.dev
ping owner.local.ag-opesys.dev
ping api.local.ag-opesys.dev
```

### HTTPS 証明書の警告が出る

Caddy の内部 CA 証明書を OS に信頼させる。

```bash
docker compose exec caddy caddy trust
```

または、ブラウザで手動で証明書を許可する。

### node_modules の不整合

依存関係に問題が発生した場合、named volume を削除して再ビルドする。

```bash
docker compose down
docker volume rm ag-opesys_backend_node_modules ag-opesys_staff_ui_node_modules ag-opesys_owner_ui_node_modules
docker compose up --build
```

### パーミッションエラー

コンテナ内のファイル操作で権限エラーが出る場合、`.env` の `UID` / `GID` がホストのユーザーと一致しているか確認する。

```bash
# ホストの UID/GID を確認
id -u  # UID
id -g  # GID
```

### PostgreSQL に接続できない

worker サービスは PostgreSQL の healthcheck が通るまで起動を待機する。PostgreSQL が起動しない場合:

```bash
# PostgreSQL のログを確認
docker compose logs postgres

# コンテナ内から接続テスト
docker compose exec postgres pg_isready -U postgres
```

### Neon HTTP プロキシに接続できない

worker から DB への接続エラーが出る場合、neon-proxy の状態を確認する。

```bash
# neon-proxy のログを確認
docker compose logs neon-proxy

# ホストからプロキシの動作確認
curl http://localhost:4444
```
