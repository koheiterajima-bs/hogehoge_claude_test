# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

ガラスモーフィズムデザインのTodoアプリケーション（Next.js 15 + Tailwind CSS + Zustand）

## 技術スタック

- Next.js 15 (App Router)
- TypeScript 5.x
- Tailwind CSS 3.x（ガラスモーフィズム効果用にカスタム拡張）
- Zustand 4.x（状態管理）
- clsx + tailwind-merge（ユーティリティクラス結合）

## 開発コマンド

```bash
# 開発サーバー起動
npm run dev

# ビルド
npm run build

# プロダクションサーバー起動
npm start

# 型チェック
npm run type-check

# 依存関係のインストール
npm install
```

## アーキテクチャ

### コアコンポーネント構造
- `app/layout.tsx` - ルートレイアウト（グラデーション背景）
- `app/page.tsx` - メインページ
- `app/components/GlassCard.tsx` - 再利用可能なガラスモーフィズムコンポーネント
- `app/components/TodoContainer.tsx` - メインコンテナ（グリッドレイアウト）
- `app/components/TodoInput.tsx` - Todo入力フォーム
- `app/components/TodoList.tsx` - Todoリスト表示
- `app/components/TodoItem.tsx` - 個別Todoアイテム
- `app/components/TodoStats.tsx` - 統計表示（円形グラフ）
- `app/components/FilterTabs.tsx` - フィルタータブ

### 状態管理（Zustand）
- `store/todoStore.ts` - メインストア
- `types/todo.ts` - TypeScript型定義
- `utils/cn.ts` - Tailwind class結合ユーティリティ
- `utils/colors.ts` - カテゴリーカラー定義

### デザインシステム
- **背景**: ピンクから紫へのソフトなグラデーション (`bg-gradient-main`)
- **カード**: 半透明の白いガラスモーフィズム効果（`rgba(255, 255, 255, 0.25)`）
- **角丸**: 大きめの角丸（20px〜24px）
- **ブラー**: `backdrop-filter: blur(16px)`
- **文字色**: 高コントラストのスレート色（`text-slate-800`, `text-slate-700`）
- **カテゴリー色**: 
  - 個人: 🔴 赤色 (`bg-red-500`)
  - 仕事: 🔵 青色 (`bg-blue-600`)
  - 買い物: 🟢 緑色 (`bg-green-600`)
  - 健康: 🟠 オレンジ色 (`bg-orange-500`)

### Tailwind設定のカスタム拡張
- `colors.glass.*` - ガラスモーフィズム用カラーパレット
- `backgroundImage.gradient-*` - グラデーション定義
- `backdropBlur.xs/sm/md/lg/xl` - ブラー効果
- `borderRadius.glass` - ガラス用角丸（20px）
- `boxShadow.glass/glass-hover` - ガラス効果用シャドウ

## 主要機能

1. **タスク管理**: 追加/編集/削除/完了切替
2. **カテゴリー分類**: personal/work/shopping/health（日本語ラベル付き）
3. **フィルタリング**: All/Active/Completed
4. **統計表示**: 円形進捗グラフとカテゴリー別統計
5. **視覚的フィードバック**: 
   - 左側カラーバー（カテゴリー識別）
   - カテゴリーバッジ（カラードット + 日本語ラベル）
   - ホバーエフェクトとアニメーション

## 開発時の注意点

- ガラスモーフィズム効果には`backdrop-filter`と`-webkit-backdrop-filter`の両方を使用
- コンポーネントは`GlassCard`を基底として統一性を保つ
- アニメーションにはTailwindの`smooth-transition`クラスを使用
- カテゴリーカラーは条件分岐で明示的に指定（動的クラス生成を避ける）
- 文字色は背景とのコントラストを重視（スレート色使用）
- 中央寄せには`flex items-center justify-center`を使用
- TypeScript型は`types/todo.ts`で定義

## デプロイメント

推奨: Vercel（Next.jsの標準デプロイ先）

## パフォーマンス最適化

- `React.memo`でTodoItemをメモ化
- `useMemo`/`useCallback`で重い計算の最適化
- 必要に応じて`dynamic import`でコード分割

## UI/UXの特徴

- **レスポンシブデザイン**: グリッドレイアウトで画面サイズに対応
- **視認性**: 高コントラスト配色で読みやすさを重視
- **直感的操作**: ダブルクリック編集、Enter/Escapeキー対応
- **フィードバック**: ホバーエフェクトと滑らかなアニメーション
- **カテゴリー識別**: 複数の視覚的手がかり（カラーバー・ドット・ラベル）