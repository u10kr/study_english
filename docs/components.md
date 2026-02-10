# コンポーネント設計書

## 1. コンポーネントツリー（MVP）

```
App
├── AuthGuard                          # 認証ガード（未ログインならリダイレクト）
│
├── [/] TitleScreen
│   ├── Logo
│   ├── Button "はじめる"  → /register
│   └── Button "つづきから" → /login (または自動ログインで /worlds)
│
├── [/register] RegisterScreen
│   ├── Header "なまえを きめよう！"
│   ├── NicknameInput
│   ├── AvatarPicker
│   │   └── AvatarIcon × 6
│   ├── PasswordInput (4桁数字)
│   └── Button "ぼうけんに でかける！"
│
├── [/login] LoginScreen
│   ├── Header "おかえり！"
│   ├── NicknameInput
│   ├── PasswordInput
│   └── Button "ログイン"
│
├── [/worlds] WorldMapScreen
│   ├── Header（ニックネーム + アバター + モンスター数）
│   ├── WorldCard × 5
│   │   ├── WorldIcon（ワールドのイラスト）
│   │   ├── WorldName
│   │   ├── RankBadge（ブロンズ/シルバー/ゴールド）
│   │   ├── ProgressBar（クリア率）
│   │   └── LockOverlay（未開放時）
│   └── NavBar
│       ├── Button "ぼうけん" (active)
│       └── Button "ずかん" → /monsters
│
├── [/worlds/:worldId] StageSelectScreen
│   ├── Header（ワールド名 + RankBadge）
│   ├── RankTab（ランク1/2/3 切り替え、未解放はロック表示）
│   ├── StageCard × 5〜8
│   │   ├── StageNumber
│   │   ├── StageName
│   │   ├── StarRating（星1〜3 / 未クリアはグレー）
│   │   ├── MonsterPreview（報酬モンスターの小アイコン）
│   │   └── LockOverlay（前ステージ未クリア時）
│   └── Button "もどる" → /worlds
│
├── [/worlds/:worldId/:stageId/demo] ConversationDemoScreen
│   ├── Header（ステージ名）
│   ├── ConversationArea
│   │   ├── MonsterAvatar（左: 話者A）
│   │   ├── SpeechBubble（英語テキスト）
│   │   ├── TranslationText（日本語訳・小さめ表示）
│   │   ├── MonsterAvatar（右: 話者B）
│   │   └── SpeechBubble × 交互に2〜4往復
│   ├── TapIndicator（「タップして つぎへ」）
│   └── Button "スキップ" → /worlds/:worldId/:stageId/quiz
│
├── [/worlds/:worldId/:stageId/quiz] QuizScreen
│   ├── QuizHeader
│   │   ├── ProgressDots（何問目 / 全何問）
│   │   ├── Timer（ランク2以降）
│   │   └── HintButton（ランク1: 非表示、ランク2: 表示、ランク3: 非表示）
│   ├── QuizBody
│   │   ├── SelectQuiz                # えらんでポン！
│   │   │   ├── QuestionText
│   │   │   ├── HintText（日本語訳）
│   │   │   └── OptionButton × 4
│   │   └── SortQuiz                  # ならべてつくろう！
│   │       ├── QuestionText
│   │       ├── TargetSentence（目標の日本語文）
│   │       └── DraggableWordList
│   │           └── WordCard × N（ドラッグ可能）
│   ├── AnswerFeedback（正解/不正解のオーバーレイ）
│   │   ├── CorrectAnimation
│   │   └── IncorrectAnimation + 正答表示
│   └── Button "つぎへ"
│
├── [/worlds/:worldId/:stageId/result] ResultScreen
│   ├── ScoreDisplay（5もんちゅう 4もん せいかい！）
│   ├── StarRating（星アニメーション）
│   ├── MonsterObtainAnimation（初回クリア時）
│   │   ├── MonsterReveal（モンスター登場演出）
│   │   ├── MonsterName
│   │   └── MonsterPhrase（英語のひとこと）
│   ├── RankUpAnimation（ランクアップ条件達成時）
│   ├── Button "もういちど" → クイズ再プレイ
│   └── Button "ステージにもどる" → ステージ選択
│
├── [/monsters] MonsterBookScreen
│   ├── Header "モンスターずかん"
│   ├── CollectionCount（15たいちゅう 8たい ゲット！）
│   ├── RarityFilter（ぜんぶ / ノーマル / レア / スーパーレア）
│   ├── MonsterGrid
│   │   └── MonsterCard × N
│   │       ├── MonsterImage（取得済み）/ SilhouetteImage（未取得）
│   │       ├── MonsterName / "？？？"
│   │       ├── RarityBadge
│   │       └── UnlockHint（"ランク2で とうじょう！"）
│   └── NavBar
│
└── [/monsters/:monsterId] MonsterDetailScreen
    ├── MonsterImage（大きく表示）
    ├── MonsterName
    ├── RarityBadge
    ├── MonsterPhrase（英語フレーズ + 日本語訳）
    ├── ObtainInfo（どのワールド・ステージで入手したか）
    └── Button "もどる"
```

