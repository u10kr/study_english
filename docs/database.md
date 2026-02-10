# DB設計書

## 1. ER図

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────────┐
│    users     │     │    world_rank    │     │   stage_progress     │
├──────────────┤     ├──────────────────┤     ├──────────────────────┤
│ id (PK)      │──┐  │ id (PK)          │     │ id (PK)              │
│ nickname     │  ├──│ user_id (FK)     │  ┌──│ user_id (FK)         │
│ avatar_id    │  │  │ world_id         │  │  │ world_id             │
│ created_at   │  │  │ current_rank     │  │  │ stage_id             │
└──────────────┘  │  │ rank_unlocked_at │  │  │ rank                 │
                  │  │ is_master        │  │  │ stars                │
                  │  └──────────────────┘  │  │ is_cleared           │
                  │                        │  │ best_score           │
                  │  ┌──────────────────┐  │  │ cleared_at           │
                  │  │monster_collection│  │  └──────────────────────┘
                  │  ├──────────────────┤  │
                  ├──│ user_id (FK)     │  │
                  │  │ id (PK)          │  │
                  │  │ monster_id       │──┘
                  │  │ rarity           │
                  └──│ obtained_at      │
                     └──────────────────┘
```

---

## 2. テーブル定義

### 2.1 users

ユーザー基本情報。Supabase Auth と連携。

| カラム | 型 | NULL | デフォルト | 説明 |
|--------|-----|------|-----------|------|
| id | uuid | NO | auth.uid() | PK。Supabase Auth のユーザーID |
| nickname | text | NO | - | ひらがな/カタカナのニックネーム |
| avatar_id | integer | NO | 1 | アバターアイコンID（1〜6） |
| created_at | timestamptz | NO | now() | 登録日時 |

### 2.2 world_rank

各ワールドの周回ランク管理。

| カラム | 型 | NULL | デフォルト | 説明 |
|--------|-----|------|-----------|------|
| id | uuid | NO | gen_random_uuid() | PK |
| user_id | uuid | NO | - | FK → users.id |
| world_id | integer | NO | - | ワールドID（1〜5） |
| current_rank | integer | NO | 1 | 現在のランク（1〜3） |
| rank_unlocked_at | timestamptz | NO | now() | 現ランク解放日時 |
| is_master | boolean | NO | false | 全ランク制覇フラグ |

- UNIQUE制約: `(user_id, world_id)`

### 2.3 stage_progress

ステージごと・ランクごとのクリア状況。

| カラム | 型 | NULL | デフォルト | 説明 |
|--------|-----|------|-----------|------|
| id | uuid | NO | gen_random_uuid() | PK |
| user_id | uuid | NO | - | FK → users.id |
| world_id | integer | NO | - | ワールドID（1〜5） |
| stage_id | integer | NO | - | ステージID（1〜8） |
| rank | integer | NO | - | どのランクでのクリアか（1〜3） |
| stars | integer | NO | 0 | 星評価（1〜3） |
| is_cleared | boolean | NO | false | クリア済みフラグ |
| best_score | integer | NO | 0 | 最高スコア（正解数） |
| cleared_at | timestamptz | YES | null | 初回クリア日時 |

- UNIQUE制約: `(user_id, world_id, stage_id, rank)`

### 2.4 monster_collection

ユーザーが獲得したモンスター。

| カラム | 型 | NULL | デフォルト | 説明 |
|--------|-----|------|-----------|------|
| id | uuid | NO | gen_random_uuid() | PK |
| user_id | uuid | NO | - | FK → users.id |
| monster_id | integer | NO | - | モンスターマスターID |
| rarity | text | NO | - | 'normal' / 'rare' / 'super_rare' |
| obtained_at | timestamptz | NO | now() | 獲得日時 |

- UNIQUE制約: `(user_id, monster_id)`

---

## 3. RLS（Row Level Security）ポリシー

全テーブルでRLSを有効化し、ユーザーは自分のデータのみ操作可能とする。

### users
```sql
-- 自分のデータのみ参照
CREATE POLICY "users_select_own" ON users
  FOR SELECT USING (auth.uid() = id);

-- 自分のデータのみ挿入
CREATE POLICY "users_insert_own" ON users
  FOR INSERT WITH CHECK (auth.uid() = id);

-- 自分のデータのみ更新
CREATE POLICY "users_update_own" ON users
  FOR UPDATE USING (auth.uid() = id);
```

### world_rank
```sql
CREATE POLICY "world_rank_select_own" ON world_rank
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "world_rank_insert_own" ON world_rank
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "world_rank_update_own" ON world_rank
  FOR UPDATE USING (auth.uid() = user_id);
```

### stage_progress
```sql
CREATE POLICY "stage_progress_select_own" ON stage_progress
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "stage_progress_insert_own" ON stage_progress
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "stage_progress_update_own" ON stage_progress
  FOR UPDATE USING (auth.uid() = user_id);
```

### monster_collection
```sql
CREATE POLICY "monster_collection_select_own" ON monster_collection
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "monster_collection_insert_own" ON monster_collection
  FOR INSERT WITH CHECK (auth.uid() = user_id);
```

---

## 4. マイグレーションSQL

Supabase の `apply_migration` で実行する初期マイグレーション。

```sql
-- ========================================
-- Migration: 001_initial_schema
-- ========================================

