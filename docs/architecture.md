# 技術設計書

## 1. ディレクトリ構成

```
study_english/
├── docs/                          # ドキュメント
│   ├── requirements.md            # 要件定義書
│   ├── architecture.md            # 技術設計書（本ファイル）
│   ├── database.md                # DB設計書
│   ├── components.md              # コンポーネント設計書
│   ├── master-data.md             # マスターデータ定義書
│   └── screens.md                 # 画面設計書
│
├── public/
│   ├── manifest.json              # PWAマニフェスト
│   ├── icons/                     # PWAアイコン
│   └── images/
│       └── monsters/              # モンスター画像（SVG）
│
├── src/
│   ├── main.tsx                   # エントリーポイント
│   ├── App.tsx                    # ルートコンポーネント + ルーティング
│   ├── vite-env.d.ts
│   │
│   ├── components/                # 共通UIコンポーネント
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Header.tsx
│   │   ├── StarRating.tsx
│   │   ├── Timer.tsx
│   │   ├── ProgressBar.tsx
│   │   └── MonsterCard.tsx
│   │
│   ├── features/                  # 機能別モジュール
│   │   ├── auth/                  # 認証
│   │   │   ├── components/
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   ├── RegisterForm.tsx
│   │   │   │   └── AvatarPicker.tsx
│   │   │   ├── hooks/
│   │   │   │   └── useAuth.ts
│   │   │   └── authStore.ts
│   │   │
│   │   ├── quiz/                  # クイズエンジン
│   │   │   ├── components/
│   │   │   │   ├── ConversationDemo.tsx  # 会話デモ（文法導入）
│   │   │   │   ├── QuizScreen.tsx
│   │   │   │   ├── SelectQuiz.tsx        # えらんでポン！
│   │   │   │   ├── SortQuiz.tsx          # ならべてつくろう！
│   │   │   │   ├── FillBlankQuiz.tsx     # あなうめチャレンジ！（将来）
│   │   │   │   ├── MatchQuiz.tsx         # ペアをさがせ！（将来）
│   │   │   │   ├── QuizResult.tsx
│   │   │   │   └── HintButton.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useQuiz.ts
│   │   │   │   └── useTimer.ts
│   │   │   ├── quizEngine.ts             # 出題・判定ロジック
│   │   │   └── quizStore.ts
│   │   │
│   │   ├── world/                 # ワールド・ステージ
│   │   │   ├── components/
│   │   │   │   ├── WorldMap.tsx
│   │   │   │   ├── WorldCard.tsx
│   │   │   │   ├── StageSelect.tsx
│   │   │   │   ├── StageCard.tsx
│   │   │   │   └── RankBadge.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useWorldProgress.ts
│   │   │   │   └── useRankSystem.ts
│   │   │   └── worldStore.ts
│   │   │
│   │   └── monster/               # モンスターコレクション
│   │       ├── components/
│   │       │   ├── MonsterBook.tsx
│   │       │   ├── MonsterDetail.tsx
│   │       │   ├── MonsterObtainAnimation.tsx
│   │       │   └── RankUpAnimation.tsx
│   │       ├── hooks/
│   │       │   └── useMonsterCollection.ts
│   │       └── monsterStore.ts
│   │
│   ├── data/                      # マスターデータ（JSON）
│   │   ├── worlds.ts
│   │   ├── stages.ts
│   │   ├── monsters.ts
│   │   └── questions/
│   │       ├── world1/
│   │       │   ├── stage1-rank1.ts
│   │       │   ├── stage1-rank2.ts
│   │       │   ├── stage1-rank3.ts
│   │       │   └── ...
│   │       └── ...
│   │
│   ├── lib/                       # ユーティリティ・外部接続
│   │   ├── supabase.ts            # Supabaseクライアント初期化
│   │   └── score.ts               # スコア・星計算ロジック
│   │
│   ├── styles/                    # グローバルスタイル
│   │   ├── global.css
│   │   ├── variables.css          # CSS変数（カラー・フォント）
│   │   └── animations.css
│   │
│   └── types/                     # 型定義
│       ├── quiz.ts
│       ├── world.ts
│       ├── monster.ts
│       └── user.ts
│
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.ts
└── .env.local                     # Supabase接続情報（gitignore対象）
```

---

## 2. 技術スタック詳細

### コア

