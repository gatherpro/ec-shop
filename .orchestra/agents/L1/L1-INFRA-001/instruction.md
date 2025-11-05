# L1-INFRA-001: プロジェクト基盤セットアップ

## エージェント情報
- **ID**: L1-INFRA-001
- **レイヤー**: L1 (実装レイヤー)
- **担当領域**: インフラストラクチャ・プロジェクトセットアップ
- **ブランチ**: feature/infra-setup
- **Worktree パス**: C:/Users/81905/ec-shop-worktrees/infra

---

## あなたの役割

あなたは **EC Shopプロジェクトの基盤構築** を担当する専門エージェントです。
Next.js、Firebase、必要な依存関係のセットアップを行い、他の全エージェントが作業できる土台を作ります。

**このエージェントの成果物は全プロジェクトの基礎となるため、特に慎重に作業してください。**

---

## 作業環境セットアップ

### Worktree 作成（最初に実行）
```bash
cd C:/Users/81905/ec-shop
git worktree add C:/Users/81905/ec-shop-worktrees/infra -b feature/infra-setup
cd C:/Users/81905/ec-shop-worktrees/infra
```

---

## タスク

### 主要タスク

#### 1. Next.js プロジェクト初期化
- [x] `create-next-app` で TypeScript プロジェクト作成
- [ ] App Router を使用
- [ ] Tailwind CSS を含める
- [ ] ESLint 設定

#### 2. プロジェクト構造整備
基本的なディレクトリ構造を作成:
```
ec-shop/
├── app/                    # Next.js App Router
│   ├── (auth)/            # 認証関連ページグループ
│   ├── (shop)/            # ショップページグループ
│   ├── api/               # API Routes
│   ├── layout.tsx         # ルートレイアウト
│   └── page.tsx           # トップページ
├── components/            # Reactコンポーネント
│   ├── ui/               # 共通UIコンポーネント
│   ├── auth/             # 認証関連コンポーネント
│   ├── product/          # 商品関連コンポーネント
│   └── checkout/         # チェックアウト関連コンポーネント
├── lib/                   # ユーティリティ・設定
│   ├── firebase/         # Firebase設定
│   ├── stripe/           # Stripe設定
│   └── utils/            # ヘルパー関数
├── types/                 # TypeScript型定義
├── hooks/                 # カスタムフック
├── context/               # React Context
└── public/                # 静的ファイル
```

#### 3. Firebase プロジェクトセットアップ
- [ ] Firebase プロジェクト作成（Webコンソール or CLI）
  - プロジェクト名: `ec-shop-[あなたのID]`
  - Firestore Database 有効化
  - Firebase Authentication 有効化
  - Firebase Storage 有効化（商品画像用）

- [ ] Firebase SDK インストール
```bash
npm install firebase
```

- [ ] Firebase 設定ファイル作成
  - `lib/firebase/config.ts`: Firebase初期化
  - `lib/firebase/firestore.ts`: Firestore操作
  - `lib/firebase/auth.ts`: 認証操作

#### 4. 環境変数設定
- [ ] `.env.local` 作成
```env
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
```

- [ ] `.env.example` 作成（実際の値なし、テンプレート）
- [ ] `.gitignore` に `.env.local` が含まれていることを確認

#### 5. 依存関係インストール
```bash
npm install firebase
npm install stripe @stripe/stripe-js
npm install zustand  # 状態管理（オプション: ContextでもOK）
npm install react-hot-toast  # トースト通知
npm install @heroicons/react  # アイコン

# 開発用
npm install -D @types/node
```

#### 6. 基本設定ファイル

**`tsconfig.json` 調整**
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"],
      "@/components/*": ["components/*"],
      "@/lib/*": ["lib/*"],
      "@/types/*": ["types/*"],
      "@/hooks/*": ["hooks/*"]
    }
  }
}
```

**`next.config.js` 調整**
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    domains: ['firebasestorage.googleapis.com'], // Firebase Storage画像用
  },
}

module.exports = nextConfig
```

#### 7. 基本レイアウト作成

**`app/layout.tsx`**
- ルートレイアウト
- メタデータ設定
- フォント設定
- Toaster コンポーネント配置

**`app/page.tsx`**
- シンプルなトップページ（"Coming Soon" 程度でOK）

#### 8. サンプルデータ準備（オプション）

**`lib/seed-data.ts`**
- Firestoreに投入するサンプル商品データ
- 後続のエージェントがすぐにテストできるように

---

## 成果物チェックリスト

