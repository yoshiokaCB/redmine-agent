指定ユーザーの Slack スレッドを取得し、Redmine チケットへの登録を 1 件ずつ対話形式で行う。

引数: $ARGUMENTS

## 引数の解析

以下の形式をサポートする。

- `--days=N`: 過去 N 日間のメッセージを対象（例: `--days=7`）
- `--since=YYYY-MM-DD`: 指定日以降のメッセージを対象（例: `--since=2026-04-01`）
- `--limit=N`: 取得件数の上限（デフォルト: 20）

`--days` と `--since` が両方指定された場合は両方の条件を AND で適用する。

## 手順

### 1. 環境変数の確認

`SLACK_USER_TOKEN`、`SLACK_USER_ID`、`REDMINE_URL`、`REDMINE_API_KEY` が揃っていることを確認する。
いずれかが未設定の場合はエラーを表示して終了する。

### 2. 期間の計算

引数から oldest（Unix タイムスタンプ）を計算する。

```bash
# --days=7 の場合（macOS）
OLDEST=$(date -v -7d +%s)

# --since=2026-04-01 の場合（macOS）
OLDEST=$(date -j -f "%Y-%m-%d" "2026-04-01" +%s)
```

両方指定された場合は大きい方（より新しい日時）を使用する。

### 3. Slack メッセージ検索

`search.messages` API でユーザーの投稿を取得する。

```bash
curl -s -G "https://slack.com/api/search.messages" \
  -H "Authorization: Bearer $SLACK_USER_TOKEN" \
  --data-urlencode "query=from:<$SLACK_USER_ID>" \
  --data-urlencode "count=${LIMIT:-20}" \
  --data-urlencode "sort=timestamp" \
  --data-urlencode "sort_dir=desc"
```

レスポンスの `messages.matches` から以下を抽出する。

- `ts`: メッセージのタイムスタンプ
- `thread_ts`: スレッド親の ts（未設定の場合は `ts` と同値とみなす）
- `channel.id`: チャンネル ID
- `channel.name`: チャンネル名
- `text`: メッセージ本文
- `permalink`: Slack パーマリンク

**フィルタリング:**
- `channel.is_channel = false` または `channel.is_group = true` または `channel.is_im = true` または `channel.is_mpim = true` のメッセージ（プライベートチャンネル・DM）は除外する
- `ts != thread_ts` のメッセージ（スレッド返信）は除外する
- 同一 `thread_ts` が複数ある場合は 1 件にまとめる
- `--days` / `--since` の oldest より古い `ts` は除外する

### 4. スレッド返信の取得

各スレッド親メッセージに対して返信を取得する。

```bash
curl -s -G "https://slack.com/api/conversations.replies" \
  -H "Authorization: Bearer $SLACK_USER_TOKEN" \
  --data-urlencode "channel=CHANNEL_ID" \
  --data-urlencode "ts=THREAD_TS"
```

レスポンスの `messages` 配列（先頭が親メッセージ、以降が返信）を時系列順に保持する。

### 5. メッセージ一覧の表示

取得したスレッドをテーブル形式で表示する。

```
X 件のスレッドが見つかりました。

| # | 日時 (JST)       | チャンネル   | 内容（先頭 80 文字）            | 返信数 |
|---|------------------|-------------|-------------------------------|--------|
| 1 | 2026-05-01 10:00 | #general    | 〇〇の件について確認したい...    | 3      |
| 2 | 2026-04-30 15:30 | #random     | 明日のミーティングですが...       | 1      |
```

### 6. チケット化確認ループ

番号順に各スレッドを処理する。ユーザーが「終了」を選ぶまで繰り返す。

#### 6-1. スレッド全文の表示

```
--- スレッド 1/X ---
チャンネル: #general
投稿日時: 2026-05-01 10:00 JST
permalink: https://...

[親メッセージ]
〇〇の件について確認したいのですが...

[返信 1] 2026-05-01 10:05 JST
承知しました。〇〇については...

[返信 2] 2026-05-01 10:10 JST
補足です。△△の点は...
```

#### 6-2. description の生成判断

スレッド全体を読んで、以下の基準で description を組み立てる。

- **1 つにまとめる**: 返信が補足・追記・確認であり、一連の流れとして読める場合
- **コメントに分ける**: 返信が別トピック・独立した決定事項を含む場合
- **矛盾の解決**: 親と返信で情報が矛盾する場合、時系列と文脈から正しい情報に揃え、矛盾点に注記を付ける

**description テンプレート:**

```markdown
<内容>

---
slack_ts: 1234567890.123456
channel: #channel-name
posted_at: 2026-05-01 10:00 JST
permalink: https://...
```

#### 6-3. タイトルの提案

スレッド内容から日本語のチケットタイトルを生成して提案する（最大 255 文字）。

#### 6-4. 重複チェック

提案タイトルをもとにキーワードを展開し（最大 5 語）、Redmine を検索する。

```bash
curl -s \
  -H "X-Redmine-API-Key: $REDMINE_API_KEY" \
  "$REDMINE_URL/search.json?q=キーワード&issues=1&limit=25&scope=all"
```

キーワードごとに実行し、結果をマージ・スコアリングして重複候補を提示する（`/search` コマンドの手順に準拠）。

#### 6-5. ユーザーへの確認

以下の形式で選択肢を提示する。

```
提案タイトル: 〇〇についての確認

重複チェック結果:
  - #123「〇〇の対応について」（スコア: 5）
  - #456「△△の調査」（スコア: 2）

操作を選択してください:
  1. 新規チケット作成
  2. 既存チケット #123 にコメント追加
  3. 既存チケット #456 にコメント追加
  4. スキップ（次のスレッドへ）
  5. 終了
```

重複候補がない場合は選択肢 2・3 を表示しない。

#### 6-6. 実行

**新規チケット作成（選択肢 1）:**

```bash
curl -s -X POST "$REDMINE_URL/issues.json" \
  -H "X-Redmine-API-Key: $REDMINE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {
      "project_id": "redmine-mcp",
      "status_id": 1,
      "subject": "タイトル",
      "description": "description本文"
    }
  }'
```

成功したらチケット ID と URL を表示する。
description を分割する場合は、チケット作成後に続けてコメントを追加する。

**既存チケットへのコメント追加（選択肢 2・3）:**

```bash
curl -s -X PUT "$REDMINE_URL/issues/ISSUE_ID.json" \
  -H "X-Redmine-API-Key: $REDMINE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue": {"notes": "コメント内容"}}'
```

コメント内容はスレッドの内容をそのまま使用する（description テンプレートと同形式）。

#### 6-7. 次のスレッドへ

全スレッドを処理したか、ユーザーが「終了」を選択したら処理を終了し、登録結果のサマリーを表示する。

```
処理完了:
  新規作成: 2 件（#789、#790）
  コメント追加: 1 件（#123）
  スキップ: 1 件
```

## ルール

- `POST`/`PUT` はユーザーが明示的に選択した場合のみ実行する
- タイトルと description は日本語で記述する
- description は Markdown 形式
- CLAUDE.md の基本方針に従う