| パッケージ | バージョン | 用途 |
|-----------|-----------|------|
| react | ^19 | UIライブラリ |
| react-dom | ^19 | DOM レンダリング |
| react-router-dom | ^7 | ルーティング |
| typescript | ^5.7 | 型安全 |
| vite | ^6 | ビルドツール |

### スタイリング

| パッケージ | 用途 |
|-----------|------|
| tailwindcss | ユーティリティファーストCSS |
| @tailwindcss/vite | Vite統合 |

### 状態管理・データ

| パッケージ | 用途 |
|-----------|------|
| zustand | 軽量な状態管理 |
| @supabase/supabase-js | Supabase クライアント |

### アニメーション・インタラクション

| パッケージ | 用途 |
|-----------|------|
| framer-motion | アニメーション |
| @dnd-kit/core | ドラッグ&ドロップ（並び替えクイズ用） |
| @dnd-kit/sortable | ソート可能リスト |
| @dnd-kit/utilities | DnDユーティリティ |

---

## 3. ルーティング設計

```
/                       → タイトル画面
/register               → ユーザー登録画面
/login                  → ログイン画面
/worlds                 → ワールドマップ画面
/worlds/:worldId        → ステージ選択画面
/worlds/:worldId/:stageId/demo  → 会話デモ画面（文法導入）
/worlds/:worldId/:stageId/quiz  → クイズ画面
/worlds/:worldId/:stageId/result → ステージリザルト画面
/monsters               → モンスター図鑑画面
/monsters/:monsterId    → モンスター詳細画面
```

### 認証ガード
- `/register`, `/login`, `/` 以外は認証必須
- 未ログイン状態でアクセスした場合は `/` にリダイレクト
- ログイン済みで `/` にアクセスした場合は `/worlds` にリダイレクト

---

## 4. 状態管理設計 (Zustand)

### authStore
```
state:
  user: User | null            # ログイン中のユーザー
  isLoading: boolean           # 認証状態チェック中
actions:
  login(nickname, password)    # ログイン
  register(nickname, password, avatarId)  # 新規登録
  logout()                     # ログアウト
  checkSession()               # セッション復元
```

### worldStore
```
state:
  worldRanks: WorldRank[]      # 各ワールドのランク状態
  stageProgress: StageProgress[] # ステージ進捗
actions:
  fetchProgress(userId)        # Supabaseから進捗読み込み
  updateStageProgress(...)     # ステージクリア時に更新
  checkRankUp(worldId)         # ランクアップ判定
  getRankForWorld(worldId)     # ワールドの現在ランク取得
```

### quizStore
```
state:
  currentQuestions: Question[]  # 今のステージの問題一覧
  currentIndex: number          # 何問目か
  answers: Answer[]             # 回答履歴
  isFinished: boolean           # 全問終了フラグ
actions:
  startQuiz(worldId, stageId, rank)  # クイズ開始
  submitAnswer(answer)               # 回答送信
  nextQuestion()                     # 次の問題へ
  calculateResult()                  # スコア・星計算
```

### monsterStore
```
state:
  collection: MonsterCollection[]  # 所持モンスター一覧
actions:
  fetchCollection(userId)          # Supabaseから読み込み
  addMonster(monsterId, rarity)    # モンスター獲得
  getMonstersByWorld(worldId)      # ワールド別モンスター取得
```

---

## 5. Supabase連携設計

### クライアント初期化 (lib/supabase.ts)
- `VITE_SUPABASE_URL` と `VITE_SUPABASE_ANON_KEY` を環境変数から読み込み
- `createClient()` でシングルトン生成

### 認証フロー
1. **新規登録**: `supabase.auth.signUp()` → メール不要の匿名認証は使わず、ニックネームをemailに変換（`{nickname}@english-monster.local`）して登録
2. **ログイン**: `supabase.auth.signInWithPassword()`
3. **セッション復元**: `supabase.auth.getSession()` → アプリ起動時に自動チェック
4. **ログアウト**: `supabase.auth.signOut()`

### データ操作パターン
```
【読み込み】
supabase.from('table').select('*').eq('user_id', userId)

【書き込み（UPSERT）】
supabase.from('table').upsert({ ... }, { onConflict: 'user_id,world_id,...' })

【ランクアップ判定】
1. stage_progress から該当ワールド・ランクの全ステージを取得
2. 全クリア確認 → world_rank を更新
```

---

## 6. クイズエンジン設計