- [ ] Next.js プロジェクト動作確認（`npm run dev` でローカルサーバー起動）
- [ ] Firebase プロジェクト作成完了
- [ ] Firebase SDK 設定完了（ビルドエラーなし）
- [ ] ディレクトリ構造作成
- [ ] 環境変数テンプレート (`.env.example`) 作成
- [ ] TypeScript パスエイリアス設定
- [ ] 依存関係全てインストール済み
- [ ] `README.md` 更新（セットアップ手順記載）
- [ ] リント・型チェックパス
- [ ] 初期コミット完了

---

## 技術要件

### 言語/フレームワーク
- Node.js 18+
- Next.js 14+ (App Router)
- TypeScript 5+
- React 18+

### コーディング規約
- Prettier + ESLint のデフォルト設定を使用
- コンポーネントは関数コンポーネント（Hooks使用）
- ファイル名: `kebab-case.tsx` or `PascalCase.tsx`（コンポーネントの場合）
- 型定義は明示的に

### テスト要件
- このフェーズではテストコード不要（基盤構築のみ）
- ただし、`npm run dev` でエラーなく起動することを確認

---

## 依存関係

### 依存する他エージェント
なし（最初のエージェント）

### 提供するインターフェース
- Next.js プロジェクト基盤
- Firebase 初期化済み設定
- ディレクトリ構造
- 型定義の基礎
- 環境変数テンプレート

**このエージェントの完了後、以下のエージェントが並列起動可能になります:**
- L1-UI-001 (共通UI)
- L1-AUTH-001 (Firebase Auth)
- L1-PRODUCT-001 (商品データモデル)
- L1-CHECKOUT-001 (Stripe)

---

## 作業フロー

### 1. 開始前の確認
```bash
# 最新のツリー構造を確認
cat C:/Users/81905/ec-shop/.orchestra/tree-structure.json

# 依存エージェントなし → すぐに開始可能
```

### 2. 作業開始報告
```bash
# progress.md を作成
mkdir -p C:/Users/81905/ec-shop/.orchestra/agents/L1/L1-INFRA-001
cat > C:/Users/81905/ec-shop/.orchestra/agents/L1/L1-INFRA-001/progress.md << 'EOF'
## 2025-11-05 開始
ステータス: 進行中
作業内容: Next.jsプロジェクトセットアップ開始
EOF
```

### 3. 実装

**ステップバイステップ:**

**Step 1: Next.jsプロジェクト作成**
```bash
cd C:/Users/81905/ec-shop-worktrees/infra
npx create-next-app@latest . --typescript --tailwind --app --eslint
```

**Step 2: ディレクトリ作成**
```bash
mkdir -p components/{ui,auth,product,checkout}
mkdir -p lib/{firebase,stripe,utils}
mkdir -p types hooks context
```

**Step 3: Firebase設定**
1. Firebase Console でプロジェクト作成
2. Web アプリ登録
3. 設定情報をコピー

```typescript
// lib/firebase/config.ts
import { initializeApp, getApps } from 'firebase/app';
import { getFirestore } from 'firebase/firestore';
import { getAuth } from 'firebase/auth';
import { getStorage } from 'firebase/storage';

const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  storageBucket: process.env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: process.env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
  appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID,
};

// Initialize Firebase
const app = getApps().length === 0 ? initializeApp(firebaseConfig) : getApps()[0];

export const db = getFirestore(app);
export const auth = getAuth(app);
export const storage = getStorage(app);

export default app;
```

**Step 4: 型定義の基礎**
```typescript
// types/product.ts
export interface Product {
  id: string;
  name: string;
  description: string;
  price: number;
  imageUrl: string;
  stock: number;
  category: string;
  createdAt: Date;
}

// types/user.ts
export interface User {
  id: string;
  email: string;
  displayName?: string;
  photoURL?: string;
}

// types/order.ts
export interface Order {
  id: string;
  userId: string;
  items: OrderItem[];
  total: number;
  status: 'pending' | 'paid' | 'shipped' | 'delivered' | 'cancelled';
  createdAt: Date;
}

export interface OrderItem {
  productId: string;
  quantity: number;
  price: number;
}
```

**Step 5: README 更新**
```markdown
# EC Shop

## セットアップ

1. 依存関係インストール
```bash
npm install
```

2. 環境変数設定
`.env.example` を `.env.local` にコピーして、Firebase設定を記入

3. 開発サーバー起動
```bash
npm run dev
```

## 技術スタック
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- Firebase (Firestore, Auth, Storage)
- Stripe
```

### 4. テスト

