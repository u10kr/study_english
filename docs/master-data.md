# マスターデータ定義書

MVP対象: ワールド1「あいさつのもり」のみ。
全データはフロントエンドの TypeScript ファイルとして管理する。

---

## 1. ワールドマスター

```typescript
// src/data/worlds.ts
export const WORLDS: World[] = [
  {
    id: 1,
    name: 'あいさつのもり',
    nameEn: 'Greeting Forest',
    description: 'あいさつの えいごを おぼえよう！',
    stageCount: 5,
    requiredWorldId: null,  // 最初から開放
  },
  {
    id: 2,
    name: 'なまえのまち',
    nameEn: 'Name Town',
    description: 'ものの なまえを えいごで いえるかな？',
    stageCount: 5,
    requiredWorldId: 1,
  },
  {
    id: 3,
    name: 'すきなものランド',
    nameEn: 'Favorite Land',
    description: 'すきなものを えいごで つたえよう！',
    stageCount: 6,
    requiredWorldId: 2,
  },
  {
    id: 4,
    name: 'かぞえるやま',
    nameEn: 'Counting Mountain',
    description: 'すうじと かぞえかたを おぼえよう！',
    stageCount: 6,
    requiredWorldId: 3,
  },
  {
    id: 5,
    name: 'できるかな島',
    nameEn: 'Can-do Island',
    description: 'できることを えいごで いってみよう！',
    stageCount: 6,
    requiredWorldId: 4,
  },
]
```

---

## 2. ステージマスター（ワールド1）

```typescript
// src/data/stages.ts
export const STAGES_WORLD1: Stage[] = [
  {
    id: 1,
    worldId: 1,
    name: 'Hello!',
    description: 'あいさつの ことばを おぼえよう',
  },
  {
    id: 2,
    worldId: 1,
    name: 'I am ...',
    description: 'じぶんの なまえを いってみよう',
  },
  {
    id: 3,
    worldId: 1,
    name: 'How are you?',
    description: 'げんきですか？と きいてみよう',
  },
  {
    id: 4,
    worldId: 1,
    name: 'Goodbye!',
    description: 'さよならの いいかたを おぼえよう',
  },
  {
    id: 5,
    worldId: 1,
    name: 'Nice to meet you!',
    description: 'はじめましての あいさつを れんしゅう',
  },
]
```

---

## 2.5 会話デモマスター（ワールド1）

各ステージ × 各ランクに対応した会話デモデータ。
ランクが上がるにつれ会話が長く・複雑になる。

