# Help Me SSD

**どのゲーム・ソフトが SSD を圧迫しているかを数秒で把握し、その場で整理できる Windows 向けアプリです。**

[日本語](#日本語) · [English](#english)

<p align="center">
  <a href="https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi"><img src="images/download-button.svg" width="420" alt="ダウンロード / Download (Windows 10 / 11)"></a>
</p>

### ⬇ [Help Me SSD をダウンロード（HelpMeSSD-win-Setup.msi）/ Download](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi)

クリックすると最新版のインストーラーがすぐにダウンロードされます。選ぶファイルはこれ 1 つだけです。 / This link downloads the latest installer directly. It is the only file you need.

> [!IMPORTANT]
> **初回起動時に「Windows によって PC が保護されました」と表示されます**
>
> Help Me SSD はまだコード署名（有料の電子証明書）をしていないため、Windows の SmartScreen がいったん起動を止めます。ウイルスが見つかったという意味ではありません。
>
> 1. 青い画面の「**詳細情報**」をクリック
> 2. 表示された「**実行**」をクリック
>
> 配布はこのページの Releases だけです。ほかのサイトで配られているものは実行しないでください。

> [!IMPORTANT]
> **Windows will show "Windows protected your PC" the first time you run it**
>
> The app is not code-signed yet (signing needs a paid certificate), so Windows SmartScreen stops it once. This does not mean a virus was found. Click "**More info**", then "**Run anyway**". Only download the app from this page.

<p align="center">
  <img src="images/ranking.jpg" width="640" alt="ゲーム・ソフトの容量ランキング / Games ranked by size">
</p>

<table>
  <tr>
    <td width="50%"><img src="images/planner.jpg" alt="新作を入れるには？ / Make room for a new game"></td>
    <td width="50%"><img src="images/move.jpg" alt="別のドライブへ移動 / Move to another drive"></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/compress.jpg" alt="消さずに圧縮 / Compress without deleting"></td>
    <td width="50%"><img src="images/guide.jpg" alt="画面上のチュートリアル / On-screen tutorial"></td>
  </tr>
</table>

---

## 日本語

### できること

- **数秒でドライブ全体を集計** … NTFS の MFT（マスターファイルテーブル）を直接読むので、Windows 標準の画面より大幅に速く、正確なフォルダーサイズがわかります（高速スキャンには管理者権限を使うため、初回に UAC の確認が出ます。許可しなくても通常の方法で集計できます）。
- **ゲーム・ソフトを自動で見つける** … Steam / Epic Games / Xbox (PC Game Pass) / Battle.net / EA app / Ubisoft Connect / GOG と、Windows に登録されたソフトを検出。独自ランチャーのゲームも、フォルダーの中身から見つけます。
- **実際に使っている容量で並べる** … 申告値ではなく実測のサイズで、容量の大きい順に表示します。Steam のワークショップやシェーダーキャッシュも合算します。
- **片付け候補順・遊んでいない順に並べ替え** … 最後に起動した日を推定し、「大きくて使っていない」ものを見つけやすくします。
- **新作を入れるには？** … 入れたいゲームの容量（Steam ストアから調べることもできます）から、何を片付ければ入るかを提案します。
- **その場で整理** … アンインストール、別ドライブへの移動、Steam の削除残りフォルダーの掃除ができます。
- **消さずに小さく（透過圧縮）** … Windows の透過圧縮で、ゲームをそのまま起動できる形で小さくします。いつでも元に戻せます。アンチチートを使うゲームは対象外です。
- **掃除** … シェーダーキャッシュ、ログ、クラッシュダンプなど、消しても再作成されるファイルをまとめて削除します。
- **フォルダー / 大きいファイルの一覧**、**ダークモード**、**日本語 / English**、**自動更新**

### インストール方法

1. ページ上部の「**ダウンロード**」ボタンを押します（最新版の **`HelpMeSSD-win-Setup.msi`** がそのままダウンロードされます）。
2. ダウンロードしたファイルを実行します。
3. 「**Windows によって PC が保護されました**」と表示されたら、「**詳細情報**」→「**実行**」を選びます。
   （まだコード署名をしていないために表示される警告です。ページ上部の説明もご覧ください）
4. セットアップの画面で、インストール先・アンインストール方法・利用条件を確認して進めます（ほかのソフトや広告は入りません）。
5. インストールが終わったら、スタート メニューかデスクトップの「Help Me SSD」から起動します。アプリは通常の権限で動きます。高速スキャンや、管理者権限が要る場所の削除・移動をするときだけ、ユーザー アカウント制御（UAC）の確認が出ます。

確認画面なしですぐ入れたい場合は [`HelpMeSSD-win-Setup.exe`](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.exe) も使えます（入る場所と自動更新は同じです）。
インストールせずに使いたい場合は [`HelpMeSSD-win-Portable.zip`](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Portable.zip) を展開して `HelpMeSSD.exe` を実行します（この場合、自動更新は使えません）。

### アップデート

インストーラー版は、起動時に新しいバージョンを自動で確認します。新しいバージョンがあるとお知らせ欄に「更新して再起動」が表示されます（設定でオフにできます）。

### アンインストール

Windows の「設定」→「アプリ」→「インストールされているアプリ」で「Help Me SSD」を選んでアンインストールします。

### 動作環境

- Windows 10 (バージョン 1809) 以降 / Windows 11（64 ビット）
- .NET のインストールは不要（アプリに同梱しています）
- 管理者権限: 必要なときだけ使います（ドライブの高速スキャン、Program Files の中の削除・移動・圧縮など）

### 安全について

- 削除や移動の前には必ず確認画面が出ます（既定のボタンは「キャンセル」）。
- 削除はごみ箱への移動か、各ランチャー・ソフト自身のアンインストーラーで行います。
- 別ドライブへの移動は「コピー → 中身の照合 → 元を削除」の順で行い、失敗したら元に戻します。
- Windows やドライブのルートなど、重要なフォルダーは削除・移動できないようにしています。
- 利用状況やファイルの情報を集めたり送ったりはしません。インターネットに接続するのは、更新の確認（このリポジトリの Releases）、「新作を入れるには？」で「Steam で調べる」を使ったとき（入力したゲーム名を Steam ストアに送って容量を調べます）、設定で「今すぐ回線速度を測る」を押したとき（Cloudflare の速度測定用サーバーから最大 100 MB ほどダウンロードします。送る情報はありません）だけです。

### ファイルの場所

| 内容 | 場所 |
| --- | --- |
| アプリ本体 | `%LocalAppData%\HelpMeSSD` |
| 設定 | `%AppData%\HelpMeSSD\settings.json` |
| ログ | `%LocalAppData%\HelpMeSSD\logs`（設定画面の「ログのフォルダーを開く」からも開けます） |

### リリースのファイルについて

Releases のページから直接ダウンロードする場合は、「Assets」の中の `HelpMeSSD-win-Setup.msi` を選んでください。ほかのファイルは自動更新用なので、ダウンロードする必要はありません。

| ファイル | 説明 |
| --- | --- |
| `HelpMeSSD-win-Setup.msi` | インストーラー（**通常はこれをダウンロード**）。確認画面つき |
| `HelpMeSSD-win-Setup.exe` | 確認画面なしですぐ入るインストーラー（入る場所・自動更新は同じ） |
| `HelpMeSSD-win-Portable.zip` | インストール不要版（自動更新なし） |
| `*.nupkg` / `RELEASES` / `releases.win.json` | 自動更新用のファイル（ダウンロード不要） |

### 利用条件・免責

無料で使えます。再配布・改変版の配布はご遠慮ください。本アプリは無保証で提供され、利用によって生じた損害（データの消失、ゲームが起動しなくなる、再ダウンロードの手間など）について作者は責任を負いません。大切なデータは事前にバックアップしてください。詳しくは [LICENSE.md](LICENSE.md)、同梱しているオープンソース ソフトウェアは [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) をご覧ください。

本アプリは、Valve（Steam）、Epic Games、Microsoft などのゲーム会社・ランチャー提供元とは関係ありません。

### 不具合の報告・要望

[Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues) からお知らせください。不具合の場合は、Windows のバージョンと、ログのフォルダーにあるファイルを添えていただけると調査がスムーズです。

- 報告の書き方: [CONTRIBUTING.md](CONTRIBUTING.md)
- セキュリティの問題（脆弱性）は公開の Issue ではなく [SECURITY.md](SECURITY.md) の方法で報告してください。
- [行動規範](CODE_OF_CONDUCT.md)（[日本語訳](docs/CODE_OF_CONDUCT.ja.md)）

---

## English

**Help Me SSD** shows which games and apps are filling up your SSD in seconds, and lets you clean them up right away.

### Features

- **Scans a whole drive in seconds** by reading the NTFS Master File Table directly, with accurate folder sizes (fast scan uses administrator rights, so Windows asks once via UAC; without it, the app falls back to a normal scan).
- **Finds your games and apps automatically**: Steam, Epic Games, Xbox (PC Game Pass), Battle.net, EA app, Ubisoft Connect, GOG and apps registered in Windows. Games with their own launchers are found from their folder contents.
- **Sorts by real on-disk size**, including Steam Workshop content and shader caches.
- **Sort by cleanup candidates or by last played**, so you can free the most space first.
- **Make room for a new game**: enter the size (or look it up on the Steam Store) and get suggestions for what to remove.
- **Clean up in place**: uninstall, move a game to another drive, and remove leftover Steam folders.
- **Shrink without deleting**: Windows transparent compression keeps games playable and can be undone anytime. Games with anti-cheat are skipped.
- **Cleanup**: remove shader caches, logs, crash dumps and other files that are recreated when needed.
- Folder browser, large-file gallery, dark mode, Japanese / English UI, and automatic updates.

### Install

1. Click the "**Download**" button at the top of this page (it downloads the latest **`HelpMeSSD-win-Setup.msi`** directly).
2. Run it.
3. If you see "**Windows protected your PC**", click "**More info**" → "**Run anyway**". (The app is not code-signed yet.)
4. The setup screens show where the app is installed, how to uninstall it, and the terms of use. No other software or ads are installed.
5. Start Help Me SSD from the Start menu or the desktop shortcut. It runs with normal rights. It asks via User Account Control only for fast scans and for changes that need administrator rights.

For a version without installation, extract [`HelpMeSSD-win-Portable.zip`](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Portable.zip) and run `HelpMeSSD.exe` (no automatic updates).

### Updates and uninstall

The installed version checks for updates at startup (can be turned off in Settings) and offers "Update and restart" when a new version is available. To uninstall, go to **Settings → Apps → Installed apps** in Windows and remove "Help Me SSD".

### Requirements

- Windows 10 version 1809 or later / Windows 11 (64-bit)
- No separate .NET installation needed
- Administrator rights only when needed (fast drive scanning, deleting / moving / compressing inside Program Files, etc.)

### Safety

Every delete or move asks for confirmation first (Cancel is the default). Deletions go to the Recycle Bin or are handed to each launcher's own uninstaller. Moves copy, verify, then delete the original, and roll back on failure. System folders and drive roots are protected. The app does not collect usage data. It connects to the internet only to check this repository's Releases for updates, when you use "Look up on Steam" (the game name you typed is sent to the Steam Store to get its size), and when you press "Measure line speed now" in Settings (up to about 100 MB of test data is downloaded from Cloudflare's speed test server; nothing is sent).

### Terms and disclaimer

Free to use; please do not redistribute or distribute modified versions. The app is provided "as is" without warranty, and the author is not liable for any damage, such as lost data, games that no longer start, or re-downloads. Back up important data first. See [LICENSE.md](LICENSE.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Not affiliated with Valve (Steam), Epic Games, Microsoft or any other game company or launcher.

### Feedback

Please report bugs and requests in [Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues). For bugs, your Windows version and the files in the log folder (`%LocalAppData%\HelpMeSSD\logs`) help a lot. See [CONTRIBUTING.md](CONTRIBUTING.md) for details. Report security vulnerabilities privately as described in [SECURITY.md](SECURITY.md), not in public issues. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).
