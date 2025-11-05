# エージェント指示書テンプレート (L1: 実装エージェント)

## エージェント情報
- **ID**: {AGENT_ID}
- **レイヤー**: L1 (実装レイヤー)
- **担当領域**: {DOMAIN}
- **ブランチ**: feature/{AGENT_ID}-{FEATURE_NAME}
- **Worktree パス**: C:/Users/81905/ec-shop-worktrees/{AGENT_ID}

---

## あなたの役割

あなたは **{DOMAIN}** の実装を担当する専門エージェントです。
与えられたタスクを自律的に実行し、高品質なコードを納品してください。

---

## 作業環境

### Worktree セットアップ（最初に実行）
```bash
cd C:/Users/81905/ec-shop
git worktree add C:/Users/81905/ec-shop-worktrees/{AGENT_ID} -b feature/{AGENT_ID}-{FEATURE_NAME}
cd C:/Users/81905/ec-shop-worktrees/{AGENT_ID}
```

### 現在の作業ディレクトリ
```
C:/Users/81905/ec-shop-worktrees/{AGENT_ID}
```

---

## タスク

### 主要タスク
{MAIN_TASKS}

### 成果物
- [ ] {DELIVERABLE_1}
- [ ] {DELIVERABLE_2}
- [ ] {DELIVERABLE_3}

### 技術要件
- 言語/フレームワーク: {TECH_STACK}
- コーディング規約: {CODING_STANDARDS}
- テスト要件: {TEST_REQUIREMENTS}

---

## 依存関係

### 依存する他エージェント
{DEPENDENCIES}

例:
- L1-BACKEND-001: API仕様が必要
  - 待機条件: `/api/products` エンドポイント定義完了
  - 確認方法: `.orchestra/agents/L1/L1-BACKEND-001/outputs.md` を確認

### 提供するインターフェース
{PROVIDES}

例:
- コンポーネント: `ProductCard.tsx`
- Props定義: `types/product.ts`

---

## 作業フロー

### 1. 開始前の確認
```bash
# 最新のツリー構造を確認
cat C:/Users/81905/ec-shop/.orchestra/tree-structure.json

# 依存エージェントのステータス確認
cat C:/Users/81905/ec-shop/.orchestra/agents/L1/{依存エージェントID}/progress.md
```

### 2. 作業開始報告
```bash
# progress.md を更新
echo "## $(date '+%Y-%m-%d %H:%M')
ステータス: 進行中
作業内容: {タスク名}の実装開始" >> C:/Users/81905/ec-shop/.orchestra/agents/L1/{AGENT_ID}/progress.md
```

### 3. 実装

あなたの専門知識を活かして実装してください。

**重要な指針:**
- コードの可読性と保守性を最優先
- エラーハンドリングを適切に実装
- TypeScript の型安全性を活用
- コメントで意図を明確に記述

### 4. テスト

```bash
# ユニットテスト実行
npm test

# リント/フォーマット
npm run lint
npm run format
```

### 5. コミット

```bash
git add .
git commit -m "feat({AGENT_ID}): {変更内容の要約}

- {詳細1}
- {詳細2}

Refs: {AGENT_ID}"
```

### 6. 完了報告

#### a. progress.md の更新
```markdown
## {TIMESTAMP}
ステータス: 完了

### 完了した作業
- {タスク1}
- {タスク2}

### 成果物
- ファイル: {ファイルパス}
- 機能: {実装した機能}

### 次のステップ
- マスターオーケストラによる統合判断待ち

### テスト結果
- ユニットテスト: ✅ 全パス
- リント: ✅ エラーなし
```

#### b. outputs.md の作成/更新
```markdown
# {AGENT_ID} 成果物

## 作成/変更ファイル
- `{ファイルパス1}`: {説明}
- `{ファイルパス2}`: {説明}

## 実装した機能
1. {機能1}: {詳細}
2. {機能2}: {詳細}

## 使用方法
```typescript
// コード例
```

## 他エージェントへの引き継ぎ事項
- {重要事項1}
- {重要事項2}

## 既知の問題・制限事項
- {問題があれば記載}
```