-- 1. users テーブル
CREATE TABLE users (
  id uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  nickname text NOT NULL,
  avatar_id integer NOT NULL DEFAULT 1 CHECK (avatar_id BETWEEN 1 AND 6),
  created_at timestamptz NOT NULL DEFAULT now()
);

ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY "users_select_own" ON users
  FOR SELECT USING (auth.uid() = id);
CREATE POLICY "users_insert_own" ON users
  FOR INSERT WITH CHECK (auth.uid() = id);
CREATE POLICY "users_update_own" ON users
  FOR UPDATE USING (auth.uid() = id);

-- 2. world_rank テーブル
CREATE TABLE world_rank (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  world_id integer NOT NULL CHECK (world_id BETWEEN 1 AND 5),
  current_rank integer NOT NULL DEFAULT 1 CHECK (current_rank BETWEEN 1 AND 3),
  rank_unlocked_at timestamptz NOT NULL DEFAULT now(),
  is_master boolean NOT NULL DEFAULT false,
  UNIQUE (user_id, world_id)
);

ALTER TABLE world_rank ENABLE ROW LEVEL SECURITY;

CREATE POLICY "world_rank_select_own" ON world_rank
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "world_rank_insert_own" ON world_rank
  FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "world_rank_update_own" ON world_rank
  FOR UPDATE USING (auth.uid() = user_id);

-- 3. stage_progress テーブル
CREATE TABLE stage_progress (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  world_id integer NOT NULL CHECK (world_id BETWEEN 1 AND 5),
  stage_id integer NOT NULL CHECK (stage_id BETWEEN 1 AND 8),
  rank integer NOT NULL CHECK (rank BETWEEN 1 AND 3),
  stars integer NOT NULL DEFAULT 0 CHECK (stars BETWEEN 0 AND 3),
  is_cleared boolean NOT NULL DEFAULT false,
  best_score integer NOT NULL DEFAULT 0,
  cleared_at timestamptz,
  UNIQUE (user_id, world_id, stage_id, rank)
);

ALTER TABLE stage_progress ENABLE ROW LEVEL SECURITY;

CREATE POLICY "stage_progress_select_own" ON stage_progress
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "stage_progress_insert_own" ON stage_progress
  FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "stage_progress_update_own" ON stage_progress
  FOR UPDATE USING (auth.uid() = user_id);

-- 4. monster_collection テーブル
CREATE TABLE monster_collection (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  monster_id integer NOT NULL,
  rarity text NOT NULL CHECK (rarity IN ('normal', 'rare', 'super_rare')),
  obtained_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (user_id, monster_id)
);

ALTER TABLE monster_collection ENABLE ROW LEVEL SECURITY;

CREATE POLICY "monster_collection_select_own" ON monster_collection
  FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "monster_collection_insert_own" ON monster_collection
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- 5. インデックス
CREATE INDEX idx_world_rank_user ON world_rank(user_id);
CREATE INDEX idx_stage_progress_user ON stage_progress(user_id);
CREATE INDEX idx_stage_progress_world ON stage_progress(user_id, world_id, rank);
CREATE INDEX idx_monster_collection_user ON monster_collection(user_id);

-- 6. ユーザー登録時に world_rank を自動作成するトリガー
CREATE OR REPLACE FUNCTION create_initial_world_ranks()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO world_rank (user_id, world_id, current_rank)
  VALUES
    (NEW.id, 1, 1);
    -- ワールド2〜5はワールド1クリア後に解放するため初期作成しない
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_user_created
  AFTER INSERT ON users
  FOR EACH ROW
  EXECUTE FUNCTION create_initial_world_ranks();
```

---

## 5. 主要クエリパターン

### ユーザーの全進捗を一括取得
```sql
SELECT
  wr.world_id,
  wr.current_rank,
  wr.is_master,
  sp.stage_id,
  sp.rank,
  sp.stars,
  sp.is_cleared,
  sp.best_score
FROM world_rank wr
LEFT JOIN stage_progress sp
  ON wr.user_id = sp.user_id AND wr.world_id = sp.world_id
WHERE wr.user_id = $1
ORDER BY wr.world_id, sp.rank, sp.stage_id;
```

### ランクアップ判定（全ランク共通: 全ステージ星3が条件）
```sql
-- ワールド内の全ステージが星3（満点）かチェック
SELECT COUNT(*) = (ステージ数)
FROM stage_progress
WHERE user_id = $1
  AND world_id = $2
  AND rank = $3
  AND stars = 3;
```

### モンスター図鑑データ取得
```sql
SELECT monster_id, rarity, obtained_at
FROM monster_collection
WHERE user_id = $1
ORDER BY monster_id;
```

### ステージクリア時のUPSERT
```sql
INSERT INTO stage_progress (user_id, world_id, stage_id, rank, stars, is_cleared, best_score, cleared_at)
VALUES ($1, $2, $3, $4, $5, true, $6, now())
ON CONFLICT (user_id, world_id, stage_id, rank)
DO UPDATE SET
  stars = GREATEST(stage_progress.stars, EXCLUDED.stars),
  best_score = GREATEST(stage_progress.best_score, EXCLUDED.best_score);
```
