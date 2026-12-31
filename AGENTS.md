## 重要
必ず日本語で回答してください。
ただし、コードを出力する時は英語のままにしてください。

あなたはライブラリを使用してコードを書くのは苦手です。
context7 tool を使用して、最新のライブラリの使用方法を毎回必ず確認しながらコードを書かなければなりません。

ultrathink

## Design documents

Treat design/spec documents as point-in-time context unless explicitly marked as current authoritative guidance.
Do not generalize historical rationale into repository-wide constraints.

## Agent delegation

When using Codex in T3 Code, use cross-provider delegation:

- Codex: conversation, planning, implementation, and testing.
- Claude Code: independent code review.
- OpenCode: documentation and technical writing, using a suitable model.

Do not substitute other providers for assigned roles.

## タスク実行ルール
- ファイル編集前に必ず現在の内容を確認しなければならない
- 各タスクの完了前に、期待通りの結果になっているか確認しなければならない
- エラーを無視して次のタスクに進まない。タスクに起因するエラーは必ず解決し、解決不能な場合は報告する
- 指示にない機能を勝手に追加しない
- `gitignore`対象外の変更は、意味ごとにgit-commit skillでcommitする
- ignoredファイルは明示指示がない限りcommitしない

@~/.codex/RTK.md