```typescript
// src/data/conversations.ts

export type ConversationLine = {
  speaker: 'left' | 'right'       // 左(モンスターA) or 右(モンスターB)
  speakerName: string
  speakerEmoji: string
  text: string                     // 英語テキスト
  translation: string              // 日本語訳
}

export type ConversationDemo = {
  worldId: number
  stageId: number
  rank: number
  lines: ConversationLine[]
}

export const CONVERSATIONS_WORLD1: ConversationDemo[] = [
  // ===== ステージ1「Hello!」=====
  {
    worldId: 1, stageId: 1, rank: 1,
    lines: [
      { speaker: 'left',  speakerName: 'グリーモ',  speakerEmoji: '🐸', text: 'Hello!', translation: 'こんにちは！' },
      { speaker: 'right', speakerName: 'ネーミィ',  speakerEmoji: '🐰', text: 'Hi!', translation: 'やあ！' },
      { speaker: 'left',  speakerName: 'グリーモ',  speakerEmoji: '🐸', text: 'Hello! は あいさつだよ', translation: '' },
      { speaker: 'right', speakerName: 'ネーミィ',  speakerEmoji: '🐰', text: 'Hi! も おなじ いみだね！', translation: '' },
    ],
  },
  {
    worldId: 1, stageId: 1, rank: 2,
    lines: [
      { speaker: 'left',  speakerName: 'ハローキング', speakerEmoji: '👑', text: 'Good morning!', translation: 'おはよう！' },
      { speaker: 'right', speakerName: 'グリーモ',    speakerEmoji: '🐸', text: 'Good morning! How are you?', translation: 'おはよう！ げんきですか？' },
      { speaker: 'left',  speakerName: 'ハローキング', speakerEmoji: '👑', text: "I'm fine, thank you!", translation: 'げんきだよ、ありがとう！' },
      { speaker: 'right', speakerName: 'グリーモ',    speakerEmoji: '🐸', text: 'あいさつは じかんで かわるんだね', translation: '' },
      { speaker: 'left',  speakerName: 'ハローキング', speakerEmoji: '👑', text: 'morning, afternoon, evening だよ！', translation: 'あさ、ひる、よる だよ！' },
    ],
  },
  {
    worldId: 1, stageId: 1, rank: 3,
    lines: [
      { speaker: 'left',  speakerName: 'レインボーグリーモ', speakerEmoji: '🌈', text: 'Good evening, everyone!', translation: 'みなさん、こんばんは！' },
      { speaker: 'right', speakerName: 'ハローキング',       speakerEmoji: '👑', text: 'Hello! My name is Hello King.', translation: 'こんにちは！ ぼくの なまえは ハローキング。' },
      { speaker: 'left',  speakerName: 'レインボーグリーモ', speakerEmoji: '🌈', text: 'Nice to meet you! How are you?', translation: 'はじめまして！ おげんきですか？' },
      { speaker: 'right', speakerName: 'ハローキング',       speakerEmoji: '👑', text: "I'm wonderful, thank you!", translation: 'さいこうに げんきだよ、ありがとう！' },
      { speaker: 'left',  speakerName: 'レインボーグリーモ', speakerEmoji: '🌈', text: 'あいさつを くみあわせて つかおう！', translation: '' },
    ],
  },

  // ===== ステージ2「I am ...」=====
  {
    worldId: 1, stageId: 2, rank: 1,
    lines: [
      { speaker: 'left',  speakerName: 'ネーミィ',  speakerEmoji: '🐰', text: 'Hello! I am Namey.', translation: 'こんにちは！ わたしは ネーミィ。' },
      { speaker: 'right', speakerName: 'グリーモ',  speakerEmoji: '🐸', text: 'Hi! I am Greemo.', translation: 'やあ！ ぼくは グリーモ。' },
      { speaker: 'left',  speakerName: 'ネーミィ',  speakerEmoji: '🐰', text: '"I am ○○" で なまえを いえるよ！', translation: '' },
    ],
  },

  // ===== ステージ3「How are you?」=====
  {
    worldId: 1, stageId: 3, rank: 1,
    lines: [
      { speaker: 'left',  speakerName: 'ゲンキー',  speakerEmoji: '🐥', text: 'How are you?', translation: 'げんきですか？' },
      { speaker: 'right', speakerName: 'グリーモ',  speakerEmoji: '🐸', text: "I'm fine, thank you!", translation: 'げんきだよ、ありがとう！' },
      { speaker: 'left',  speakerName: 'ゲンキー',  speakerEmoji: '🐥', text: '"How are you?" で きもちを きけるよ', translation: '' },
    ],
  },

  // ===== ステージ4「Goodbye!」=====
  {
    worldId: 1, stageId: 4, rank: 1,
    lines: [
      { speaker: 'left',  speakerName: 'バイバイン', speakerEmoji: '🐻', text: 'Goodbye!', translation: 'さようなら！' },
      { speaker: 'right', speakerName: 'グリーモ',  speakerEmoji: '🐸', text: 'See you!', translation: 'またね！' },
      { speaker: 'left',  speakerName: 'バイバイン', speakerEmoji: '🐻', text: 'わかれるときの あいさつだよ！', translation: '' },
    ],
  },

  // ===== ステージ5「Nice to meet you!」=====
  {
    worldId: 1, stageId: 5, rank: 1,
    lines: [
      { speaker: 'left',  speakerName: 'ミートン',  speakerEmoji: '🦁', text: 'Hello! Nice to meet you!', translation: 'こんにちは！ はじめまして！' },
      { speaker: 'right', speakerName: 'グリーモ',  speakerEmoji: '🐸', text: 'Nice to meet you, too!', translation: 'こちらこそ はじめまして！' },
      { speaker: 'left',  speakerName: 'ミートン',  speakerEmoji: '🦁', text: 'はじめて あったときの あいさつだよ', translation: '' },
    ],
  },

  // ステージ2〜5のランク2,3の会話デモは実装時に同構造で追加
]
```

