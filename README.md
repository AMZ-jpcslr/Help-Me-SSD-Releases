# Help Me SSD

[English](#english) · [v0.9.0 の新機能](#v090-の新機能) · [インストール](#インストール) · [更新履歴](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases)

**次のゲーム、今の空き容量で入る？**

Help Me SSD は、Steam や Epic Games などのゲームをまとめて容量順に表示する無料の Windows アプリです。新作のインストールや Steam の更新に **あと何 GB 必要か**、**どのゲームを移せば足りるか** がわかります。

<p align="center">
  <a href="https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi"><img src="images/download-button.svg" width="420" alt="無料ダウンロード / Download for Windows 10 and 11 (x64, MSI)"></a><br>
  <a href="https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi"><strong>Windows 10 / 11（x64）用の最新版をダウンロード</strong></a> · <a href="#インストール">初回起動時の警告について（未署名）</a>
</p>

![容量順に並んだゲーム、前回からの空き容量の変化、最近遊んだゲームと「プレイ」ボタン](images/home-v090.png)

*画面はサンプルデータを使った表示例です。 / Screenshots use sample data.*

## 新作を入れる前に、空き容量を見積もる

たとえば、**100 GB の新作を入れたいのに、空きは 60 GB**。そんなときは、次の手順で整理の候補を探せます。

1. ゲームの一覧が表示されたら、**「ツール」→「新作を入れるには？」** で必要な容量を入力します。わからなければ Steam ストアで検索できます。
2. **インストール先のドライブを選びます。** 不足分と、移動やアンインストールの候補が表示されます。最近遊んだゲームは自動選択されません。
3. **移動だけで空きが足りるか**を確認します。候補を見るだけでゲームが移動・削除されることはありません。

<details>
<summary>片付けプラン・ドライブ移動・圧縮の画面を見る</summary>

<table>
  <tr>
    <td width="50%"><img src="images/planner.jpg" alt="新作のために空きを作るプラン"></td>
    <td width="50%"><img src="images/move.jpg" alt="別のドライブにゲームを移動する画面"></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/compress.jpg" alt="ゲームを圧縮する前の確認画面"></td>
    <td width="50%"><img src="images/guide.jpg" alt="操作ガイド"></td>
  </tr>
</table>

</details>

## v0.9.0 の新機能

### 空き容量が減ったとき、何が変わった？

ホームの **「前回からの変化」** を開くと、ドライブごとの空きの増減と、直近 2 回の計測でサイズが変わったゲームを最大 5 本確認できます。初回は比較の基準を記録します。

次回からは起動直後に前回の一覧が表示されます。容量を測り直すには **F5** を押します。

### 最近遊んだゲームをもう一度プレイ

**「最近遊んだゲーム」** から 1 本選んで **「▶ プレイ」** を押すと、対応するランチャーや Windows を通じて起動できます。

### Steam の更新に空きは足りる？

**「ツール」→「Steam 更新センター」** で、更新待ちのゲームとドライブごとの不足分を確認できます。下の例では C ドライブに **20.01 GB** 足りません。そこで、125 日間遊んでいない **25.94 GB** のゲームが整理候補に挙がっています。

<p align="center">
  <img src="images/steam-updates-v090.png" width="753" alt="Steam 更新センター。C ドライブの不足分と整理候補を同じ画面で確認できます">
</p>

- **「空き容量を確保する」** で、更新対象のゲームを除いた片付けプランを開けます。
- 空き容量の判定にはダウンロードと展開の残量に加え、2 GB の余裕を見込みます。時間の目安はダウンロード分のみです。
- **「お気に入り通知」** でゲームを選び、**「設定」→「全般」→「空き容量の通知」** をオンにすると、常駐中にそのゲームの更新待ちをお知らせします。

### 1 GB あたり、いちばん長く遊んだゲームは？

4 GB のゲームを 20 時間遊んだら、1 GB あたり **5 時間**。**「ゲーム・ソフト」→「シェア画像」** で、容量順のほかに Steam のプレイ時間を容量で割ったランキングを作れます。

<p align="center">
  <img src="images/playtime-v090.png" width="720" alt="Steam のゲームを 1 GB あたりのプレイ時間で並べた TOP 5 の画像例">
</p>

上位 3 件・5 件・10 件から選び、PNG に保存するか、クリップボードにコピーできます。**「名前と画像を隠す」** を選ぶと、タイトルとカバーを伏せたまま、容量やプレイ時間を共有できます。アプリから自動で投稿されることはありません。

[v0.9.0 のリリースノート](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/tag/v0.9.0)

## 対応ゲームと整理機能

- **ランチャーをまたいで一覧表示**　Steam、Epic Games、Xbox（PC Game Pass）、Battle.net、EA app、Ubisoft Connect、GOG、独自ランチャーのゲームや Windows の登録アプリを検出します。「▶ プレイ」は Steam、Epic Games、Xbox の対応タイトルで使えます。
- **実際に使う容量を確認**　Steam ワークショップのコンテンツやシェーダーキャッシュも含めて計測します。容量順のほか、片付け候補順や遊んでいない順に並べ替えられます。フォルダーや大きいファイルも探せます。
- **ゲームを残して整理**　別ドライブへの移動や、元に戻せる Windows の透過圧縮に対応しています。アンチチートを使用するゲームは圧縮対象から外れます。
- **不要なものを整理**　アンインストール、Steam の削除後に残ったフォルダー、キャッシュ、ログ、クラッシュダンプの掃除ができます。

## インストール

**Windows 10 バージョン 1809 以降 / Windows 11（x64）** に対応しています。.NET は同梱しています。画面は日本語と英語に切り替えられます。

1. [最新版の HelpMeSSD-win-Setup.msi](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi) をダウンロードします。通常はこの 1 ファイルだけで十分です。
2. MSI を開き、インストール先と利用条件を確認してセットアップを進めます。
3. スタートメニューまたはデスクトップから **Help Me SSD** を起動します。高速スキャンに必要な管理者権限を許可しなくても、通常の方法で計測できます。

> [!IMPORTANT]
> **Windows の警告が表示されたら**
>
> 現在の配布版にはコード署名がないため、SmartScreen が「Windows によって PC が保護されました」と表示する場合があります。ダウンロード元が[公式の Releases](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases) であることを確認してください。入手元やファイルに不安がある場合は実行を中止してください。

<details>
<summary>EXE 版・ポータブル版・更新・アンインストール</summary>

- [Setup.exe](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.exe) はセットアップの確認画面を省略します。インストール先と更新方法は MSI 版と同じです。
- [Portable.zip](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Portable.zip) はインストール不要です。すべて展開し、展開先の直下にある **`Help Me SSD.exe`** を開きます。
- インストーラー版は起動時に更新を確認します。お知らせから **「更新して再起動」** を選ぶと更新できます。自動確認は設定でオフにできます。`*.nupkg`、`RELEASES`、`releases.win.json` は更新用なので手動で取得する必要はありません。
- アンインストールするには Windows の **「設定」→「アプリ」** で Help Me SSD を選びます。

</details>

## 安全性とプライバシー

- 移動や削除の前に確認画面が表示されます。別ドライブへの移動では、コピーした内容を照合してから元のデータを削除します。大切なデータは事前にバックアップしてください。
- 通常の操作は標準権限で行えます。NTFS の高速スキャンや保護された場所の操作では、管理者権限を求められる場合があります。
- ファイルの一覧やゲームの情報を開発者に送信しません。Steam 更新センターはこの PC にある Steam の記録を読み取ります。
- v0.10.0 から、利用者数の集計のためにランダムな ID とアプリの版だけを 1 日 1 回、開発者のサーバーに送ります。ID そのものや IP アドレスは保存しません。設定 › 全般 の **「利用者数の集計に参加する」** でオフにできます（オフでも、人数を表示するための取得は行います）。
- 「応援・ご意見」からご意見を送ったときは、書いた本文・任意の返信先・アプリと Windows の版・表示言語を開発者のサーバーに送ります。
- アプリの更新確認と取得には GitHub を使用します。Steam ストアで容量を調べるときは入力したゲーム名を Steam に送信します。設定から回線速度の測定を実行すると、Cloudflare から最大約 100 MB のテストデータを取得します。

<details>
<summary>初回の計測とデータの保存先</summary>

自動計測が有効な場合、初回と前回の計測から 24 時間以上経った起動時に容量を測ります。Windows が全画面表示やプレゼンテーションを検出している間は自動計測を延期します。計測前の新しいゲームなどは、申告サイズまたは「不明」と表示されることがあります。

| 内容 | 保存先 |
| --- | --- |
| インストールしたアプリ | `%LocalAppData%\HelpMeSSD` |
| 設定 | `%AppData%\HelpMeSSD\settings.json` |
| ログ | `%LocalAppData%\HelpMeSSD\logs` |

</details>

## 不具合の報告・要望

[書き方の案内](CONTRIBUTING.md)を確認し、[Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues) でお知らせください。不具合の報告には Windows とアプリのバージョン、再現手順を添えてください。ログや画像を公開する前に、ユーザー名や個人情報を伏せてください。セキュリティ上の問題は公開せず、[SECURITY.md](SECURITY.md) の手順でご報告ください。

[行動規範](CODE_OF_CONDUCT.md)（[日本語訳](docs/CODE_OF_CONDUCT.ja.md)）

### 利用条件・免責

無料で使えます。再配布・改変版の配布はご遠慮ください。本アプリは無保証で提供され、利用によって生じた損害（データの消失、ゲームが起動しなくなる、再ダウンロードの手間など）について作者は責任を負いません。大切なデータは事前にバックアップしてください。詳しくは [LICENSE.md](LICENSE.md)、同梱しているオープンソース ソフトウェアは [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) をご覧ください。

本アプリは、Valve（Steam）、Epic Games、Microsoft などのゲーム会社・ランチャー提供元とは関係ありません。

---

## English

**Will your next game fit?** Help Me SSD is a free Windows app for PC gamers. See which games take up the most space across launchers and find out what you could move to another drive before uninstalling anything.

**[Download for Windows 10 / 11 (x64, MSI)](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi)** · [Installation and SmartScreen](#install) · [Release notes](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases)

### Make room for a new game

Have 60 GB free and want to install a 100 GB game? Open **Tools → Make room for a new game**. Enter the size or look it up on the Steam Store, then pick a drive. The planner shows the shortfall and suggests games to move or uninstall. It leaves recently played games out of the automatic selection. You can compare options without changing any files.

### What's new in v0.9.0

- **See what changed.** The [home screen](images/home-v090.png) restores your previous list at startup. Open **Since last check** to compare free space by drive and see up to five games that changed size between scans. The first scan sets a baseline. Press **F5** for fresh measurements.
- **Jump back into a game.** Select a title under **Recently played** and click **Play**. Supported Steam, Epic Games and Xbox titles open through their launcher or Windows.
- **Check whether Steam updates will fit.** Open **Tools → Steam update center** to see [pending updates by drive](images/steam-updates-v090.png). Space estimates include downloads, unpacking and a 2 GB buffer. Time estimates cover downloads only. **Free up space** suggests other games to move or remove, excluding those awaiting updates.
- **Get alerts for favorites.** Choose games under **Favorite alerts** and enable **Settings → General → Low-space alerts**. The tray app will notify you when it finds pending updates for those games.
- **Find out which games give you the most playtime per GB.** Open **Games & apps → Share image**. Rank your top 3, 5 or 10 by size or [Steam playtime per GB](images/playtime-v090.png). Save a PNG or copy it to the clipboard. **Hide names and artwork** keeps the numbers visible. Nothing is posted automatically.

### Games and cleanup

Help Me SSD detects games from Steam, Epic Games, Xbox (PC Game Pass), Battle.net, EA app, Ubisoft Connect, GOG and some standalone launchers, plus apps registered in Windows.

- Sort by measured size, cleanup priority or estimated last use. Measurements include Steam Workshop content and shader caches.
- Move games to another drive or try reversible Windows compression on eligible titles. Games with anti-cheat are excluded from compression.
- Browse large files and folders, uninstall apps, and clean up leftover Steam folders, caches, logs and crash dumps.

### Install

Windows 10 version 1809 or later, or Windows 11 (x64). The app includes .NET and supports English and Japanese.

1. Download [HelpMeSSD-win-Setup.msi](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi). This is the only file you need for the standard installation.
2. Open the installer, review the location and terms, and follow the prompts.
3. Open **Help Me SSD** from the Start menu or desktop. You can use a regular scan without granting administrator rights.

> [!IMPORTANT]
> The current release is unsigned. If SmartScreen displays **Windows protected your PC**, check that you downloaded the file from the [official releases page](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases). If you are unsure about the file or its source, close the installer.

<details>
<summary>Other downloads, updates and removal</summary>

- [Setup.exe](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.exe) skips the setup wizard and uses the same install location and update settings as the MSI.
- For the [portable ZIP](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Portable.zip), extract the entire archive and run **`Help Me SSD.exe`** in the top-level folder.
- The installed app checks for updates at startup. Choose **Update and restart** to install an update. You can turn off automatic checks in Settings. The app handles `*.nupkg`, `RELEASES` and `releases.win.json` for you.
- To uninstall, select Help Me SSD under **Settings → Apps** in Windows.

</details>

### Safety and privacy

- The app asks before moving or deleting files. When moving a game, it copies and verifies the data before deleting the original. Back up important files first.
- Fast NTFS scans and changes in protected locations may require administrator rights. With automatic scanning enabled, the app measures sizes on first use and at startup after 24 hours have elapsed since the last measurement. It defers automatic scans when Windows reports a full-screen app or presentation.
- The app does not send file lists or information about your games to the developer. The Steam update center reads local Steam records.
- Starting with v0.10.0, to count users, the app sends only a random ID and the app version to the developer's server once a day. Neither the ID itself nor your IP address is stored. Turn it off with **"Include this PC in the user count"** in Settings › General (the count is still fetched for display).
- When you send feedback from "Support & feedback", your message, optional reply address, app and Windows versions and display language are sent to the developer's server.
- The app contacts GitHub for updates, sends your search term to Steam when you look up a game, and downloads up to about 100 MB from Cloudflare when you start a speed test.

### Feedback

See [CONTRIBUTING.md](CONTRIBUTING.md) and use [Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues) for bugs and requests. Include your Windows version, app version and steps to reproduce. Remove personal information from screenshots and logs before sharing. Logs are in `%LocalAppData%\HelpMeSSD\logs`. Report security issues privately via [SECURITY.md](SECURITY.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

### Terms and disclaimer

Free to use. Please do not redistribute the app or modified versions. The app is provided “as is” without warranty. The author is not liable for damage, including lost data, games that no longer start or the need to download them again. Back up important data first. See [LICENSE.md](LICENSE.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Help Me SSD is independent of Valve (Steam), Epic Games, Microsoft and other game or launcher providers.
