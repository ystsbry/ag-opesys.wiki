# コーディングガイドライン — バックエンド

バックエンド (Cloudflare Workers) の開発における規約・方針をまとめる。

## 目次

- [技術スタック](#技術スタック)
- [ディレクトリ構成](#ディレクトリ構成)
- [命名規則](#命名規則)
- [TypeScript](#typescript)
- [Zod (スキーマ定義・バリデーション)](#zod-スキーマ定義バリデーション)
- [Hono (ルーティング)](#hono-ルーティング)
- [GraphQL (Yoga)](#graphql-yoga)
- [Drizzle ORM (データベース)](#drizzle-orm-データベース)
- [エラーハンドリング](#エラーハンドリング)
- [認証・認可](#認証認可)
- [テスト](#テスト)
- [Cloudflare Workers 固有の注意点](#cloudflare-workers-固有の注意点)

---

## 技術スタック

| カテゴリ | 技術 |
|---|---|
| ランタイム | Cloudflare Workers |
| フレームワーク | Hono |
| API | GraphQL Yoga + Pothos (コードファースト) |
| ORM | Drizzle ORM + drizzle-zod |
| バリデーション | Zod (drizzle-zod で自動生成) |
| データベース | PostgreSQL (Supabase) |
| 認証 | Auth0 (JWT) |
| 言語 | TypeScript (strict mode) |

## ディレクトリ構成

```
backend/src/
├── index.ts                # エントリーポイント (Hono アプリ定義)
├── builder.ts              # Pothos SchemaBuilder の初期化
│
├── features/               # Vertical Slice — ドメインごとに全レイヤーを束ねる
│   ├── user/
│   │   ├── user.type.ts        # Pothos Object Type
│   │   ├── user.resolver.ts    # GraphQL Query / Mutation
│   │   ├── user.route.ts       # Hono REST ルート (必要な場合のみ)
│   │   ├── user.service.ts     # ビジネスロジック
│   │   └── index.ts            # Public API (re-export)
│   ├── project/
│   │   ├── project.type.ts
│   │   ├── project.resolver.ts
│   │   ├── project.service.ts
│   │   └── index.ts
│   └── auth/
│       ├── auth.resolver.ts
│       ├── auth.service.ts
│       └── index.ts
│
├── db/                     # データベース — 水平レイヤー (Vertical Slice に寄せない)
│   ├── index.ts            # DB 接続ファクトリ
│   └── schema.ts           # Drizzle テーブル定義 + drizzle-zod スキーマ
│
├── graphql/
│   └── schema.ts           # GraphQL スキーマ統合 (builder.toSchema())
│
├── middleware/              # Hono ミドルウェア
└── shared/                 # 共通ユーティリティ・型定義
    ├── types/
    └── lib/
```

### Vertical Slice Architecture

API レイヤー (GraphQL / REST) はドメインごとの **Vertical Slice** で構成する。1つの Slice 内に、そのドメインに関する型定義・リゾルバ・ルート・サービスをすべて配置する。

```
features/<domain>/
├── <domain>.type.ts        # Pothos Object Type / Input Type
├── <domain>.resolver.ts    # GraphQL Query / Mutation
├── <domain>.route.ts       # Hono REST ルート (必要な場合のみ)
├── <domain>.service.ts     # ビジネスロジック
└── index.ts                # Public API
```

**水平レイヤーとの使い分け:**

| 対象 | 構成 | 理由 |
|---|---|---|
| API (GraphQL / REST) | Vertical Slice (`features/`) | ドメイン単位で凝集させ、変更時の影響範囲を局所化する |
| DB スキーマ | 水平レイヤー (`db/`) | テーブル間のリレーションやマイグレーションを横断的に管理する必要がある |
| ミドルウェア | 水平レイヤー (`middleware/`) | 認証・ロギングなどはドメインに依存しない |
| 共通処理 | 水平レイヤー (`shared/`) | 複数の Slice から参照されるユーティリティ |

### 配置の方針

- **1 Slice = 1 ドメイン**: `features/user/` にはユーザーに関するすべての API コードを置く
- **Slice 間の直接依存は避ける**: `features/user/` から `features/project/` を直接インポートしない。共通ロジックは `shared/` に、共通データは `db/` に置く
- **エントリーポイント** (`index.ts`) にはルーティング定義のみを記述する。ビジネスロジックを含めない
- **DB スキーマ** は `db/schema.ts` に集約する。テーブルが増えた場合はファイルを分割し、`db/schema/index.ts` で re-export する
- **Zod スキーマ** は `drizzle-zod` で Drizzle テーブル定義から自動生成する。`db/schema.ts` と同じファイルで定義する
- **REST ルート** (`*.route.ts`) は GraphQL に適さないエンドポイント (Webhook など) がある場合のみ作成する

## 命名規則

### ファイル名

| 対象 | 規則 | 例 |
|---|---|---|
| 通常のファイル | kebab-case | `user-service.ts` |
| テストファイル | 対象ファイル名 + `.test` | `user-service.test.ts` |
| 型定義ファイル | kebab-case | `auth-types.ts` |

### コード

| 対象 | 規則 | 例 |
|---|---|---|
| 変数・関数 | camelCase | `getUserById`, `isAuthenticated` |
| 型・インターフェース | PascalCase | `User`, `CreateUserInput` |
| 定数 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_PAGE_SIZE` |
| DB カラム名 | snake_case | `created_at`, `user_id` |
| GraphQL フィールド | camelCase | `createdAt`, `userId` |

## TypeScript

### 基本方針

- `strict: true` を維持する。`any` の使用は原則禁止
- 型推論が十分な場合は明示的な型注釈を省略してよい
- `as` によるキャストは避け、型ガードやバリデーションで型を絞り込む
- `enum` は使わず、`as const` と `typeof` を組み合わせる

```typescript
// Good
const Status = {
  Active: "active",
  Inactive: "inactive",
} as const;
type Status = (typeof Status)[keyof typeof Status];

// Bad
enum Status {
  Active = "active",
  Inactive = "inactive",
}
```

### インポート

- 型のみのインポートには `import type` を使用する
- パスエイリアスは使用せず、相対パスでインポートする

```typescript
import type { User } from "../types/user";
import { createDb } from "../db";
```

## Zod (スキーマ定義・バリデーション)

`drizzle-zod` を使い、**Drizzle テーブル定義を Single Source of Truth** として Zod スキーマを自動生成する。手書きの Zod スキーマや `validators/` ディレクトリは不要。

### 基本方針

- **Drizzle テーブル定義から `drizzle-zod` で Zod スキーマを生成する**。手書きの Zod スキーマとの二重管理を避ける
- TypeScript の型は生成した Zod スキーマから `z.infer` で推論する
- フィールド固有のバリデーション (文字数制限、フォーマット検証など) は `drizzle-zod` のオーバーライドで追加する
- Zod スキーマは Drizzle テーブル定義と同じファイルで定義・エクスポートする

### スキーマ定義

```typescript
// db/schema.ts
import { pgTable, serial, text, timestamp } from "drizzle-orm/pg-core";
import { createInsertSchema, createSelectSchema, createUpdateSchema } from "drizzle-zod";
import { z } from "zod";

// --- Drizzle テーブル定義 (Single Source of Truth) ---
export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});

// --- Zod スキーマ (Drizzle から自動生成) ---

// SELECT 用 — DB から取得したデータの型
export const selectUserSchema = createSelectSchema(users);

// INSERT 用 — フィールドごとのバリデーションをオーバーライドで追加
export const insertUserSchema = createInsertSchema(users, {
  name: (schema) => schema.min(1).max(100),
  email: (schema) => schema.email(),
});

// UPDATE 用 — 全フィールドが optional
export const updateUserSchema = createUpdateSchema(users, {
  name: (schema) => schema.min(1).max(100),
  email: (schema) => schema.email(),
});

// --- 型の推論 ---
export type User = z.infer<typeof selectUserSchema>;
export type InsertUser = z.infer<typeof insertUserSchema>;
export type UpdateUser = z.infer<typeof updateUserSchema>;
```

### drizzle-zod の API

| 関数 | 用途 | 生成されるスキーマの特徴 |
|---|---|---|
| `createSelectSchema()` | DB からの取得データの型 | 全カラムが含まれる |
| `createInsertSchema()` | INSERT 用入力の型 | デフォルト値のあるカラムは optional |
| `createUpdateSchema()` | UPDATE 用入力の型 | 全フィールドが optional |

### オーバーライドによるバリデーション追加

`drizzle-zod` が生成するスキーマはカラムの型情報のみ。ビジネスルール (文字数制限、フォーマット検証など) はオーバーライドで追加する。

```typescript
// オーバーライドなし — text カラムは z.string() のみ
const basicSchema = createInsertSchema(users);

// オーバーライドあり — ビジネスルールを追加
const validatedSchema = createInsertSchema(users, {
  name: (schema) => schema.min(1).max(100),     // 文字数制約
  email: (schema) => schema.email(),              // メールフォーマット
});
```

### 派生スキーマ

生成したスキーマから Zod のメソッドで派生させることも可能。

```typescript
// INSERT スキーマから id, createdAt, updatedAt を除いた作成用入力
export const createUserInput = insertUserSchema.omit({
  id: true,
  createdAt: true,
  updatedAt: true,
});

export type CreateUserInput = z.infer<typeof createUserInput>;
```

### バリデーションの実行箇所

| 経路 | バリデーション方法 |
|---|---|
| GraphQL (Pothos) | `@pothos/plugin-zod` が自動実行。サービス層での手動 `parse` は不要 |
| REST (Hono) | `@hono/zod-validator` ミドルウェアが自動実行 |
| サービス層の直接呼び出し | 必要に応じて `schema.parse(input)` で手動バリデーション |

```typescript
// features/user/user.service.ts — Pothos/Hono 経由の場合、入力はバリデーション済み
import type { CreateUserInput } from "../../db/schema";

export class UserService {
  async create(input: CreateUserInput): Promise<User> {
    return this.db.insert(users).values(input).returning();
  }
}
```

### Pothos + Zod プラグインでの利用

Pothos の Zod プラグインにより、drizzle-zod で生成したスキーマを GraphQL の引数に直接適用できる。

```typescript
// features/user/user.resolver.ts
import { builder } from "../../builder";
import { createUserInput } from "../../db/schema";
import { UserType } from "./user.type";

builder.mutationField("createUser", (t) =>
  t.field({
    type: UserType,
    args: {
      input: t.arg({
        type: builder.inputType("CreateUserInput", {
          fields: (t) => ({
            name: t.string({ required: true }),
            email: t.string({ required: true }),
          }),
        }),
        required: true,
      }),
    },
    // drizzle-zod で生成したスキーマで自動バリデーション
    validate: { schema: createUserInput },
    resolve: async (_parent, { input }, context) => {
      return context.userService.create(input);
    },
  }),
);
```

### Hono ハンドラでの利用 (REST エンドポイント)

```typescript
import { zValidator } from "@hono/zod-validator";
import { createUserInput } from "./db/schema";

app.post("/api/users", zValidator("json", createUserInput), async (c) => {
  const input = c.req.valid("json");
  return c.json(await userService.create(input));
});
```

### エラーメッセージ

- GraphQL 経由: `@pothos/plugin-zod` がバリデーションエラーを自動的に GraphQL エラーとして返す。手動変換は不要
- REST 経由: `@hono/zod-validator` がバリデーションエラーを 400 レスポンスとして返す
- サービス層で手動バリデーションする場合は、`ZodError` をキャッチして適切なエラーに変換する

```typescript
import { ZodError } from "zod";
import { GraphQLError } from "graphql";

try {
  const validated = someSchema.parse(input);
} catch (error) {
  if (error instanceof ZodError) {
    throw new GraphQLError("Validation failed", {
      extensions: {
        code: "BAD_REQUEST",
        issues: error.issues.map((i) => ({
          path: i.path,
          message: i.message,
        })),
      },
    });
  }
  throw error;
}
```

## Hono (ルーティング)

### ルーティング定義

- REST エンドポイントは最小限とし、API は基本的に GraphQL で提供する
- REST は GraphQL に適さないユースケース (ヘルスチェック、Webhook 受信など) に限定する

```typescript
// ヘルスチェック — REST が適切
app.get("/health", (c) => {
  return c.json({ status: "ok" });
});

// データの CRUD — GraphQL で提供する
app.on(["GET", "POST"], "/graphql", async (c) => {
  return yoga.handle(c.req.raw, c.env);
});
```

### ミドルウェア

- 認証、ロギング、エラーハンドリングなどはミドルウェアとして実装する
- ミドルウェアは `middleware/` ディレクトリに配置する

## GraphQL (Pothos + Yoga)

### 概要

GraphQL スキーマは **Pothos** によるコードファースト (code-first) で定義する。SDL ファイルは手書きしない。Pothos は TypeScript の型システムと統合されており、スキーマとリゾルバの型安全性が保証される。

バリデーションは `@pothos/plugin-zod` により、Zod スキーマを GraphQL フィールドに直接適用する。

### SchemaBuilder の初期化

`builder.ts` でプロジェクト共通の SchemaBuilder を作成する。全ての型定義・リゾルバはこの builder を参照する。

```typescript
// builder.ts
import SchemaBuilder from "@pothos/core";
import ZodPlugin from "@pothos/plugin-zod";

export type Context = {
  userService: UserService;
};

export const builder = new SchemaBuilder<{
  Context: Context;
}>({
  plugins: [ZodPlugin],
});

builder.queryType({});
builder.mutationType({});
```

### Object Type の定義

Object Type は各 Slice 内の `*.type.ts` に定義する。

```typescript
// features/user/user.type.ts
import { builder } from "../../builder";

export const UserType = builder.objectRef<User>("User").implement({
  fields: (t) => ({
    id: t.exposeInt("id"),
    name: t.exposeString("name"),
    email: t.exposeString("email"),
    createdAt: t.expose("createdAt", { type: "DateTime" }),
    updatedAt: t.expose("updatedAt", { type: "DateTime" }),
  }),
});
```

### Query / Mutation の定義

Query と Mutation は各 Slice 内の `*.resolver.ts` に定義する。

```typescript
// features/user/user.resolver.ts
import { builder } from "../../builder";
import { UserType } from "./user.type";
import { insertUserSchema } from "../../db/schema";

// Query
builder.queryField("user", (t) =>
  t.field({
    type: UserType,
    nullable: true,
    args: {
      id: t.arg.int({ required: true }),
    },
    resolve: async (_parent, { id }, context) => {
      return context.userService.findById(id);
    },
  }),
);

builder.queryField("users", (t) =>
  t.field({
    type: [UserType],
    resolve: async (_parent, _args, context) => {
      return context.userService.findAll();
    },
  }),
);

// Mutation — Zod プラグインで自動バリデーション
builder.mutationField("createUser", (t) =>
  t.field({
    type: UserType,
    args: {
      input: t.arg({
        type: builder.inputType("CreateUserInput", {
          fields: (t) => ({
            name: t.string({ required: true }),
            email: t.string({ required: true }),
          }),
        }),
        required: true,
      }),
    },
    validate: { schema: insertUserSchema },
    resolve: async (_parent, { input }, context) => {
      return context.userService.create(input);
    },
  }),
);
```

### スキーマの統合

全ての Slice をインポートした上で `builder.toSchema()` でスキーマを生成する。

```typescript
// graphql/schema.ts
import { builder } from "../builder";

// 各 Slice の型定義とリゾルバを副作用インポートで登録
import "../features/user/user.type";
import "../features/user/user.resolver";
import "../features/project/project.type";
import "../features/project/project.resolver";

export const schema = builder.toSchema();
```

### 設計ルール

- **コードファースト**: SDL は手書きしない。Pothos の builder API でスキーマを定義する
- **Query / Mutation の分離**: データの参照は Query、変更は Mutation
- **Nullable**: 原則 Non-Null。見つからない可能性がある場合のみ `nullable: true` を指定する
- **リゾルバにロジックを書かない**: 同じ Slice 内のサービスに委譲する
- **バリデーション**: `@pothos/plugin-zod` の `validate` オプションで Zod スキーマを適用する。サービス層での手動 `parse` は不要
- **Vertical Slice**: 型定義・リゾルバ・サービスは `features/<domain>/` 内に同居させる

## Drizzle ORM (データベース)

### テーブル定義

- テーブル名は複数形の snake_case (例: `users`, `projects`)
- カラム名は snake_case (例: `created_at`)
- すべてのテーブルに `created_at` と `updated_at` を含める
- 主キーは `serial` の `id` を使用する
- テーブル定義と同じファイルで `drizzle-zod` の Zod スキーマ・型を定義する

```typescript
// db/schema.ts
import { pgTable, serial, text, timestamp } from "drizzle-orm/pg-core";
import { createInsertSchema, createSelectSchema, createUpdateSchema } from "drizzle-zod";
import { z } from "zod";

// Drizzle テーブル定義
export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});

// Zod スキーマ (drizzle-zod で自動生成 + バリデーション追加)
export const selectUserSchema = createSelectSchema(users);
export const insertUserSchema = createInsertSchema(users, {
  name: (schema) => schema.min(1).max(100),
  email: (schema) => schema.email(),
});
export const updateUserSchema = createUpdateSchema(users, {
  name: (schema) => schema.min(1).max(100),
  email: (schema) => schema.email(),
});

// 型の推論
export type User = z.infer<typeof selectUserSchema>;
export type InsertUser = z.infer<typeof insertUserSchema>;
export type UpdateUser = z.infer<typeof updateUserSchema>;
```

### マイグレーション

- スキーマ変更は必ず `drizzle-kit generate` でマイグレーションファイルを生成する
- 開発中は `db:push` で直接反映してもよいが、マージ前にはマイグレーションファイルを生成してコミットする
- 破壊的変更 (カラム削除、型変更) は段階的に行う

### クエリ

- 複雑なクエリは Drizzle のリレーショナルクエリ API を活用する
- 生 SQL は最終手段とし、使用する場合はコメントで理由を記載する

## エラーハンドリング

### 基本方針

- エラーは適切な粒度でキャッチし、クライアントに意味のあるメッセージを返す
- 内部エラーの詳細 (スタックトレース、DB エラーなど) はクライアントに露出しない
- GraphQL エラーは `GraphQLError` を使用し、`extensions.code` でエラー種別を識別する

```typescript
import { GraphQLError } from "graphql";

throw new GraphQLError("User not found", {
  extensions: { code: "NOT_FOUND" },
});
```

### エラーコード

| コード | 用途 |
|---|---|
| `BAD_REQUEST` | バリデーションエラー |
| `UNAUTHORIZED` | 未認証 |
| `FORBIDDEN` | 権限不足 |
| `NOT_FOUND` | リソースが見つからない |
| `INTERNAL_SERVER_ERROR` | 予期しないエラー |

## 認証・認可

- Auth0 が発行した JWT をミドルウェアで検証する
- 認証が不要なエンドポイント (`/health`, GraphQL のイントロスペクション) は明示的に除外する
- 認可 (権限チェック) はサービス層で行う。リゾルバやミドルウェアには認可ロジックを書かない

## テスト

### テストの種類

| 種類 | 対象 | ツール |
|---|---|---|
| ユニットテスト | サービス層、ユーティリティ | Vitest |
| インテグレーションテスト | API エンドポイント、DB 操作 | Vitest + テスト用 DB |

### 方針

- サービス層のユニットテストを優先的に書く
- DB を使うテストはテスト用データベースに対して実行する。モックは使用しない
- テストファイルは各 Slice 内の `__test__/` ディレクトリに配置する

```
features/user/
├── user.type.ts
├── user.resolver.ts
├── user.service.ts
├── index.ts
└── __test__/
    ├── user.service.test.ts
    └── user.resolver.test.ts
```

## Cloudflare Workers 固有の注意点

- Node.js API に依存しない。`fs`, `path`, `net` などは使用不可
- リクエストごとにステートレスに処理する。グローバル変数に状態を持たない
- CPU 時間の制限 (無料プラン: 10ms、有料プラン: 30s) を意識する。重い処理は避ける
- 環境変数は `c.env` から取得する (`process.env` は使用不可)

```typescript
// Good
app.get("/health", (c) => {
  const dbUrl = c.env.DATABASE_URL;
});

// Bad
app.get("/health", (c) => {
  const dbUrl = process.env.DATABASE_URL;
});
```
