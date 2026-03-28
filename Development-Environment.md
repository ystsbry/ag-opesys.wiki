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

ローカル開発環境は Docker Compose で4つのサービスを起動する。Caddy をリバースプロキシとして配置し、カスタムドメインで HTTPS アクセスを提供する。

```
                    ┌─────────────────┐
                    │   ホストマシン    │
                    │                 │
                    │  /etc/hosts     │
                    │  127.0.0.1      │
                    │    local.ag-opesys.dev
                    │    api.local.ag-opesys.dev
                    └────────┬────────┘
                             │ :443
┌────────────────────────────┼────────────────────────────┐
│  Docker Compose            │                            │
│                     ┌──────┴──────┐                     │
│                     │    caddy    │                     │
│                     │  (Caddy 2)  │                     │
│                     │  :80 / :443 │                     │
│                     └──┬──────┬───┘                     │
│          ┌─────────────┘      └─────────────┐           │
│          ▼                                  ▼           │
│  ┌──────────────┐                  ┌──────────────┐     │
│  │   frontend   │                  │    worker    │     │
│  │   (Vite)     │                  │  (Wrangler)  │     │
│  │    :3000     │                  │    :8787     │     │
│  └──────────────┘                  └──────┬───────┘     │
│                                           │             │
│                                    ┌──────┴───────┐     │
│                                    │   postgres   │     │
│                                    │ (PostgreSQL) │     │
│                                    │    :5432     │     │
│                                    └──────────────┘     │
└─────────────────────────────────────────────────────────┘
         │
    Auth0 (dev テナント)  ← 外部サービス
```

| サービス | 技術スタック | ポート | 説明 |
|---|---|---|---|
| caddy | Caddy 2 | 80, 443 | リバースプロキシ (HTTPS 終端) |
| frontend | SolidJS + Vite | 3000 (内部) | フロントエンド SPA |
| worker | Hono + GraphQL Yoga + Wrangler | 8787 (内部) | バックエンド API (Cloudflare Workers ローカルモード) |
| postgres | PostgreSQL 17 | 5432 | データベース |

### ドメインとルーティング

| ドメイン | 転送先 |
|---|---|
| `https://local.ag-opesys.dev` | frontend (Vite :3000) |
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
127.0.0.1 local.ag-opesys.dev api.local.ag-opesys.dev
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
docker compose logs -f frontend     # フロントエンドのみ
docker compose logs -f postgres     # PostgreSQL のみ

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
| Allowed Callback URLs | `https://local.ag-opesys.dev/callback` |
| Allowed Logout URLs | `https://local.ag-opesys.dev` |
| Allowed Web Origins | `https://local.ag-opesys.dev` |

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

## データベース (PostgreSQL)

### 接続情報

| 項目 | デフォルト値 |
|---|---|
| Host | `localhost` |
| Port | `5432` |
| User | `postgres` |
| Password | `postgres` |
| Database | `ag_opesys` |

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

### データのリセット

```bash
# PostgreSQL のボリュームのみ削除して再作成
docker compose down
docker volume rm ag-opesys_postgres_data
docker compose up -d
```

---

## 各サービスへのアクセス

| サービス | URL | 説明 |
|---|---|---|
| フロントエンド | https://local.ag-opesys.dev | SolidJS SPA |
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
| frontend | Vite HMR | `frontend/` |
| worker | Wrangler dev | `backend/` |

ホストの `frontend/` および `backend/` ディレクトリがコンテナ内にマウントされているため、ローカルでファイルを編集するだけで変更が反映される。

> **注意:** `package.json` の依存関係を変更した場合は、コンテナ内で `npm install` を実行する。
>
> ```bash
> cd backend && npm run install:in-docker   # バックエンド
> cd frontend && npm run install:in-docker  # フロントエンド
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
ping local.ag-opesys.dev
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
docker volume rm ag-opesys_backend_node_modules ag-opesys_frontend_node_modules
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