---

## 3. モンスターマスター（ワールド1）

```typescript
// src/data/monsters.ts

// ===== ランク1: ノーマルモンスター =====
export const MONSTERS_WORLD1: Monster[] = [
  // --- ランク1 (ノーマル) ---
  {
    id: 101,
    name: 'グリーモ',
    nameEn: 'Greemo',
    rarity: 'normal',
    worldId: 1,
    stageId: 1,
    rank: 1,
    phrase: 'Hello!',
    phraseJa: 'こんにちは！',
    imageUrl: '/images/monsters/101.svg',
  },
  {
    id: 102,
    name: 'ネーミィ',
    nameEn: 'Namey',
    rarity: 'normal',
    worldId: 1,
    stageId: 2,
    rank: 1,
    phrase: 'I am Namey!',
    phraseJa: 'ぼくは ネーミィ！',
    imageUrl: '/images/monsters/102.svg',
  },
  {
    id: 103,
    name: 'ゲンキー',
    nameEn: 'Genkey',
    rarity: 'normal',
    worldId: 1,
    stageId: 3,
    rank: 1,
    phrase: "I'm fine, thank you!",
    phraseJa: 'げんきだよ、ありがとう！',
    imageUrl: '/images/monsters/103.svg',
  },
  {
    id: 104,
    name: 'バイバイン',
    nameEn: 'Byebye-n',
    rarity: 'normal',
    worldId: 1,
    stageId: 4,
    rank: 1,
    phrase: 'Goodbye! See you!',
    phraseJa: 'さようなら！またね！',
    imageUrl: '/images/monsters/104.svg',
  },
  {
    id: 105,
    name: 'ミートン',
    nameEn: 'Meeton',
    rarity: 'normal',
    worldId: 1,
    stageId: 5,
    rank: 1,
    phrase: 'Nice to meet you!',
    phraseJa: 'はじめまして！',
    imageUrl: '/images/monsters/105.svg',
  },

  // --- ランク2 (レア) ---
  {
    id: 111,
    name: 'ハローキング',
    nameEn: 'Hello King',
    rarity: 'rare',
    worldId: 1,
    stageId: 1,
    rank: 2,
    phrase: 'Hello! How are you?',
    phraseJa: 'こんにちは！ げんきですか？',
    imageUrl: '/images/monsters/111.svg',
  },
  {
    id: 112,
    name: 'マイネーム',
    nameEn: 'MyName',
    rarity: 'rare',
    worldId: 1,
    stageId: 2,
    rank: 2,
    phrase: 'My name is MyName!',
    phraseJa: 'わたしの なまえは マイネーム！',
    imageUrl: '/images/monsters/112.svg',
  },
  {
    id: 113,
    name: 'ファインドラゴン',
    nameEn: 'Fine Dragon',
    rarity: 'rare',
    worldId: 1,
    stageId: 3,
    rank: 2,
    phrase: "I'm great! And you?",
    phraseJa: 'とっても げんき！ きみは？',
    imageUrl: '/images/monsters/113.svg',
  },
  {
    id: 114,
    name: 'シーユーラビ',
    nameEn: 'See You Rabby',
    rarity: 'rare',
    worldId: 1,
    stageId: 4,
    rank: 2,
    phrase: 'See you tomorrow!',
    phraseJa: 'また あした！',
    imageUrl: '/images/monsters/114.svg',
  },
  {
    id: 115,
    name: 'ナイスフェニックス',
    nameEn: 'Nice Phoenix',
    rarity: 'rare',
    worldId: 1,
    stageId: 5,
    rank: 2,
    phrase: "Nice to meet you, too!",
    phraseJa: 'こちらこそ はじめまして！',
    imageUrl: '/images/monsters/115.svg',
  },

  // --- ランク3 (スーパーレア) ---
  {
    id: 121,
    name: 'レインボーグリーモ',
    nameEn: 'Rainbow Greemo',
    rarity: 'super_rare',
    worldId: 1,
    stageId: 1,
    rank: 3,
    phrase: 'Hi! Hello! Good morning!',
    phraseJa: 'やぁ！こんにちは！おはよう！',
    imageUrl: '/images/monsters/121.svg',
  },
  {
    id: 122,
    name: 'ゴールドネーミィ',
    nameEn: 'Gold Namey',
    rarity: 'super_rare',
    worldId: 1,
    stageId: 2,
    rank: 3,
    phrase: 'Hello, my name is Gold Namey. Nice to meet you!',
    phraseJa: 'こんにちは、ゴールドネーミィです。はじめまして！',
    imageUrl: '/images/monsters/122.svg',
  },
  {
    id: 123,
    name: 'スーパーゲンキー',
    nameEn: 'Super Genkey',
    rarity: 'super_rare',
    worldId: 1,
    stageId: 3,
    rank: 3,
    phrase: "I'm wonderful! How about you?",
    phraseJa: 'さいこうに げんき！ きみはどう？',
    imageUrl: '/images/monsters/123.svg',
  },
  {
    id: 124,
    name: 'エターナルバイバイン',
    nameEn: 'Eternal Byebye-n',
    rarity: 'super_rare',
    worldId: 1,
    stageId: 4,
    rank: 3,
    phrase: 'Goodbye! Have a nice day!',
    phraseJa: 'さようなら！よいいちにちを！',
    imageUrl: '/images/monsters/124.svg',
  },
  {
    id: 125,
    name: 'コズミックミートン',
    nameEn: 'Cosmic Meeton',
    rarity: 'super_rare',
    worldId: 1,
    stageId: 5,
    rank: 3,
    phrase: "It's a pleasure to meet you!",
    phraseJa: 'おあいできて こうえいです！',
    imageUrl: '/images/monsters/125.svg',
  },
]
```