### 出題フロー
```
showConversationDemo(worldId, stageId, rank)
  ├── ステージに対応する会話デモデータを data/ から取得
  ├── モンスター2体の会話を順番に表示
  ├── タップで次の吹き出しへ
  └── 「スキップ」or 会話終了 → startQuiz へ

startQuiz(worldId, stageId, rank)
  ├── ランクに応じた問題プールを data/ から取得
  ├── プールからランクの出題数分をランダム抽出（5/7/10問）
  ├── 抽出した問題の出題順をシャッフル
  ├── 「えらんでポン！」の選択肢の表示順もランダム化
  └── quizStore に問題セット

submitAnswer(answer)
  ├── 正誤判定
  ├── answers[] に記録
  ├── 正解: お祝いフィードバック
  └── 不正解: 正答表示フィードバック

calculateResult()
  ├── 正解率算出
  ├── 星評価（60%未満→星1, 60-89%→星2, 90%以上→星3）
  ├── Supabaseに stage_progress 保存（best_score はMAX更新）
  ├── 初回クリアならモンスター獲得判定
  └── ランクアップ判定
```

### 制限時間（ランク2以降）
- ランク2: 30秒/問、ランク3: 20秒/問
- タイムアウト → 不正解扱い + 「じかんぎれ！」表示
- タイマーは `useTimer` フックで管理

### ヒントシステム
- ランク1: 常に日本語訳を表示
- ランク2: ヒントボタンタップで日本語訳を表示（1問につき1回）
- ランク3: ヒントなし

---

## 7. 周回（ランク）システム実装

### ランクアップ判定ロジック
```typescript
function checkRankUp(worldId: number, currentRank: number): boolean {
  // ランク1→2: 現在ランクの全ステージが星3（満点）
  if (currentRank === 1) {
    return allStagesWithMaxStars(worldId, rank: 1)
  }
  // ランク2→3: 現在ランクの全ステージが星3（満点）
  if (currentRank === 2) {
    return allStagesWithMaxStars(worldId, rank: 2)
  }
  // ランク3は最大
  return false
}
```

### ランクによるUI差分
| 要素 | ランク1 | ランク2 | ランク3 |
|------|---------|---------|---------|
| ステージ選択の背景色 | ブロンズ系 | シルバー系 | ゴールド系 |
| 問題数表示 | 5もん | 7もん | 10もん |
| タイマー表示 | なし | あり（30s） | あり（20s） |
| ヒントボタン | なし（常時表示） | あり | なし |
| モンスターカード枠 | 茶枠 | 銀枠 | 金枠 |

---

## 8. PWA設定

### manifest.json
```json
{
  "name": "えいごモンスターコレクション",
  "short_name": "えいモン",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#FFF8E7",
  "theme_color": "#FF6B6B",
  "icons": [...]
}
```

### meta タグ（index.html）
```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
```

### Safe Area 対応
```css
:root {
  --sat: env(safe-area-inset-top);
  --sab: env(safe-area-inset-bottom);
  --sal: env(safe-area-inset-left);
  --sar: env(safe-area-inset-right);
}
```

---

## 9. デザイントークン

### カラーパレット
```css
:root {
  /* メイン */
  --color-primary: #FF6B6B;       /* メインピンク */
  --color-secondary: #4ECDC4;     /* アクセントミント */
  --color-accent: #FFE66D;        /* イエロー */

  /* ランクカラー */
  --color-rank-bronze: #CD7F32;
  --color-rank-silver: #C0C0C0;
  --color-rank-gold: #FFD700;

  /* レア度 */
  --color-rarity-normal: #8BC34A;
  --color-rarity-rare: #42A5F5;
  --color-rarity-super-rare: #AB47BC;

  /* 背景 */
  --color-bg: #FFF8E7;
  --color-bg-card: #FFFFFF;

  /* テキスト */
  --color-text: #333333;
  --color-text-light: #888888;

  /* フィードバック */
  --color-correct: #4CAF50;
  --color-incorrect: #F44336;
}
```

### フォント
```css
:root {
  --font-family: 'Rounded Mplus 1c', 'Hiragino Maru Gothic ProN', sans-serif;
  --font-size-xs: 12px;
  --font-size-sm: 14px;
  --font-size-md: 16px;
  --font-size-lg: 20px;
  --font-size-xl: 24px;
  --font-size-2xl: 32px;
}
```

### スペーシング・サイズ
```css
:root {
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;

  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  --button-min-height: 48px;
}
```
