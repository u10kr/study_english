# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**English Monster Collection** (えいごモンスターコレクション) — a browser game for 1st graders (6-7 years old) to learn English grammar through quiz-based monster collection. iOS Safari only, portrait orientation.

**Status:** Pre-implementation. Comprehensive documentation and HTML mockups are complete. Development follows 7 phases starting with scaffolding + Vercel deploy.

## Documentation Reference (重要)

**開発作業を行う際は、必ず `docs/` 配下の関連ドキュメントを読んでから着手すること。**
仕様・設計・型定義・データ構造はすべてドキュメントに定義済み。ドキュメントと矛盾する実装をしないこと。

| ドキュメント | 内容 | 参照タイミング |
|-------------|------|--------------|
| `docs/requirements.md` | 機能仕様、ランクシステム、クイズ形式、問題プール方式 | 機能の仕様確認時 |
| `docs/architecture.md` | 技術スタック、ディレクトリ構成、ルーティング、Zustandストア設計、クイズエンジンフロー | コンポーネント・ストア・ルーティング実装時 |
| `docs/database.md` | Supabaseテーブル(4つ)、RLSポリシー、マイグレーションSQL、クエリパターン | DB操作・Supabase連携実装時 |
| `docs/components.md` | コンポーネントツリー、共通コンポーネント仕様、アニメーション仕様、TypeScript型定義 | UI実装・型定義作成時 |
| `docs/master-data.md` | ワールド/ステージ/モンスター/問題データ定義(220問+) | マスターデータ投入・クイズデータ作成時 |
| `docs/screens.md` | 全画面のASCIIワイヤーフレーム(iPhone 375×812) | 画面レイアウト実装時 |
| `docs/tasks.md` | 7フェーズ48タスクの開発計画、依存関係、デプロイチェックポイント | 作業順序・完了条件の確認時 |

また、`mock/` ディレクトリにHTMLモックアップがある。UIの見た目・配色・レイアウトの参考にすること。

## Tech Stack

React 19 + TypeScript 5.7 + Vite 6 + Tailwind CSS + Zustand + Supabase + Framer Motion + @dnd-kit. Deployed on Vercel with GitHub auto-deploy.

## Working Directory (重要)

**ソースコードはすべて `web/` ディレクトリに配置する。**
`npm install` や `npm run dev` などのコマンドも `web/` 配下で実行すること。

```
C:\work\study_english\
├── docs/                # ドキュメント（仕様・設計）
├── mock/                # HTMLモックアップ
└── web/                 # ★ アプリケーション本体（Viteプロジェクト）
    ├── public/
    ├── src/
    ├── package.json
    ├── vite.config.ts
    ├── .env.local
    └── ...
```

## Planned Directory Structure

```
web/src/
├── components/          # Shared UI (Button, Header, StarRating, Timer, etc.)
├── features/
│   ├── auth/            # Login/register, authStore, useAuth
│   ├── quiz/            # ConversationDemo, SelectQuiz, SortQuiz, quizStore
│   ├── world/           # WorldMap, StageSelect, worldStore, useRankSystem
│   └── monster/         # MonsterBook, MonsterDetail, monsterStore
├── data/                # Master data as TypeScript constants
│   ├── worlds.ts, stages.ts, monsters.ts, rankConfig.ts, avatars.ts
│   ├── conversations.ts
│   └── questions/world1/stage{1-5}-rank{1-3}.ts
├── lib/                 # supabase.ts client, score.ts utilities
├── styles/              # global.css, variables.css, animations.css
└── types/               # user.ts, world.ts, quiz.ts, monster.ts
```

## Key Architecture Decisions

- **Master data lives in frontend** (TypeScript constants, not DB) — worlds, stages, monsters, questions
- **Supabase stores only user progress** — 4 tables: users, world_rank, stage_progress, monster_collection
- **Problem pool system** — Each stage×rank has ~2× more questions than needed (e.g., 10-question pool → 5 randomly selected per play). Options order also shuffled. See `docs/master-data.md` §4.
- **Auth uses email workaround** — Nickname converted to `{nickname}@english-monster.local` for Supabase Auth
- **Rank progression** — Bronze→Silver→Gold per world. Rank-up requires ALL stages at star 3 (90%+)
- **Conversation demo** — Shown before every quiz (skippable). Monster dialogue introduces grammar in context.

## Design Constraints

- **Target audience: 6-7 year olds** — No kanji. Hiragana/katakana/alphabet only. Large buttons (min 48px). Bright pastel colors.
- **iOS Safari only** — iPhone SE 2nd gen through iPhone 15 Pro Max. Safe Area handling required on all screens (`env(safe-area-inset-*)`).
- **Portrait fixed** — No landscape support.
- **PWA** — Standalone mode, `viewport-fit=cover`, apple-mobile-web-app-capable.

## Design Tokens

Primary: `#FF6B6B`, Secondary: `#4ECDC4`, Accent: `#FFE66D`, Background: `#FFF8E7`. Font: "M PLUS Rounded 1c". See `mock/common.css` for full token set.

## Development Phases

1. **Phase 1** — Vite scaffold + Vercel deploy (get blank page on iPhone ASAP)
2. **Phase 2** — Supabase setup + auth screens
3. **Phase 3** — World map + stage select
4. **Phase 4** — Quiz engine (conversation demo, select quiz, sort quiz, timer, result, progress save)
5. **Phase 5** — Rank system (rank-up logic, animation, remaining stage question pools)
6. **Phase 6** — Monster collection (obtain, book, detail screens)
7. **Phase 7** — UI polish, iOS optimization, PWA, final testing

Deploy and test on iPhone after each phase. See `docs/tasks.md` for detailed task breakdown.

## Build & Development Commands

すべて `web/` ディレクトリ内で実行する。

```bash
# Not yet initialized. Phase 1 will run:
cd web
npm create vite@latest . -- --template react-ts
npm install react-router-dom zustand @supabase/supabase-js framer-motion @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
npm run dev          # Local development server
npm run build        # Production build
npm run preview      # Preview production build
```

## Environment Variables

```
VITE_SUPABASE_URL=<supabase-project-url>
VITE_SUPABASE_ANON_KEY=<supabase-anon-key>
```

Store in `web/.env.local` (gitignored) and Vercel environment settings.

## Git & Deploy Settings

- **Gitコミットのメールアドレス:** `kobayuu0713@gmail.com` を使用すること。ユーザーが異なるアドレスを指定した場合は確認・指摘すること。
- **Vercelプロジェクト名:** `study_english`