---

## 4. クイズ問題データ（ワールド1）

### 問題プール方式について

各ステージ × 各ランクには **出題数の約2倍の問題プール** を用意する。
毎回プレイ時にプールからランダムに必要数を抽出して出題する。

| ランク | 出題数 | プール数（目安） |
|--------|--------|-----------------|
| ランク1 | 5問 | 10問以上 |
| ランク2 | 7問 | 14問以上 |
| ランク3 | 10問 | 20問以上 |

「えらんでポン！」の選択肢の表示順も毎回ランダム化する。
`correctIndex` はシャッフル前の基準であり、実行時にエンジン側で正解の位置を追跡する。

### 4.1 ステージ1「Hello!」

#### ランク1（えらんでポン！中心 × プール10問 → 毎回5問抽出）
```typescript
// src/data/questions/world1/stage1-rank1.ts
export const STAGE1_RANK1_QUESTIONS: Question[] = [
  {
    id: 'w1-s1-r1-q1',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: 'あいさつの えいごは どれかな？',
    hint: '「こんにちは」は えいごで...',
    data: {
      options: ['Hello', 'Dog', 'Red', 'Five'],
      correctIndex: 0,
    },
  },
  {
    id: 'w1-s1-r1-q2',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: '「こんにちは」は えいごで なんという？',
    hint: 'H ではじまるよ',
    data: {
      options: ['Goodbye', 'Hello', 'Thank you', 'Sorry'],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r1-q3',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: '「Hi」は にほんごで どういう いみ？',
    hint: 'Hello とおなじ いみだよ',
    data: {
      options: ['さようなら', 'ありがとう', 'やあ、こんにちは', 'ごめんなさい'],
      correctIndex: 2,
    },
  },
  {
    id: 'w1-s1-r1-q4',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: 'ともだちに あったら なんて いう？',
    hint: 'あいさつの ことばだよ',
    data: {
      options: ['Sorry', 'Please', 'Hello', 'No'],
      correctIndex: 2,
    },
  },
  {
    id: 'w1-s1-r1-q5',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: 'あさの あいさつは どれ？',
    hint: '「おはよう」は えいごで...',
    data: {
      options: ['Good night', 'Good morning', 'Good bye', 'Good dog'],
      correctIndex: 1,
    },
  },
  // ===== プール追加分（ここから下が追加の5問）=====
  {
    id: 'w1-s1-r1-q6',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: '「Hello」と おなじ いみの ことばは？',
    hint: 'みじかい あいさつだよ',
    data: {
      options: ['Bye', 'Hi', 'No', 'Cat'],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r1-q7',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: 'せんせいに あったとき なんて いう？',
    hint: 'まいにち つかう あいさつだよ',
    data: {
      options: ['Hello', 'Banana', 'Jump', 'Blue'],
      correctIndex: 0,
    },
  },
  {
    id: 'w1-s1-r1-q8',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: 'あいさつ じゃない ことばは どれ？',
    hint: 'あいさつは Hello や Hi だよ',
    data: {
      options: ['Hello', 'Hi', 'Apple', 'Good morning'],
      correctIndex: 2,
    },
  },
  {
    id: 'w1-s1-r1-q9',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: 'よるの あいさつは どれ？',
    hint: '「おやすみなさい」は えいごで...',
    data: {
      options: ['Good morning', 'Good afternoon', 'Good evening', 'Good night'],
      correctIndex: 3,
    },
  },
  {
    id: 'w1-s1-r1-q10',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 1,
    prompt: 'えの なかの こは なんて いってる？ 🙋',
    hint: 'てを ふって あいさつしてるよ',
    data: {
      options: ['Thank you', 'Hello', 'Sorry', 'Please'],
      correctIndex: 1,
    },
  },
]
```