---

## 2. 共通コンポーネント仕様

### Button
```
Props:
  variant: 'primary' | 'secondary' | 'ghost'
  size: 'sm' | 'md' | 'lg'
  disabled: boolean
  onClick: () => void
  children: ReactNode

スタイル:
  - 最小高さ 48px（タッチターゲット）
  - 角丸 12px
  - タップ時に scale(0.95) アニメーション
  - primary: ピンク背景 + 白文字
  - secondary: ミント背景 + 白文字
  - ghost: 透明背景 + テキスト色
```

### Header
```
Props:
  title: string
  showBack: boolean
  onBack: () => void
  rightElement?: ReactNode

スタイル:
  - Safe Area上部に対応（padding-top: var(--sat)）
  - 高さ 56px（Safe Area除く）
  - 背景: 半透明白
```

### StarRating
```
Props:
  stars: 0 | 1 | 2 | 3
  size: 'sm' | 'md' | 'lg'
  animated: boolean     # true の場合、星が順番にポップインするアニメーション

スタイル:
  - 星3つ表示（取得分は黄色、未取得はグレー）
  - sm: 16px, md: 24px, lg: 40px
```

### Timer
```
Props:
  seconds: number       # 制限時間（秒）
  onTimeout: () => void
  isPaused: boolean

スタイル:
  - 円形プログレス表示
  - 残り10秒で赤色に変化 + パルスアニメーション
  - タイムアウト時に「じかんぎれ！」表示
```

### MonsterCard
```
Props:
  monster: Monster
  isObtained: boolean
  size: 'sm' | 'md' | 'lg'
  onClick?: () => void

スタイル:
  - 未取得: 影シルエット + "？？？"
  - 取得済み: カラー画像 + 名前
  - レア度で枠色が変化（ノーマル:緑, レア:青, Sレア:紫）
  - タップ時に軽くバウンス
```

### RankBadge
```
Props:
  rank: 1 | 2 | 3

スタイル:
  - ランク1: ブロンズ色の盾アイコン
  - ランク2: シルバー色の盾アイコン
  - ランク3: ゴールド色の盾アイコン + キラキラエフェクト
```

### ProgressBar
```
Props:
  current: number
  total: number
  color?: string

スタイル:
  - 角丸のバー
  - 背景: 薄グレー、進捗部分: 指定色（デフォルト: primary）
  - 数値ラベル表示（「3/5」形式）
```

### NavBar
```
Props:
  activeTab: 'adventure' | 'book'

スタイル:
  - 画面下部固定
  - Safe Area下部に対応（padding-bottom: var(--sab)）
  - 2タブ: ぼうけん / ずかん
  - アクティブタブはprimaryカラーで強調
```

---

## 3. アニメーション仕様

### 画面遷移
- 前方遷移（deeper）: 右からスライドイン + フェードイン (300ms)
- 後方遷移（back）: 左へスライドアウト + フェードアウト (250ms)
- Framer Motion の `AnimatePresence` を使用

