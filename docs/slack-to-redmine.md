# Slack → Redmine チケット登録 設計書

## 概要

指定ユーザーの Slack メッセージ（スレッド単位）を取得し、Redmine チケットとして登録する機能。
ユーザーが 1 件ずつ確認しながら登録・スキップを選択する対話型フロー。

---

## 確定した設計方針

| 項目 | 決定内容 |
|------|---------|
| チケット化の粒度 | スレッド全体（親＋返信）= チケット 1 件 |
| 登録対象の選別 | ユーザーが 1 件ずつ確認してから登録 |
| 重複防止 | タイトルキーワードで Redmine を検索して確認。既存チケットがある場合はコメントとして追加 |
| 取得単位 | チャンネルではなくユーザー指定（`SLACK_USER_ID`）でメッセージを取得 |
| 対象チャンネル | パブリックチャンネルのみ（プライベートチャンネル・DM は対象外） |
| スレッド返信 | description に含める |
| Slack 認証 | User Token（`xoxp-`） |
| 取得期間 | 過去 N 日 または 特定日時以降（両方サポート） |

---

## 環境変数

`.env` / `.env.example` に以下を追加する。

```
SLACK_USER_TOKEN=xoxp-your_user_token_here
SLACK_USER_ID=U0123456789
```

### 必要な User Token Scopes（Slack アプリ設定）

| スコープ | 用途 |
|---------|------|
| `search:read` | `search.messages` でユーザーのメッセージ検索 |
| `channels:history` | パブリックチャンネルのスレッド返信取得 |
| `channels:read` | チャンネル情報取得 |
| `users:read` | 投稿者名の解決 |

---

## コンポーネント構成

```
.claude/commands/
  slack-to-redmine.md   # スラッシュコマンド（対話型フロー）
```

複数ステップにわたるが、ユーザーとの対話が必要なためサブエージェントではなくスラッシュコマンドとして実装する。

---

## Slack API

### ユーザーのメッセージ検索

```bash
curl -s -G "https://slack.com/api/search.messages" \
  -H "Authorization: Bearer $SLACK_USER_TOKEN" \
  --data-urlencode "query=from:<$SLACK_USER_ID>" \
  --data-urlencode "count=20" \
  --data-urlencode "sort=timestamp" \
  --data-urlencode "sort_dir=desc"
```

- レスポンスの `messages.matches` を使用
- `ts == thread_ts`（またはフィールドなし）= スレッド親メッセージ → 対象
- `ts != thread_ts` = スレッド返信 → ここでは除外（返信は次ステップで取得）
- 同一 `thread_ts` の重複は除去する

### スレッド返信の取得

```bash
curl -s -G "https://slack.com/api/conversations.replies" \
  -H "Authorization: Bearer $SLACK_USER_TOKEN" \
  --data-urlencode "channel=$CHANNEL_ID" \
  --data-urlencode "ts=$THREAD_TS"
```

---

## ワークフロー

```
1. 引数を解析（--days=N / --since=YYYY-MM-DD / --limit=N）
2. search.messages でスレッド親メッセージ一覧を取得
3. 各スレッドの返信を conversations.replies で取得
4. スレッド一覧をテーブル表示

ループ（各スレッドについて）:
  5. スレッド全文を表示
  6. Claude がチケットタイトルを提案（ユーザーが編集可能）
  7. 提案タイトルからキーワード展開し Redmine を検索（/search コマンドの手順に準拠）
  8. 重複候補を提示し、ユーザーが選択:
       a. 新規チケット作成
       b. 既存チケット #XXX にコメント追加
       c. スキップ（次のスレッドへ）
       d. 終了
  9. 選択に応じて POST / PUT を実行
```

---

## Description / コメントの生成ルール

スレッド（親メッセージ＋返信）の内容から description を組み立てる。

### まとめ方の判断基準

| パターン | 対応 |
|---------|------|
| 返信が補足・追記・確認であり一連の流れとして読める | 1 つにまとめて description に記載 |
| 返信が別トピック・別課題・独立した決定事項を含む | メイン内容を description、追加内容は別途コメントとして登録 |
| 親メッセージと返信で情報が矛盾する | 時系列と文脈から正しい情報に揃え、矛盾点には注記を付ける |

### description テンプレート

```markdown
<内容（本文）>

---
slack_ts: 1234567890.123456
channel: #channel-name
posted_at: 2026-05-01 10:00 JST
permalink: https://...
```

### コメントテンプレート（内容を分離する場合）

`notes` フィールドのみを送信する。

```markdown
<追加内容>

（Slack スレッド返信より: 2026-05-01 10:30 JST）
```

---

## データマッピング（Slack → Redmine）

| Redmine フィールド | 内容 | 備考 |
|------------------|------|------|
| `subject` | Claude が生成したタイトル（ユーザーが確認・編集可能） | 最大 255 文字、日本語 |
| `description` | スレッド本文（上記テンプレート） | Markdown 形式 |
| `project_id` | 固定: `redmine-mcp` | |
| `status_id` | 固定: `1`（新規） | |

---

## コマンド引数の仕様

```
/slack-to-redmine [--days=N] [--since=YYYY-MM-DD] [--limit=N]
```

| 引数 | 説明 | 例 |
|------|------|----|
| `--days=N` | 過去 N 日間のメッセージを対象 | `--days=7` |
| `--since=YYYY-MM-DD` | 指定日以降のメッセージを対象 | `--since=2026-04-01` |
| `--limit=N` | 取得件数の上限（デフォルト: 20） | `--limit=10` |

`--days` と `--since` が両方指定された場合は両方の条件を AND で適用する。