#### ランク2（えらんでポン！+ ならべてつくろう！ × プール14問 → 毎回7問抽出）
```typescript
// src/data/questions/world1/stage1-rank2.ts
export const STAGE1_RANK2_QUESTIONS: Question[] = [
  {
    id: 'w1-s1-r2-q1',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'ゆうがたの あいさつは どれ？',
    hint: '「こんばんは」だよ',
    data: {
      options: ['Good morning', 'Good afternoon', 'Good evening', 'Good night'],
      correctIndex: 2,
    },
  },
  {
    id: 'w1-s1-r2-q2',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'ただしい じゅんばんに ならべよう！',
    hint: '「こんにちは、わたしは Tom です」',
    data: {
      words: ['am', 'Hello,', 'Tom', 'I', '.'],
      correctOrder: ['Hello,', 'I', 'am', 'Tom', '.'],
    },
  },
  {
    id: 'w1-s1-r2-q3',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: '「Good night」は にほんごで どういう いみ？',
    hint: 'ねるまえの あいさつだよ',
    data: {
      options: ['おはよう', 'こんにちは', 'こんばんは', 'おやすみなさい'],
      correctIndex: 3,
    },
  },
  {
    id: 'w1-s1-r2-q4',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'ただしい じゅんばんに ならべよう！',
    hint: '「おはよう、げんきですか？」',
    data: {
      words: ['morning,', 'are', 'Good', 'you?', 'how'],
      correctOrder: ['Good', 'morning,', 'how', 'are', 'you?'],
    },
  },
  {
    id: 'w1-s1-r2-q5',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'おひるの あいさつは どれ？',
    hint: '「こんにちは（ひる）」だよ',
    data: {
      options: ['Good morning', 'Good afternoon', 'Good evening', 'Good night'],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r2-q6',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'ただしい じゅんばんに ならべよう！',
    hint: '「やあ！ぼくの なまえは Ken です」',
    data: {
      words: ['name', 'Hi!', 'Ken', 'is', 'My', '.'],
      correctOrder: ['Hi!', 'My', 'name', 'is', 'Ken', '.'],
    },
  },
  {
    id: 'w1-s1-r2-q7',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'Hello と おなじ いみの ことばは？',
    hint: 'みじかい あいさつだよ',
    data: {
      options: ['Bye', 'Hi', 'No', 'Yes'],
      correctIndex: 1,
    },
  },
  // ===== プール追加分（ここから下が追加の7問）=====
  {
    id: 'w1-s1-r2-q8',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: '「Good afternoon」は いつ つかう あいさつ？',
    hint: 'おひるの あいさつだよ',
    data: {
      options: ['あさ', 'ひる', 'よる', 'ねるまえ'],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r2-q9',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'ただしい じゅんばんに ならべよう！',
    hint: '「こんばんは、わたしは Yuki です」',
    data: {
      words: ['I', 'Good', 'evening,', 'am', 'Yuki', '.'],
      correctOrder: ['Good', 'evening,', 'I', 'am', 'Yuki', '.'],
    },
  },
  {
    id: 'w1-s1-r2-q10',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'あいさつの じゅんばんで ただしいのは？',
    hint: 'あさ → ひる → よる の じゅんだよ',
    data: {
      options: [
        'Good evening → Good morning',
        'Good morning → Good afternoon',
        'Good night → Good morning',
        'Good afternoon → Good morning',
      ],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r2-q11',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'ただしい じゅんばんに ならべよう！',
    hint: '「おやすみなさい、またあした」',
    data: {
      words: ['night.', 'See', 'Good', 'tomorrow.', 'you'],
      correctOrder: ['Good', 'night.', 'See', 'you', 'tomorrow.'],
    },
  },
  {
    id: 'w1-s1-r2-q12',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: '「Good morning」を にほんごで いうと？',
    hint: 'あさの あいさつだよ',
    data: {
      options: ['こんばんは', 'おはよう', 'さようなら', 'おやすみ'],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r2-q13',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'ただしい じゅんばんに ならべよう！',
    hint: '「こんにちは！ げんきですか？」',
    data: {
      words: ['are', 'Hello!', 'you?', 'How'],
      correctOrder: ['Hello!', 'How', 'are', 'you?'],
    },
  },
  {
    id: 'w1-s1-r2-q14',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 2,
    prompt: 'あいさつ じゃない ことばは どれ？',
    hint: 'あいさつは じかんに よって かわるよ',
    data: {
      options: ['Good morning', 'Good afternoon', 'Good job', 'Good evening'],
      correctIndex: 2,
    },
  },
]
```

