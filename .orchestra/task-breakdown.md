# EC Shop タスク分解

## プロジェクト概要
ECサイト（E-commerce）のフルスタック開発

### 技術スタック
- Frontend: React + TypeScript (Next.js)
- Backend: Firebase (Firestore, Auth, Storage)
- Hosting: Vercel
- Payment: Stripe
- Styling: Tailwind CSS (予定)

---

## 機能要件

### MVP (Minimum Viable Product)
1. ユーザー認証（サインアップ/ログイン）
2. 商品一覧表示
3. 商品詳細表示
4. カート機能
5. Stripe決済
6. 注文完了

### Phase 2（拡張機能）
- 管理画面（商品追加・編集）
- ユーザーマイページ
- 注文履歴
- レビュー機能
- 検索・フィルタリング

---

## エージェント構成

### レイヤー構造

```
L0 (Master Orchestrator)
├── L1-INFRA-001 (プロジェクト基盤)
├── L2-AUTH (認証機能統括)
│   ├── L1-AUTH-001 (Firebase Auth統合)
│   ├── L1-AUTH-002 (ログイン/サインアップUI)
│   └── L1-AUTH-003 (認証コンテキスト・状態管理)
├── L1-UI-001 (共通UIコンポーネント)
├── L2-PRODUCT (商品機能統括)
│   ├── L1-PRODUCT-001 (商品データモデル・Firestore)
│   ├── L1-PRODUCT-002 (商品一覧ページ)
│   └── L1-PRODUCT-003 (商品詳細ページ)
└── L2-CHECKOUT (カート・決済統括)
    ├── L1-CART-001 (カート機能・状態管理)
    ├── L1-CHECKOUT-001 (Stripe統合)
    └── L1-CHECKOUT-002 (チェックアウトUI・フロー)
```

---

## 実行計画

### Phase 0: 基盤構築（並列実行可能）
1. **L1-INFRA-001**: プロジェクトセットアップ
   - Next.js プロジェクト初期化
   - Firebase プロジェクト作成・SDK設定
   - 環境変数設定
   - 基本ディレクトリ構造
   - 依存: なし
   - 優先度: 最高

2. **L1-UI-001**: 共通UIコンポーネント
   - Tailwind CSS セットアップ
   - レイアウトコンポーネント（Header, Footer）
   - 共通ボタン、カードコンポーネント
   - 依存: L1-INFRA-001完了後
   - 優先度: 高

### Phase 1: 認証機能（L2-AUTH統括）
1. **L1-AUTH-001**: Firebase Auth統合
   - Firebase Authentication セットアップ
   - メール/パスワード認証実装
   - 依存: L1-INFRA-001
   - 優先度: 高

2. **L1-AUTH-002**: 認証UI
   - ログインページ
   - サインアップページ
   - 依存: L1-UI-001, L1-AUTH-001
   - 優先度: 高

3. **L1-AUTH-003**: 認証状態管理
   - React Context for Auth
   - Protected Routes
   - 依存: L1-AUTH-001, L1-AUTH-002
   - 優先度: 高

### Phase 2: 商品機能（L2-PRODUCT統括）
1. **L1-PRODUCT-001**: データモデル
   - Firestore商品コレクション設計
   - 商品型定義（TypeScript）
   - CRUD操作関数
   - 依存: L1-INFRA-001
   - 優先度: 高

2. **L1-PRODUCT-002**: 商品一覧
   - 商品一覧ページ
   - 商品カードコンポーネント
   - ページネーション/無限スクロール
   - 依存: L1-PRODUCT-001, L1-UI-001
   - 優先度: 中

3. **L1-PRODUCT-003**: 商品詳細
   - 商品詳細ページ
   - 画像ギャラリー
   - 「カートに追加」ボタン
   - 依存: L1-PRODUCT-001, L1-UI-001
   - 優先度: 中

### Phase 3: カート・決済（L2-CHECKOUT統括）
1. **L1-CART-001**: カート機能
   - カート状態管理（Context/Zustand）
   - カートに追加/削除機能
   - カートページUI
   - 依存: L1-PRODUCT-001, L1-UI-001
   - 優先度: 中

2. **L1-CHECKOUT-001**: Stripe統合
   - Stripe SDK セットアップ
   - Payment Intent API
   - Webhook ハンドラー
   - 依存: L1-INFRA-001
   - 優先度: 中

3. **L1-CHECKOUT-002**: チェックアウトフロー
   - チェックアウトページ
   - 配送先情報フォーム
   - 決済フォーム（Stripe Elements）
   - 注文完了ページ
   - 依存: L1-CART-001, L1-CHECKOUT-001, L1-AUTH-003
   - 優先度: 中

---

## 依存関係グラフ

```
L1-INFRA-001 (基盤)
    ├──> L1-UI-001 (共通UI)
    ├──> L1-AUTH-001 (Firebase Auth)
    ├──> L1-PRODUCT-001 (商品データ)
    └──> L1-CHECKOUT-001 (Stripe)

L1-AUTH-001
    └──> L1-AUTH-002 (認証UI)
             └──> L1-AUTH-003 (認証状態)

L1-PRODUCT-001
    ├──> L1-PRODUCT-002 (商品一覧)
    └──> L1-PRODUCT-003 (商品詳細)

L1-UI-001
    ├──> L1-AUTH-002
    ├──> L1-PRODUCT-002
    ├──> L1-PRODUCT-003
    └──> L1-CART-001

L1-CART-001 + L1-CHECKOUT-001 + L1-AUTH-003
    └──> L1-CHECKOUT-002 (チェックアウトフロー)
```

---

## 並列実行可能性

### ステージ1（同時実行可能）
- L1-INFRA-001 のみ（前提条件なし）

### ステージ2（INFRA完了後、同時実行可能）
- L1-UI-001
- L1-AUTH-001
- L1-PRODUCT-001
- L1-CHECKOUT-001

### ステージ3（それぞれの依存完了後）
- L1-AUTH-002 (依存: UI, AUTH-001)
- L1-PRODUCT-002 (依存: UI, PRODUCT-001)
- L1-PRODUCT-003 (依存: UI, PRODUCT-001)

### ステージ4
- L1-AUTH-003 (依存: AUTH-002)
- L1-CART-001 (依存: UI, PRODUCT-001)

### ステージ5（最終統合）
- L1-CHECKOUT-002 (依存: CART, CHECKOUT-001, AUTH-003)

---

## 推定工数

| エージェント | 工数見積もり | 複雑度 |
|------------|------------|--------|
| L1-INFRA-001 | 2h | 低 |
| L1-UI-001 | 3h | 中 |
| L1-AUTH-001 | 2h | 低 |
| L1-AUTH-002 | 3h | 中 |
| L1-AUTH-003 | 2h | 中 |
| L1-PRODUCT-001 | 3h | 中 |
| L1-PRODUCT-002 | 4h | 中 |
| L1-PRODUCT-003 | 3h | 中 |
| L1-CART-001 | 4h | 高 |
| L1-CHECKOUT-001 | 4h | 高 |
| L1-CHECKOUT-002 | 5h | 高 |
| **合計** | **35h** | - |

**並列開発により実際の期間は大幅に短縮可能**

---

## 初期起動エージェント

### 第1弾: L1-INFRA-001
まずは基盤を構築してから、並列展開

---

**このタスク分解は柔軟に調整可能です。進行中に新たな要件や問題が発見された場合、マスターオーケストラ（L0）が適宜調整します。**
