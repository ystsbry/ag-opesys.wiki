# コーディングガイドライン — フロントエンド

フロントエンド (SolidJS) の開発における規約・方針をまとめる。本ガイドラインは `staff-ui` と `owner-ui` の両方に適用される。

## 目次

- [技術スタック](#技術スタック)
- [ディレクトリ構成](#ディレクトリ構成)
- [命名規則](#命名規則)
- [TypeScript](#typescript)
- [SolidJS コンポーネント](#solidjs-コンポーネント)
- [状態管理](#状態管理)
- [スタイリング](#スタイリング)
- [API 通信 (GraphQL)](#api-通信-graphql)
- [認証 (Auth0)](#認証-auth0)
- [ルーティング](#ルーティング)
- [エラーハンドリング](#エラーハンドリング)
- [テスト](#テスト)
- [パフォーマンス](#パフォーマンス)

---

## 技術スタック

| カテゴリ | 技術 |
|---|---|
| UI フレームワーク | SolidJS |
| ビルドツール | Vite |
| 言語 | TypeScript (strict mode) |
| API 通信 | GraphQL |
| 認証 | Auth0 |

## ディレクトリ構成

[Feature-Sliced Design (FSD)](https://feature-sliced.design/) に準拠した構成を採用する。`staff-ui` と `owner-ui` のいずれにも同じ構成を適用する (以下は `staff-ui/` を例に示すが、`owner-ui/` も同様)。

```
{staff-ui,owner-ui}/src/
├── index.tsx
│
├── app/                        # Layer: App — アプリケーション初期化
│   ├── App.tsx                 # ルートコンポーネント
│   ├── providers/              # Context プロバイダ (Auth, Theme など)
│   ├── router/                 # ルーティング定義
│   └── styles/                 # グローバルスタイル
│
├── pages/                      # Layer: Pages — ページ単位の構成
│   ├── home/
│   │   ├── ui/                 # ページコンポーネント
│   │   └── index.ts            # Public API
│   ├── login/
│   └── dashboard/
│
├── widgets/                    # Layer: Widgets — ページ内の大きなブロック
│   ├── header/
│   │   ├── ui/
│   │   └── index.ts
│   └── sidebar/
│
├── features/                   # Layer: Features — ユーザー操作・ビジネスアクション
│   ├── auth/
│   │   ├── model/              # ロジック、状態管理
│   │   ├── ui/                 # UI コンポーネント
│   │   ├── api/                # API 呼び出し
│   │   └── index.ts            # Public API
│   └── create-project/
│
├── entities/                   # Layer: Entities — ビジネスエンティティ
│   ├── user/
│   │   ├── model/              # 型定義、状態
│   │   ├── ui/                 # エンティティ表示用コンポーネント (UserCard など)
│   │   ├── api/                # エンティティの CRUD API
│   │   └── index.ts            # Public API
│   └── project/
│
└── shared/                     # Layer: Shared — 共通基盤
    ├── ui/                     # 汎用 UI コンポーネント (Button, Input, Modal)
    ├── api/                    # API クライアント設定、GraphQL ベース
    ├── lib/                    # ユーティリティ関数
    ├── config/                 # 定数、環境変数
    └── types/                  # 共有型定義
```

### FSD レイヤー構造

レイヤーは上位から下位への一方向の依存のみ許可する。

```
app → pages → widgets → features → entities → shared
```

| レイヤー | 責務 | 依存可能なレイヤー |
|---|---|---|
| `app` | アプリケーション初期化、プロバイダ、ルーティング | 全レイヤー |
| `pages` | ページの組み立て。widgets / features を配置する | widgets, features, entities, shared |
| `widgets` | ページ内の独立したブロック (ヘッダー、サイドバーなど) | features, entities, shared |
| `features` | ユーザー操作やビジネスアクション (ログイン、投稿作成など) | entities, shared |
| `entities` | ビジネスエンティティの表示・操作 (User, Project など) | shared |
| `shared` | 再利用可能な基盤 (UI 部品、ユーティリティ、API クライアント) | なし (外部ライブラリのみ) |

### Slice と Segment

各レイヤー (`shared` を除く) はドメインごとの **Slice** に分割し、Slice 内は役割ごとの **Segment** で構成する。

| Segment | 内容 |
|---|---|
| `ui/` | コンポーネント (`.tsx`) |
| `model/` | ロジック、状態管理、型定義 |
| `api/` | API 呼び出し |
| `lib/` | Slice 内のユーティリティ |
| `index.ts` | Public API (外部に公開するもののみ re-export) |

### 配置の方針

- **レイヤー間の依存は上から下への一方向のみ**。下位レイヤーから上位レイヤーをインポートしない
- **Slice の外部からは `index.ts` (Public API) 経由でのみアクセスする**。Slice 内部のファイルを直接インポートしない
- **同一レイヤー内の Slice 間の依存は禁止** (`features/auth` から `features/create-project` をインポートしない)。共通ロジックは下位レイヤーに移動する
- `shared` はドメインに依存しない汎用的なものだけを置く

## 命名規則

### ファイル名

| 対象 | 規則 | 例 |
|---|---|---|
| コンポーネント | PascalCase + `.tsx` | `UserProfile.tsx` |
| フック | camelCase + `.ts` | `useAuth.ts` |
| ユーティリティ | kebab-case + `.ts` | `date-format.ts` |
| 型定義 | kebab-case + `.ts` | `user-types.ts` |
| テスト | 対象ファイル名 + `.test` | `UserProfile.test.tsx` |

### コード

| 対象 | 規則 | 例 |
|---|---|---|
| コンポーネント | PascalCase | `UserProfile`, `LoginButton` |
| フック | `use` + PascalCase | `useAuth`, `useUserList` |
| 変数・関数 | camelCase | `handleClick`, `isLoading` |
| 型・インターフェース | PascalCase | `User`, `LoginFormProps` |
| 定数 | UPPER_SNAKE_CASE | `API_BASE_URL`, `MAX_FILE_SIZE` |
| Signal | camelCase (getter/setter ペア) | `const [count, setCount]` |

## TypeScript

### 基本方針

- `strict: true` を維持する。`any` の使用は原則禁止
- コンポーネントの Props は型を明示的に定義する
- イベントハンドラの型は SolidJS が提供するものを使用する

```typescript
// Props の型定義
type UserCardProps = {
  name: string;
  email: string;
  onSelect?: (id: string) => void;
};

export default function UserCard(props: UserCardProps) {
  return <div onClick={() => props.onSelect?.(props.email)}>{props.name}</div>;
}
```

### インポート

- 型のみのインポートには `import type` を使用する
- パスエイリアスは使用せず、相対パスでインポートする

## SolidJS コンポーネント

### 基本ルール

- 関数コンポーネントのみを使用する
- `export default function` で定義する
- Props の分割代入は行わない。SolidJS ではリアクティビティが失われるため `props.xxx` でアクセスする

```typescript
// Good — props を直接参照
export default function Greeting(props: { name: string }) {
  return <h1>Hello, {props.name}</h1>;
}

// Bad — 分割代入するとリアクティビティが失われる
export default function Greeting({ name }: { name: string }) {
  return <h1>Hello, {name}</h1>;
}
```

### コンポーネントの粒度

- 1ファイル1コンポーネントを原則とする
- コンポーネントが 200 行を超える場合は分割を検討する
- 表示ロジックとビジネスロジックを分離する。ビジネスロジックはカスタムフックに切り出す

### 条件分岐とリスト

SolidJS のコントロールフローコンポーネントを使用する。

```typescript
import { Show, For, Switch, Match } from "solid-js";

// 条件分岐
<Show when={props.isLoggedIn} fallback={<LoginForm />}>
  <Dashboard />
</Show>

// リスト描画
<For each={props.items}>
  {(item) => <li>{item.name}</li>}
</For>

// 複数条件
<Switch>
  <Match when={props.status === "loading"}>
    <Spinner />
  </Match>
  <Match when={props.status === "error"}>
    <ErrorMessage />
  </Match>
</Switch>
```

## 状態管理

### ローカル状態

- コンポーネント内の状態は `createSignal` を使用する
- オブジェクトの状態は `createStore` を使用する

```typescript
import { createSignal } from "solid-js";
import { createStore } from "solid-js/store";

// プリミティブ値
const [count, setCount] = createSignal(0);

// オブジェクト
const [form, setForm] = createStore({
  name: "",
  email: "",
});
```

### グローバル状態

- アプリケーション全体で共有する状態は `stores/` に配置する
- Context API を使用してコンポーネントツリーに状態を提供する
- グローバル状態は最小限に留める。サーバーの状態はキャッシュとして扱う

## スタイリング

### 方針

- CSS の手法はプロジェクトで統一する (CSS Modules、Tailwind CSS など)
- インラインスタイルは動的な値が必要な場合のみ使用する
- マジックナンバーを避け、デザイントークン (色、スペーシング、フォントサイズ) を変数として定義する

### クラス名

- BEM や Tailwind CSS など、採用した手法の命名規則に従う
- コンポーネント名をプレフィックスとしてスコープを明確にする

## API 通信 (GraphQL)

### 基本方針

- 共通の API クライアント設定は `shared/api/` に配置する
- エンティティごとの API 呼び出しは各 Slice の `api/` セグメントに配置する
- Feature の API は `features/<name>/api/` に配置する
- GraphQL クエリはドメイン (Slice) ごとにファイルをまとめる
- エラーレスポンスは呼び出し元で適切に処理する

```typescript
// shared/api/graphql-client.ts — 共通 API クライアント
const GRAPHQL_ENDPOINT = "https://api.local.ag-opesys.dev/graphql";

export async function graphqlRequest<T>(
  query: string,
  variables?: Record<string, unknown>,
): Promise<T> {
  const response = await fetch(GRAPHQL_ENDPOINT, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ query, variables }),
  });
  const { data, errors } = await response.json();
  if (errors) throw new Error(errors[0].message);
  return data;
}
```

```typescript
// entities/user/api/get-user.ts — エンティティの API
import { graphqlRequest } from "../../../shared/api/graphql-client";

const GET_USER = `
  query GetUser($id: ID!) {
    user(id: $id) { id name email }
  }
`;

export async function getUser(id: string) {
  const data = await graphqlRequest<{ user: User }>(GET_USER, { id });
  return data.user;
}
```

### model でのラップ

API 呼び出しは各 Slice の `model/` でラップし、ローディング状態やエラー状態を管理する。

```typescript
// entities/user/model/use-user.ts
import { createResource } from "solid-js";
import { getUser } from "../api/get-user";

export function useUser(id: () => string) {
  const [user] = createResource(id, getUser);
  return user;
}
```

## 認証 (Auth0)

### FSD 上の配置

- 認証ロジックは `features/auth/` に配置する
- Auth0 プロバイダは `app/providers/` で初期化する
- 認証ガードは `features/auth/` からエクスポートし、`app/router/` で使用する

```
features/auth/
├── model/              # 認証状態、トークン管理
├── ui/                 # LoginButton, LogoutButton など
├── api/                # Auth0 SDK ラッパー
└── index.ts            # Public API
```

### 基本方針

- 認証状態は `app/providers/` で Context API を使いアプリケーション全体に提供する
- 認証が必要なページはルーティングレベルでガードする
- アクセストークンは `shared/api/` の API クライアントで Authorization ヘッダーに付与する

```typescript
// shared/api/graphql-client.ts での認証ヘッダー付与
export async function authenticatedRequest<T>(
  query: string,
  accessToken: string,
  variables?: Record<string, unknown>,
): Promise<T> {
  const response = await fetch(GRAPHQL_ENDPOINT, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${accessToken}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ query, variables }),
  });
  const { data, errors } = await response.json();
  if (errors) throw new Error(errors[0].message);
  return data;
}
```

### セキュリティ

- トークンをローカルストレージに保存しない。Auth0 SDK のメモリ内キャッシュを使用する
- リフレッシュトークンの取り扱いは Auth0 SDK に委譲する

## ルーティング

### 基本方針

- `@solidjs/router` を使用する
- ルーティング定義は `app/router/` に配置する
- 各ルートは `pages/` の Slice を参照する
- URL 設計は RESTful な規約に従う

```typescript
// app/router/index.tsx
import { Router, Route } from "@solidjs/router";
import { HomePage } from "../../pages/home";
import { LoginPage } from "../../pages/login";
import { DashboardPage } from "../../pages/dashboard";
import { UserListPage } from "../../pages/user-list";
import { UserDetailPage } from "../../pages/user-detail";

export function AppRouter() {
  return (
    <Router>
      <Route path="/" component={HomePage} />
      <Route path="/login" component={LoginPage} />
      <Route path="/dashboard" component={DashboardPage} />
      <Route path="/users" component={UserListPage} />
      <Route path="/users/:id" component={UserDetailPage} />
    </Router>
  );
}
```

## エラーハンドリング

### 基本方針

- `ErrorBoundary` を使用してコンポーネントツリーのエラーをキャッチする
- API エラーはユーザーにわかりやすいメッセージで表示する。技術的な詳細は表示しない
- ネットワークエラーとアプリケーションエラーを区別して処理する

```typescript
import { ErrorBoundary } from "solid-js";

<ErrorBoundary fallback={(err) => <ErrorPage message={err.message} />}>
  <App />
</ErrorBoundary>
```

## テスト

### テストの種類

| 種類 | 対象 | ツール |
|---|---|---|
| ユニットテスト | ユーティリティ、フック | Vitest |
| コンポーネントテスト | UI コンポーネント | Vitest + solid-testing-library |

### 方針

- ユーティリティ関数とカスタムフックのテストを優先的に書く
- コンポーネントテストはユーザー操作 (クリック、入力) を中心にテストする。実装の詳細ではなく振る舞いをテストする
- テストファイルはテスト対象と同じ Segment 内の `__test__/` ディレクトリに配置する

```
shared/ui/
├── Button.tsx
└── __test__/
    └── Button.test.tsx

features/auth/model/
├── use-auth.ts
└── __test__/
    └── use-auth.test.ts
```

## パフォーマンス

### 基本方針

- SolidJS の細粒度リアクティビティを活かし、不要な再レンダリングを避ける
- 重い計算は `createMemo` でメモ化する
- 大量のリストは仮想スクロールの導入を検討する
- 画像は遅延読み込み (`loading="lazy"`) を使用する
- バンドルサイズを意識し、不要な依存関係を追加しない。`npm run build` 後のサイズを定期的に確認する