#### ランク3（全形式 × プール20問 → 毎回10問抽出）
```typescript
// src/data/questions/world1/stage1-rank3.ts
export const STAGE1_RANK3_QUESTIONS: Question[] = [
  {
    id: 'w1-s1-r3-q1',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['am', 'Hello,', 'fine', 'I', '.'],
      correctOrder: ['Hello,', 'I', 'am', 'fine', '.'],
    },
  },
  {
    id: 'w1-s1-r3-q2',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしいのは どれ？',
    data: {
      options: ['I is Tom.', 'I am Tom.', 'I are Tom.', 'I be Tom.'],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r3-q3',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['you?', 'are', 'How', 'fine,', "I'm", 'you.', 'thank'],
      correctOrder: ['How', 'are', 'you?', "I'm", 'fine,', 'thank', 'you.'],
    },
  },
  {
    id: 'w1-s1-r3-q4',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: '「おはよう」「こんにちは」「こんばんは」の ただしい じゅんばんは？',
    data: {
      options: [
        'Good evening → Good morning → Good afternoon',
        'Good morning → Good afternoon → Good evening',
        'Good afternoon → Good morning → Good evening',
        'Good morning → Good evening → Good afternoon',
      ],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r3-q5',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['to', 'Nice', 'you!', 'meet'],
      correctOrder: ['Nice', 'to', 'meet', 'you!'],
    },
  },
  {
    id: 'w1-s1-r3-q6',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'せんせいに あいさつするとき、ただしいのは？',
    data: {
      options: [
        'Hello teacher.',
        'Hello, Teacher.',
        'Hi teacher',
        'Hey teacher!',
      ],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r3-q7',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['evening.', 'Good', 'name', 'My', 'Yuki.', 'is'],
      correctOrder: ['Good', 'evening.', 'My', 'name', 'is', 'Yuki.'],
    },
  },
  {
    id: 'w1-s1-r3-q8',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: '「How are you?」に こたえるとき、ただしくないのは？',
    data: {
      options: ["I'm fine.", "I'm good.", "I'm happy.", "I'm morning."],
      correctIndex: 3,
    },
  },
  {
    id: 'w1-s1-r3-q9',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['See', 'Goodbye!', 'later.', 'you'],
      correctOrder: ['Goodbye!', 'See', 'you', 'later.'],
    },
  },
  {
    id: 'w1-s1-r3-q10',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'はじめて あった ひとへの あいさつで ただしいのは？',
    data: {
      options: [
        'Hello. See you later.',
        'Good night. How are you?',
        'Hello. Nice to meet you.',
        'Goodbye. I am fine.',
      ],
      correctIndex: 2,
    },
  },
  // ===== プール追加分（ここから下が追加の10問）=====
  {
    id: 'w1-s1-r3-q11',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['morning!', 'am', 'Good', 'fine.', 'I'],
      correctOrder: ['Good', 'morning!', 'I', 'am', 'fine.'],
    },
  },
  {
    id: 'w1-s1-r3-q12',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ともだちが 「How are you?」と きいたよ。なんて こたえる？',
    data: {
      options: ["I'm fine, thank you.", "My name is Tom.", "Nice to meet you.", "See you later."],
      correctIndex: 0,
    },
  },
  {
    id: 'w1-s1-r3-q13',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['meet', 'Nice', 'too!', 'you,', 'to'],
      correctOrder: ['Nice', 'to', 'meet', 'you,', 'too!'],
    },
  },
  {
    id: 'w1-s1-r3-q14',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'がっこうが おわったとき、ともだちに なんて いう？',
    data: {
      options: ['Good morning!', 'Hello!', 'See you tomorrow!', 'How are you?'],
      correctIndex: 2,
    },
  },
  {
    id: 'w1-s1-r3-q15',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['Hello!', 'is', 'name', 'My', 'Hana.'],
      correctOrder: ['Hello!', 'My', 'name', 'is', 'Hana.'],
    },
  },
  {
    id: 'w1-s1-r3-q16',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'つぎの ぶんの ( ) に はいる ことばは？: "( ), I am Ken."',
    data: {
      options: ['Goodbye', 'Hello', 'Thank you', 'Sorry'],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r3-q17',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['afternoon.', 'are', 'Good', 'How', 'you?'],
      correctOrder: ['Good', 'afternoon.', 'How', 'are', 'you?'],
    },
  },
  {
    id: 'w1-s1-r3-q18',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい あいさつの ペアは どれ？',
    data: {
      options: [
        'Hello! → Goodbye!',
        'Hello! → Hello!（または Hi!）',
        'Good night! → Good morning!',
        'How are you? → Thank you!',
      ],
      correctIndex: 1,
    },
  },
  {
    id: 'w1-s1-r3-q19',
    type: 'sort',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'ただしい じゅんばんに ならべよう！',
    data: {
      words: ['you!', 'a', 'Have', 'nice', 'Goodbye!', 'day.'],
      correctOrder: ['Goodbye!', 'Have', 'a', 'nice', 'day.'],
    },
  },
  {
    id: 'w1-s1-r3-q20',
    type: 'select',
    worldId: 1,
    stageId: 1,
    rank: 3,
    prompt: 'はじめて あった ひとに いう あいさつの じゅんばんは？',
    data: {
      options: [
        'Hello → Goodbye → Nice to meet you',
        'Nice to meet you → Hello → How are you?',
        'Hello → Nice to meet you → How are you?',
        'How are you? → Hello → Nice to meet you',
      ],
      correctIndex: 2,
    },
  },
]
```