### 正解フィードバック (CorrectAnimation)
1. 選択した回答が緑色にフラッシュ (200ms)
2. 画面中央に「まる！」テキストがポップイン (300ms)
3. 紙吹雪パーティクル (500ms)
4. 自動で次の問題へ (1000ms後)

### 不正解フィードバック (IncorrectAnimation)
1. 選択した回答が赤色にシェイク (300ms)
2. 画面中央に「おしい！」テキストがフェードイン (300ms)
3. 正答をハイライト表示 (500ms)
4. タップで次の問題へ

### モンスター獲得 (MonsterObtainAnimation)
1. 画面が暗転 (300ms)
2. 光のパーティクルが中央に集まる (500ms)
3. モンスターが中央にポップイン + バウンス (400ms)
4. モンスター名がフェードイン (300ms)
5. 英語フレーズが吹き出しで表示 (300ms)
6. 「ゲット！」テキスト + キラキラ (400ms)

### ランクアップ (RankUpAnimation)
1. 現在のランクバッジが画面中央に移動 (300ms)
2. バッジが光って次のランクに変化 (500ms)
3. 「ランクアップ！」テキスト + 花火エフェクト (600ms)
4. 新しいモンスターのシルエットがチラ見せ (400ms)
5. 「あたらしい モンスターが まってるよ！」テキスト (300ms)

### 星獲得 (StarRating animated)
1. 星が左から順番にポップイン (各200ms、間隔100ms)
2. 獲得した星はキラッと光る
3. 未獲得の星はグレーでフェードイン

---

## 4. 型定義

### types/user.ts
```typescript
type User = {
  id: string
  nickname: string
  avatarId: number
}
```

### types/world.ts
```typescript
type World = {
  id: number
  name: string              // "あいさつのもり"
  nameEn: string            // "Greeting Forest"
  description: string       // ワールドの説明文
  stageCount: number
  requiredWorldId: number | null  // 前提ワールド（nullなら最初から開放）
}

type WorldRank = {
  worldId: number
  currentRank: Rank
  isMaster: boolean
}

type Rank = 1 | 2 | 3

type Stage = {
  id: number
  worldId: number
  name: string              // "Hello!"
  description: string       // ステージの説明
}

type StageProgress = {
  worldId: number
  stageId: number
  rank: Rank
  stars: 0 | 1 | 2 | 3
  isCleared: boolean
  bestScore: number
}
```

### types/quiz.ts
```typescript
type QuizType = 'select' | 'sort' | 'fill_blank' | 'match'

type Question = {
  id: string
  type: QuizType
  worldId: number
  stageId: number
  rank: Rank
  prompt: string             // 問題文（ひらがな）
  hint?: string              // 日本語ヒント
  data: SelectQuizData | SortQuizData
}

type SelectQuizData = {
  options: string[]          // 4つの選択肢（マスターデータ上の順序。実行時にシャッフルされる）
  correctIndex: number       // 正解のインデックス（マスターデータ上の基準。実行時にエンジンが追跡）
}

type SortQuizData = {
  words: string[]            // シャッフルされた単語リスト
  correctOrder: string[]     // 正しい語順
}

type Answer = {
  questionId: string
  isCorrect: boolean
  selectedAnswer: string | string[]
  timeSpent: number          // 回答にかかった秒数
}

type QuizResult = {
  totalQuestions: number
  correctCount: number
  stars: 1 | 2 | 3
  score: number              // 正解数
  isFirstClear: boolean
  earnedMonsterId: number | null
}
```

### types/monster.ts
```typescript
type Rarity = 'normal' | 'rare' | 'super_rare'

type Monster = {
  id: number
  name: string              // "グリーモ"
  nameEn: string            // "Greemo"
  rarity: Rarity
  worldId: number
  stageId: number
  rank: Rank                // どのランクで入手可能か
  phrase: string            // "Hello! Nice to meet you!"
  phraseJa: string          // "はじめまして！"
  imageUrl: string          // SVG画像パス
}

type MonsterCollection = {
  monsterId: number
  rarity: Rarity
  obtainedAt: string
}
```
