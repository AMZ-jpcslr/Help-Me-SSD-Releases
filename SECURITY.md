# セキュリティポリシー / Security Policy

[日本語](#日本語) · [English](#english)

## 日本語

### サポートしているバージョン

セキュリティ修正は **最新版のみ** に行います。インストーラー版は起動時に自動で更新を確認するので、最新版に更新してからお使いください。

| バージョン | サポート |
| --- | --- |
| 最新版（[Releases の Latest](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest)） | ✅ |
| それより前 | ❌ |

### 脆弱性の報告方法

脆弱性は **公開の Issue に書かないでください**。悪用される前に修正するため、非公開で報告をお願いします。

1. このリポジトリの [Security タブ](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/security) を開きます。
2. 「**Report a vulnerability**」から、内容を非公開で送ってください。

報告には次の内容を含めてください。

- 影響を受けるバージョン
- 問題の内容と、想定される影響（例: 管理者権限の悪用、意図しないファイルの削除）
- 再現手順（可能であれば）

### 対応の流れ

- 受け取ったことを、なるべく 1 週間以内にお知らせします。
- 問題を確認したら修正版を公開し、Release ノートでお知らせします。報告者のお名前は、ご希望があれば記載します。
- 個人で開発しているため、時間がかかる場合があります。

### 特に関心のある範囲

Help Me SSD は、必要なときだけ管理者権限（UAC）で動作する補助処理を使い、ファイルの削除・移動・圧縮を行います。権限の昇格、意図しない場所のファイル操作、自動更新の改ざんに関わる問題は優先して対応します。

### 偽の配布物について

Help Me SSD の配布は、このリポジトリの [Releases](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases) だけです。ほかのサイトで配布されているものを見つけた場合も、お知らせいただけると助かります。

## English

### Supported versions

Security fixes are made for the **latest release only**. The installed version checks for updates at startup, so please update before reporting.

| Version | Supported |
| --- | --- |
| Latest ([Releases → Latest](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest)) | ✅ |
| Older | ❌ |

### Reporting a vulnerability

**Please do not report vulnerabilities in public issues.**

1. Open this repository's [Security tab](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/security).
2. Click "**Report a vulnerability**" to send a private report.

Please include the affected version, a description and the possible impact (for example, misuse of administrator rights or deleting unintended files), and steps to reproduce if possible.

### What to expect

- I aim to acknowledge reports within a week.
- Once confirmed, a fixed version is released and mentioned in the release notes. You can be credited if you wish.
- This is a one-person project, so fixes may take some time.

### Areas of particular interest

Help Me SSD uses an elevated helper (via UAC, only when needed) to delete, move and compress files. Issues involving privilege escalation, file operations outside the intended location, or tampering with automatic updates are handled with priority.

### Fake downloads

Help Me SSD is distributed only through this repository's [Releases](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases). If you find it offered anywhere else, please let me know.
