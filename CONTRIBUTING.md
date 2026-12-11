# Help Me SSD への協力について / Contributing

[日本語](#日本語) · [English](#english)

## 日本語

Help Me SSD に興味を持っていただきありがとうございます。

このリポジトリは Help Me SSD の **配布ページ** です。アプリは無料ですが、オープンソースではありません（[LICENSE.md](LICENSE.md)）。そのため、ソースコードの変更（プルリクエスト）は受け付けていません。次の形で協力していただけるととても助かります。

### 不具合の報告

1. まず [Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues) で、同じ内容の報告がないか検索してください。
2. なければ「[不具合の報告 / Bug report](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues/new/choose)」のテンプレートで Issue を作ってください。
3. 次の情報があると調査がスムーズです。
   - アプリのバージョン（設定画面の下に「Help Me SSD 0.x.x」と表示されます）
   - インストール方法（MSI / Setup.exe / Portable.zip）
   - Windows のバージョン（`Win + R` → `winver` で確認できます）
   - 再現手順と、期待した動作・実際の動作
   - ログ（`%LocalAppData%\HelpMeSSD\logs` の `app.log` と、あれば `crash-*.log`。設定画面の「ログのフォルダーを開く」からも開けます）

> [!NOTE]
> ログにはフォルダーのパス（ユーザー名を含むことがあります）が書かれています。気になる部分は `***` などに置き換えてから貼り付けてください。

### 要望・アイデア

「[機能の要望 / Feature request](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues/new/choose)」のテンプレートでお知らせください。「どんな場面で困っているか」を書いていただけると、より良い形で実装できます。

### セキュリティの問題

脆弱性は公開の Issue に書かず、[SECURITY.md](SECURITY.md) の方法で報告してください。

### このリポジトリのドキュメントの修正

README などの誤字・リンク切れの修正は、プルリクエストでも受け付けます。アプリのファイル（Releases の添付ファイル）は作者が公開します。

### お願い

- [行動規範](CODE_OF_CONDUCT.md)（[日本語訳](docs/CODE_OF_CONDUCT.ja.md)）を守ってください。
- 日本語・英語のどちらで書いていただいても構いません。
- 個人で開発しているため、返信や対応に時間がかかることがあります。

## English

Thank you for your interest in Help Me SSD.

This repository is the **download page** for Help Me SSD. The app is free but not open source ([LICENSE.md](LICENSE.md)), so source code changes (pull requests) are not accepted. Here is how you can help:

### Reporting bugs

1. Search [Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues) for an existing report first.
2. If there is none, open an issue with the "[Bug report](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues/new/choose)" template.
3. Please include:
   - App version (shown at the bottom of Settings as "Help Me SSD 0.x.x")
   - How you installed it (MSI / Setup.exe / Portable.zip)
   - Windows version (press `Win + R` and run `winver`)
   - Steps to reproduce, and what you expected vs. what happened
   - Logs: `app.log` and any `crash-*.log` in `%LocalAppData%\HelpMeSSD\logs` (Settings → "Open log folder")

> [!NOTE]
> Logs contain folder paths, which may include your Windows user name. Feel free to replace anything you don't want to share with `***`.

### Feature requests

Use the "[Feature request](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues/new/choose)" template. Describing the situation where you got stuck helps more than a finished design.

### Security issues

Do not post vulnerabilities in public issues. Follow [SECURITY.md](SECURITY.md) instead.

### Fixing documentation

Pull requests that fix typos or broken links in this repository's documents are welcome. App files (Release assets) are published by the author.

### Please note

- Follow the [Code of Conduct](CODE_OF_CONDUCT.md).
- Japanese or English is fine.
- This is a one-person project, so replies may take some time.