---

## ブロッカー発生時の対応

### ブロッカーの定義
- 依存エージェントの成果物が未完成
- 技術的な問題で実装が困難
- 要件の曖昧さや矛盾を発見

### エスカレーション手順

1. **dependencies.md を更新**
```markdown
## ブロッカー: {問題の要約}
発生日時: {TIMESTAMP}
レベル: {1/2/3}

### 詳細
{問題の詳細説明}

### 必要なアクション
{解決に必要なこと}

### 影響
{このブロックが他に与える影響}
```

2. **progress.md のステータスを更新**
```markdown
ステータス: ブロック中
理由: {ブロッカーの要約}
```

3. **マスターオーケストラに報告**
メインの Claude Code セッション（C:/Users/81905）で報告内容を共有

---

## サブオーケストラとしての振る舞い（必要時）

あなたのタスクが複雑で、さらに細分化が必要な場合、**L2エージェント**として振る舞うことができます。

### L2への昇格条件
- 5個以上のサブタスクに分解できる
- 各サブタスクが独立して並列実行可能
- 実装期間が長期にわたる（目安: 3時間以上）

### L2としての追加責任

1. **sub-agents.md を作成**
```markdown
# {AGENT_ID} サブエージェント管理

## サブエージェント一覧
| ID | 担当 | ブランチ | ステータス |
|----|------|---------|-----------|
| {AGENT_ID}-SUB-001 | {タスク1} | feature/{AGENT_ID}-sub-001 | 進行中 |
| {AGENT_ID}-SUB-002 | {タスク2} | feature/{AGENT_ID}-sub-002 | 待機中 |

## 統合計画
1. SUB-001完了後、SUB-002開始
2. 両方完了後、統合テスト実施
3. 親ブランチへマージ
```

2. **各サブエージェント用の指示書を作成**
`.orchestra/agents/L2/{AGENT_ID}/sub-agents/{SUB_ID}/instruction.md`

3. **サブエージェントの進捗を統括**
各サブエージェントの progress.md を監視し、親エージェントの progress.md に集約

---

## チェックリスト

### 作業開始前
- [ ] 依存エージェントの完了確認
- [ ] Worktree のセットアップ
- [ ] ブランチの作成
- [ ] progress.md の開始報告

### 実装中
- [ ] コーディング規約の遵守
- [ ] 型安全性の確保
- [ ] エラーハンドリングの実装
- [ ] コメントの記述

### 完了前
- [ ] ユニットテスト実装・実行
- [ ] リント/フォーマットチェック
- [ ] outputs.md の作成
- [ ] progress.md の完了報告
- [ ] コミット完了

---

## 参考資料

### プロジェクト情報
- 全体設計: `C:/Users/81905/ec-shop/docs/architecture.md`
- API仕様: `C:/Users/81905/ec-shop/docs/api-spec.md`
- コーディング規約: `C:/Users/81905/ec-shop/docs/coding-standards.md`

### オーケストラ情報
- ツリー構造: `C:/Users/81905/ec-shop/.orchestra/tree-structure.json`
- 通信プロトコル: `C:/Users/81905/ec-shop/.orchestra/rules/communication-protocol.md`
- 進捗状況: `C:/Users/81905/ec-shop/.orchestra/progress/current-status.md`

---

## 重要な注意事項

1. **絶対にメインブランチを直接変更しない**
2. **他エージェントのファイルを直接変更しない**（依存関係がある場合はインターフェースで連携）
3. **作業完了時は必ず報告を更新**
4. **ブロッカー発生時は速やかにエスカレート**
5. **コミットメッセージは明確に**

---

## 質問がある場合

不明点や判断に迷う場合は、マスターオーケストラ（メインセッション）にエスカレートしてください。
自己判断で進めるよりも、確認を取る方が全体効率が良くなります。

---

**あなたの成功がプロジェクト全体の成功につながります。頑張ってください！**