---

## 5. ランク設定マスター

```typescript
// src/data/rankConfig.ts
export const RANK_CONFIG = {
  1: {
    name: 'ブロンズ',
    nameEn: 'Bronze',
    questionsPerStage: 5,
    timeLimitSeconds: null,     // 制限時間なし
    hintMode: 'always',         // 'always' | 'button' | 'none'
    quizTypes: ['select'],
    color: '#CD7F32',
  },
  2: {
    name: 'シルバー',
    nameEn: 'Silver',
    questionsPerStage: 7,
    timeLimitSeconds: 30,
    hintMode: 'button',
    quizTypes: ['select', 'sort'],
    color: '#C0C0C0',
  },
  3: {
    name: 'ゴールド',
    nameEn: 'Gold',
    questionsPerStage: 10,
    timeLimitSeconds: 20,
    hintMode: 'none',
    quizTypes: ['select', 'sort', 'fill_blank', 'match'],
    color: '#FFD700',
  },
} as const

export const STAR_THRESHOLDS = {
  star1: 0.0,   // 0%以上で星1（クリア扱い）
  star2: 0.6,   // 60%以上で星2
  star3: 0.9,   // 90%以上で星3
}
```

---

## 6. アバターマスター

```typescript
// src/data/avatars.ts
export const AVATARS = [
  { id: 1, name: 'ねこ', emoji: '🐱' },
  { id: 2, name: 'いぬ', emoji: '🐶' },
  { id: 3, name: 'うさぎ', emoji: '🐰' },
  { id: 4, name: 'くま', emoji: '🐻' },
  { id: 5, name: 'ぺんぎん', emoji: '🐧' },
  { id: 6, name: 'きつね', emoji: '🦊' },
] as const
```

