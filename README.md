# Help Me SSD

**どのゲーム・ソフトが SSD を圧迫しているかを数秒で把握し、その場で整理できる Windows 向けアプリです。**

[日本語](#日本語) · [English](#english)

### ⬇ [最新版をダウンロード / Download the latest version](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest)

---

## 日本語

### できること

- **数秒でドライブ全体を集計** … NTFS の MFT（マスターファイルテーブル）を直接読むので、Windows 標準の画面より大幅に速く、正確なフォルダーサイズがわかります。
- **ゲーム・ソフトを自動で見つける** … Steam / Epic Games / Xbox (PC Game Pass) / Battle.net / EA app / Ubisoft Connect / GOG と、Windows に登録されたソフトを検出。独自ランチャーのゲームも、フォルダーの中身から見つけます。
- **実際に使っている容量で並べる** … 申告値ではなく実測のサイズで、容量の大きい順に表示します。Steam のワークショップやシェーダーキャッシュも合算します。
- **しばらく遊んでいないゲームがわかる** … 最後に起動した日を推定し、「大きくて使っていない」ものを優先して表示します。
- **その場で整理** … アンインストール、別ドライブへの移動、Steam の削除残りフォルダーの掃除ができます。
- **フォルダー / 大きいファイルの一覧**、**ダークモード**、**日本語 / English**、**自動更新**

### インストール方法

1. [Releases](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest) の「Assets」から **`HelpMeSSD-win-Setup.exe`** をダウンロードします。
2. ダウンロードしたファイルを実行します。
3. 「**Windows によって PC が保護されました**」と表示されたら、「**詳細情報**」→「**実行**」を選びます。
   （まだコード署名をしていないために表示される警告です）
4. インストールが終わると Help Me SSD が起動します。ユーザー アカウント制御（UAC）の確認が出たら「**はい**」を選んでください。

インストールせずに使いたい場合は `HelpMeSSD-win-Portable.zip` を展開して `HelpMeSSD.exe` を実行します（この場合、自動更新は使えません）。

### アップデート

インストーラー版は、起動時に新しいバージョンを自動で確認します。新しいバージョンがあるとお知らせ欄に「更新して再起動」が表示されます（設定でオフにできます）。

### アンインストール

Windows の「設定」→「アプリ」→「インストールされているアプリ」で「Help Me SSD」を選んでアンインストールします。

### 動作環境

- Windows 10 (バージョン 1809) 以降 / Windows 11（64 ビット）
- .NET のインストールは不要（アプリに同梱しています）
- 管理者権限: ドライブの高速スキャンと、一部のソフトのアンインストールに使います

### 安全について

- 削除や移動の前には必ず確認画面が出ます（既定のボタンは「キャンセル」）。
- 削除はごみ箱への移動か、各ランチャー・ソフト自身のアンインストーラーで行います。
- 別ドライブへの移動は「コピー → 中身の照合 → 元を削除」の順で行い、失敗したら元に戻します。
- Windows やドライブのルートなど、重要なフォルダーは削除・移動できないようにしています。
- アプリがインターネットに接続するのは、更新の確認（このリポジトリの Releases）のときだけです。

### ファイルの場所

| 内容 | 場所 |
| --- | --- |
| アプリ本体 | `%LocalAppData%\HelpMeSSD` |
| 設定 | `%AppData%\HelpMeSSD\settings.json` |
| ログ | `%LocalAppData%\HelpMeSSD\logs`（設定画面の「ログのフォルダーを開く」からも開けます） |

### リリースのファイルについて

| ファイル | 説明 |
| --- | --- |
| `HelpMeSSD-win-Setup.exe` | インストーラー（**通常はこれをダウンロード**） |
| `HelpMeSSD-win-Portable.zip` | インストール不要版（自動更新なし） |
| `*.nupkg` / `RELEASES` / `releases.win.json` | 自動更新用のファイル（ダウンロード不要） |

### 不具合の報告・要望

[Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues) からお知らせください。不具合の場合は、Windows のバージョンと、ログのフォルダーにあるファイルを添えていただけると調査がスムーズです。

---

## English

**Help Me SSD** shows which games and apps are filling up your SSD in seconds, and lets you clean them up right away.

### Features

- **Scans a whole drive in seconds** by reading the NTFS Master File Table directly, with accurate folder sizes.
- **Finds your games and apps automatically**: Steam, Epic Games, Xbox (PC Game Pass), Battle.net, EA app, Ubisoft Connect, GOG and apps registered in Windows. Games with their own launchers are found from their folder contents.
- **Sorts by real on-disk size**, including Steam Workshop content and shader caches.
- **Shows what you have not played for a while**, so you can free the most space first.
- **Clean up in place**: uninstall, move a game to another drive, and remove leftover Steam folders.
- Folder browser, large-file gallery, dark mode, Japanese / English UI, and automatic updates.

### Install

1. Download **`HelpMeSSD-win-Setup.exe`** from the "Assets" section of the [latest release](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest).
2. Run it.
3. If you see "**Windows protected your PC**", click "**More info**" → "**Run anyway**". (The app is not code-signed yet.)
4. Help Me SSD starts after installation. Choose "**Yes**" on the User Account Control prompt.

For a version without installation, extract `HelpMeSSD-win-Portable.zip` and run `HelpMeSSD.exe` (no automatic updates).

### Updates and uninstall

The installed version checks for updates at startup (can be turned off in Settings) and offers "Update and restart" when a new version is available. To uninstall, go to **Settings → Apps → Installed apps** in Windows and remove "Help Me SSD".

### Requirements

- Windows 10 version 1809 or later / Windows 11 (64-bit)
- No separate .NET installation needed
- Administrator rights, used for fast drive scanning and for uninstalling some apps

### Safety

Every delete or move asks for confirmation first (Cancel is the default). Deletions go to the Recycle Bin or are handed to each launcher's own uninstaller. Moves copy, verify, then delete the original, and roll back on failure. System folders and drive roots are protected. The app only connects to the internet to check this repository's Releases for updates.

### Feedback

Please report bugs and requests in [Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues). For bugs, your Windows version and the files in the log folder (`%LocalAppData%\HelpMeSSD\logs`) help a lot.
