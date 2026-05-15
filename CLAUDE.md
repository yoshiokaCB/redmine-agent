# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## プロジェクト概要

Far End Technologies 社内の Redmine を REST API 経由で操作・管理するプロジェクト。
curl/Bash を使って Redmine API を直接呼び出す。

## 環境変数

`.claude/settings.local.json` の `env` セクションで管理する（`.claude/settings.local.json.example` を参照）。

Claude Code がこの `env` セクションを各 Bash ツール呼び出しに自動 inject するため、`source` は不要。

## API 呼び出し規則

具体的な curl の書き方は各スラッシュコマンドを参照すること。

### Bash 優先ルール

- Redmine の操作は**必ず `curl ...` の形式で Bash を使って実行**する。
- MCP ツールよりも Bash/curl を優先する。
- 複数コマンドを実行する場合は `&&` で繋げて**1つの Bash 呼び出し**にまとめる。
  ```bash
  curl -s -H "X-Redmine-API-Key: $REDMINE_API_KEY" "$REDMINE_URL/..." | jq .
  ```

## Redmine 操作ルール

### 基本方針
- `GET`（閲覧・検索）を優先し、`POST`/`PUT` はユーザーから**明示的な指示がある場合のみ**実行する。
- タイトルと説明は**日本語**で記述。`description` は Markdown 形式。
- 常に最小限の必要データのみ送信。

### ステータス ID
| ID | ステータス |
|----|-----------|
| 1  | 新規 |
| 2  | 進行中 |
| 3  | 解決 |
| 4  | フィードバック |
| 5  | 終了 |
| 6  | 却下 |

### Issue 作成
- `project_id`: ユーザーが明示した場合はその値を使う。明示されていない場合は `$REDMINE_DEFAULT_PROJECT`（環境変数）を使う。どちらも不明な場合はユーザーに確認する。
- `status_id`: 新規作成時は `1`（新規）
- `tracker_id` / `priority_id` / `assigned_to_id`: 明示されていない場合は省略

### Issue 更新
- 明示的な指示がないフィールドは**変更しない**。
- ファイルを元にした更新は元の内容を保持しつつ必要な変更のみ加える。

### コメント追加
- `notes` フィールドのみを含むリクエストを送信する。
  ```json
  {"issue": {"notes": "コメント内容"}}
  ```

### Issue 取得時の出力
- 取得フィールド: `id`, `subject`, `description`, `status`, `assigned_to`, `notes`
- `data/` ディレクトリに `subject名.md` として保存しエディタに表示する。