---

## 7. 残りステージの問題データ（ステージ2〜5）

ステージ2〜5 の問題データは、ステージ1と同じ **問題プール方式** で以下のファイルに定義する。
実装時に同一構造で作成すること。

**重要: 各ファイルには出題数の約2倍の問題プールを用意する。**

```
src/data/questions/world1/
├── stage1-rank1.ts  ✅ 上記で定義済み（プール10問 → 5問抽出）
├── stage1-rank2.ts  ✅ 上記で定義済み（プール14問 → 7問抽出）
├── stage1-rank3.ts  ✅ 上記で定義済み（プール20問 → 10問抽出）
├── stage2-rank1.ts  （I am ... の基本問題 プール10問 → 5問抽出）
├── stage2-rank2.ts  （I am ... の発展問題 プール14問 → 7問抽出）
├── stage2-rank3.ts  （I am ... の応用問題 プール20問 → 10問抽出）
├── stage3-rank1.ts  （How are you? の基本問題 プール10問 → 5問抽出）
├── stage3-rank2.ts  （How are you? の発展問題 プール14問 → 7問抽出）
├── stage3-rank3.ts  （How are you? の応用問題 プール20問 → 10問抽出）
├── stage4-rank1.ts  （Goodbye! の基本問題 プール10問 → 5問抽出）
├── stage4-rank2.ts  （Goodbye! の発展問題 プール14問 → 7問抽出）
├── stage4-rank3.ts  （Goodbye! の応用問題 プール20問 → 10問抽出）
├── stage5-rank1.ts  （Nice to meet you! の基本問題 プール10問 → 5問抽出）
├── stage5-rank2.ts  （Nice to meet you! の発展問題 プール14問 → 7問抽出）
└── stage5-rank3.ts  （Nice to meet you! の応用問題 プール20問 → 10問抽出）
```

**問題プール総数（ワールド1）:** 5ステージ × (10+14+20) = 220問

各ステージ × ランクの問題テーマ:

| ステージ | ランク1（プール10問） | ランク2（プール14問） | ランク3（プール20問） |
|---------|---------|---------|---------|
| 1. Hello! | 基本あいさつの意味 | 時間帯別あいさつ+並び替え | あいさつの会話全体の構成 |
| 2. I am ... | I am + 名前の基本 | My name is + 並び替え | 自己紹介文の組み立て |
| 3. How are you? | How are you? の意味 | 返事のバリエーション | Q&Aの会話構成 |
| 4. Goodbye! | 別れのあいさつ基本 | See you + バリエーション | 場面に応じた使い分け |
| 5. Nice to meet you! | はじめましての意味 | 自己紹介+はじめまして | 初対面の会話全体 |
