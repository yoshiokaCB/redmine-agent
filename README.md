# redmine-api

curl/Bash を使って Redmine REST API を直接操作するプロジェクト。

## セットアップ

```bash
cp .claude/settings.local.json.example .claude/settings.local.json
# .claude/settings.local.json を編集して各値を設定
```

`env` セクションに設定する変数：

| 変数 | 説明 |
|---|---|
| `REDMINE_URL` | Redmine の URL |
| `REDMINE_API_KEY` | Redmine の API キー |
| `REDMINE_DEFAULT_PROJECT` | チケット作成時のデフォルトプロジェクト |
| `SLACK_USER_TOKEN` | Slack User Token（`xoxp-` で始まる） |
| `SLACK_USER_ID` | Slack のユーザー ID（`U` で始まる） |

> `settings.local.json` は `.gitignore` に含まれており、リポジトリにはコミットされません。

Slack 連携を使う場合は、Slack アプリに以下の User Token Scopes が必要です（パブリックチャンネルのみ対応）：
`search:read` / `channels:history` / `channels:read` / `users:read`

## 使い方

Claude Code をこのディレクトリで起動するとスラッシュコマンドが使えます。

```bash
claude
```

| コマンド | 説明 |
|---|---|
| `/search <キーワード>` | チケットを検索する |
| `/slack-to-redmine [--days=N] [--since=YYYY-MM-DD] [--limit=N]` | Slack スレッドを Redmine チケットに登録する |

### `/slack-to-redmine` の引数

| 引数 | 説明 | 例 |
|---|---|---|
| `--days=N` | 過去 N 日間のメッセージを対象 | `--days=7` |
| `--since=YYYY-MM-DD` | 指定日以降のメッセージを対象 | `--since=2026-04-01` |
| `--limit=N` | 取得件数の上限（デフォルト: 20） | `--limit=10` |

## ドキュメント

- [開発ガイド](docs/development.md) — コマンド・エージェントの追加方法
- [Slack → Redmine 設計書](docs/slack-to-redmine.md) — Slack 連携機能の設計詳細