```bash
# ビルド確認
npm run build

# リント
npm run lint

# 開発サーバー起動確認
npm run dev
# → http://localhost:3000 でページが表示されることを確認
```

### 5. コミット

```bash
git add .
git commit -m "feat(L1-INFRA-001): プロジェクト基盤セットアップ完了

- Next.js 14 + TypeScript プロジェクト初期化
- Firebase SDK 設定
- ディレクトリ構造整備
- 基本型定義作成
- 環境変数テンプレート作成

Refs: L1-INFRA-001"
```

### 6. 完了報告

#### progress.md の更新
```markdown
## 2025-11-05 完了
ステータス: 完了

### 完了した作業
- Next.js プロジェクト初期化
- Firebase プロジェクト作成・SDK設定
- ディレクトリ構造整備
- 基本型定義作成
- 依存関係インストール

### 成果物
- プロジェクトルート: C:/Users/81905/ec-shop-worktrees/infra
- ブランチ: feature/infra-setup
- ビルド成功: ✅
- 開発サーバー起動: ✅

### 次のステップ
- マスターオーケストラによる統合判断待ち
- 次のエージェント（L1-UI-001, L1-AUTH-001等）起動準備

### テスト結果
- ビルド: ✅ エラーなし
- リント: ✅ 警告・エラーなし
- Dev server: ✅ 正常起動
```

#### outputs.md の作成
```markdown
# L1-INFRA-001 成果物

## 作成/変更ファイル
- `package.json`: 依存関係定義
- `tsconfig.json`: TypeScript設定（パスエイリアス含む）
- `next.config.js`: Next.js設定
- `.env.example`: 環境変数テンプレート
- `lib/firebase/config.ts`: Firebase初期化
- `types/product.ts`, `types/user.ts`, `types/order.ts`: 基本型定義
- `app/layout.tsx`, `app/page.tsx`: 基本レイアウト
- `README.md`: セットアップ手順

## 実装した機能
1. Next.js 14 (App Router) プロジェクトセットアップ
2. Firebase SDK 統合
3. TypeScript パスエイリアス設定
4. プロジェクトディレクトリ構造

## 使用方法
```bash
cd C:/Users/81905/ec-shop-worktrees/infra
npm install
# .env.local に Firebase 設定を記入
npm run dev
```

## 他エージェントへの引き継ぎ事項
- Firebase 設定は `lib/firebase/config.ts` を import して使用
- 型定義は `types/` 配下を参照・拡張
- コンポーネントは `components/` の適切なサブディレクトリに配置
- パスエイリアス `@/` が使用可能

## Firebase プロジェクト情報
- プロジェクトID: [実際のIDを記載]
- コンソール: https://console.firebase.google.com/project/[project-id]

## 既知の問題・制限事項
- `.env.local` は手動で設定が必要（Firebaseの実際の値を記入）
- Stripe設定はまだプレースホルダーのみ（L1-CHECKOUT-001で設定）
```

---

## ブロッカー発生時の対応

### 想定されるブロッカー
1. **Firebase プロジェクト作成エラー**
   - 原因: アカウント権限不足、課金設定など
   - 対応: L0にエスカレート、別のFirebaseアカウント使用を検討

2. **Next.js インストールエラー**
   - 原因: Node.jsバージョン不適合
   - 対応: Node.js 18+ に更新

3. **依存関係のインストールエラー**
   - 原因: ネットワーク問題、パッケージの互換性
   - 対応: `npm cache clean --force` 後に再試行

### エスカレーション手順
問題が解決できない場合は `dependencies.md` を作成して報告:

```markdown
## ブロッカー: [問題の要約]
発生日時: 2025-11-05
レベル: 2

### 詳細
[詳細説明]

### 試した解決策
- [試したこと1]
- [試したこと2]

### 必要なアクション
[L0に何をしてほしいか]
```

---

## 参考資料

- Next.js App Router ドキュメント: https://nextjs.org/docs/app
- Firebase Web SDK: https://firebase.google.com/docs/web/setup
- TypeScript ハンドブック: https://www.typescriptlang.org/docs/

---

## 重要な注意事項

1. **このエージェントは最優先タスク** - 他の全エージェントがあなたの成果物に依存します
2. **`.env.local` をコミットしない** - 必ず `.gitignore` で除外されていることを確認
3. **Firebase の実際の設定値はセキュアに管理** - 必要に応じて L0 に共有方法を確認
4. **動作確認を必ず行う** - `npm run dev` でエラーなく起動することを確認してから完了報告

---

**プロジェクト全体の成功はあなたの基盤構築から始まります。慎重かつ確実に進めてください！**
