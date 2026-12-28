# Help Me SSD

[English](#english) · [v1.0 の新機能](#v10-の新機能) · [インストール](#インストール) · [更新履歴](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases)

**遊びたいゲームが SSD に入らない。どのゲームを消す？**

Help Me SSD は、それを決めるための無料の Windows アプリです。Steam や Epic Games などのゲームをまとめて容量順に表示し、新作を入れるのに **あと何 GB 足りないか**、**どのゲームを片付ければ入るか** がわかります。

**掲載**: [窓の杜「ダイジェストニュース」（2026 年 12 月 22 日）](https://forest.watch.impress.co.jp/docs/digest/2167108.html)で紹介されました。

<p align="center">
  <a href="https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi"><img src="images/download-button.svg" width="420" alt="無料ダウンロード / Download for Windows 10 and 11 (x64, MSI)"></a><br>
  <a href="https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi"><strong>Windows 10 / 11（x64）用の最新版をダウンロード</strong></a> · <a href="https://apps.microsoft.com/detail/9PB1KW0LR6QL"><strong>Microsoft Store から入手</strong></a><br>
  <a href="#インストール">2 つの版の違いと、初回起動時の警告について</a>
</p>

![「新作を入れるには？」の画面。ドライブの箱に 150 GB の新作を入れるために、214 日遊んでいない 127 GB のゲームを片付ける案が出ている](images/new-game-ja.png)

*画面はサンプルデータを使った表示例です。*

## 新作を入れる前に、空き容量を見積もる

たとえば、**100 GB の新作を入れたいのに、空きは 60 GB**。そんなときは、次の手順で整理の候補を探せます。

1. ゲームの一覧が表示されたら、**「ツール」→「新作を入れるには？」** で必要な容量を入力します。わからなければ Steam ストアで検索できます。
2. **インストール先のドライブを選びます。** 不足分と、圧縮・移動・アンインストールの候補が表示されます。最近遊んだゲームは、移動やアンインストールの候補として自動選択されません。
3. **圧縮や移動だけで足りるか、どのゲームを消せば足りるか**を確認し、選んだプランをまとめて実行します。候補を見るだけで、ゲームが圧縮・移動・削除されることはありません。

たとえば上の画面では、214 日遊んでいない 127 GB のゲームを 1 本片付ければ、150 GB の新作が入ります。

## v1.0 の新機能

### ドライブが「箱」に見える

- ドライブを箱の絵で表示します。中身の高さは使用率と同じで、いっぱいに近づくとふたが閉まらなくなります。
- **長く遊んでいないゲームにはホコリが積もります。** プレイ記録のないゲームには積もりません。
- **「フォルダー」「大きいファイル」「掃除」「ゲーム以外」** の各タブで、見ているものがドライブのどれだけを占めるかを図で見られます。

![容量順に並んだゲームの一覧。ドライブは箱の絵で表示され、長く遊んでいないゲームの画像にはホコリが積もっている](images/home-ja.png)

### 新作が入るか、箱に詰めて試す

**「ツール」→「新作を入れるには？」** で、新作が箱に入るかどうかを、ゲームを出したり圧縮したりして試せます。試している間は何も変わらず、実際に消す・移す前にはこれまでどおり確認します。

### 消したくないゲームは「残す」

ゲームを選び、右側の一番下の **「残す」** を押すと、そのゲームは消す候補や、空きを作るために移す候補に出なくなります。圧縮は、遊べるまま小さくなるので引き続き提案することがあります。

![「残す」を付けたゲーム。一覧にも「残すゲーム」と表示される](images/keep-ja.png)

### そのほか

- スキャン・圧縮・アンインストール・掃除に動きが付きました。**「設定」→「見た目」→「演出」** で、動かさないことも、なしにすることもできます。全画面のゲーム中は動きません。
- 前回のスキャン結果をすぐに表示し、新しい結果は裏で用意します。
- 最初に開いたときに、短いアニメーションが一度だけ流れます。クリックで飛ばせます。

[v1.0.0 のリリースノート](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/tag/v1.0.0)

<details>
<summary>v0.11 で加わった機能</summary>

### どのゲームを片付けるか決めたら、あとはまとめて

**「ツール」→「新作を入れるには？」** で選んだプランを、**まとめて実行**できるようになりました。圧縮、移動、アンインストールの順に進み、アンインストールは 1 本ずつ確認します。

プランには**圧縮**も入るようになりました。圧縮や移動で足りるなら消さない案を、足りなければ消すゲームも挙げます。

### 使っていない DLC だけ外せる？

**「ツール」→「外せる DLC を探す（Steam）」** で、Steam のゲームから外せる DLC と、その容量を一覧で見られます。外す操作は Steam の画面で行います。購入した権利はなくならず、Steam からいつでも入れ直せます。

### もう少しだけ空けたいとき

- **「ツール」→「何も消さずに空ける」**（Ctrl+E）　ゲームを 1 本も消さずに、キャッシュの掃除とゲームの圧縮をまとめて行います。掃除したキャッシュやログはごみ箱に入らず、完全に削除されます。空く量には限りがあるので、ゲームを選ぶ前後の足しに使ってください。

  ![「何も消さずに空ける」の画面。キャッシュの掃除とゲームの圧縮で空く見込みを、実行前に確認できる](images/without-deleting-ja.png)

- **圧縮の方式を自動で選択**　ファイルごとに合った方式を選びます。
- **「掃除」タブ**　制作ソフト・開発ツール・ブラウザーのキャッシュも消せるようになりました。

  ![「掃除」タブ。消したあとどうなるかを確かめてから選べる](images/cleanup-ja.png)

[v0.11.0 のリリースノート](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/tag/v0.11.0)

</details>

<details>
<summary>v0.10 で加わった機能</summary>

### ゲームを消しても、まだ空きが足りない？（v0.10.1）

新しい **「ゲーム以外」** タブで、WSL、After Effects のキャッシュ、ブラウザー、Windows Update など、**ゲームとアプリの一覧に出ないもの**が何 GB 使っているかを、持ち主のアプリごとに確認できます。選ぶと「これは何？」と「減らすには」が表示されます。このタブから何かが削除されることはありません。

![「ゲーム以外」タブ。容量を使っているものを、アプリごとに大きい順で表示](images/not-games-ja.png)

### 消したあと、何 GB 空いた？（v0.10.1）

- アンインストールなどで 1 GB 以上空くと、ドライブのカードに **「+95 GB 空きました」** のように表示します。
- アンインストール後に大きなフォルダーが残っていたら、ベルでお知らせします。中身を確認してから削除できます。
- ランチャーに登録のないゲームのフォルダーは、ごみ箱を使わずに完全に削除できます。すぐに空きが増えますが、元に戻せません。既定でオンなので、ごみ箱に残したいときは確認画面でチェックを外してください。

### 容量は、いつ、何で増えた？（v0.10.0）

どれも **「ツール」** から開けます。

- **「容量の推移」**　ドライブ全体の使用量を、ゲーム・アプリ・シェーダーキャッシュ・録画・その他に分けて日ごとに表示します。
- **「1 週間のまとめ」**　容量の増減と遊んだゲームを 1 週間ごとに振り返れます。
- **「録画の容量」**　Xbox Game Bar、NVIDIA、OBS、Steam などの録画が、どこに何 GB あるかを確認できます。

### そのほか

- ゲームごとに、この 7 日間のプレイ時間と直近のプレイを表示します。
- 管理者権限を使わない通常スキャンが大幅に速くなりました。
- ホームに、この 1 週間に Help Me SSD を使った人の数を表示します。ご意見は **「ツール」→「応援・ご意見」** から送れます。

[v0.10.1 のリリースノート](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/tag/v0.10.1) · [v0.10.0 のリリースノート](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/tag/v0.10.0)

</details>

## 毎日の確認に使える機能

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

## 対応ゲームと整理機能

- **ランチャーをまたいで一覧表示**　Steam、Epic Games、Xbox（PC Game Pass）、Battle.net、EA app、Ubisoft Connect、GOG、独自ランチャーのゲームや Windows の登録アプリを検出します。「▶ プレイ」は Steam、Epic Games、Xbox の対応タイトルで使えます。
- **実際に使う容量を確認**　Steam ワークショップのコンテンツやシェーダーキャッシュも含めて計測します。容量順のほか、片付け候補順や遊んでいない順に並べ替えられます。フォルダーや大きいファイルも探せます。
- **ゲームを残して整理**　別ドライブへの移動や、元に戻せる Windows の透過圧縮に対応しています。アンチチートを使用するゲームは圧縮対象から外れます。
- **不要なものを整理**　アンインストール、Steam の削除後に残ったフォルダー、キャッシュ、ログ、クラッシュダンプの掃除ができます。

## インストール

**Windows 10 バージョン 1809 以降 / Windows 11（x64）** に対応しています。.NET は同梱しています。画面は日本語と英語に切り替えられます。

| | GitHub 版（MSI） | [Microsoft Store 版](https://apps.microsoft.com/detail/9PB1KW0LR6QL) |
| --- | --- | --- |
| Windows の警告（SmartScreen） | 表示される場合があります | 表示されません |
| 更新 | アプリがお知らせ | Store が自動で更新（審査のため、新しい版が届くのは GitHub 版より遅れることがあります） |
| 管理者権限を使う高速スキャン | 使えます | 使えません（通常スキャンで計測します） |
| 管理者権限が必要な場所（Program Files の一部など）にあるゲームの移動・圧縮・削除 | できます | できません |

手軽に入れるなら Microsoft Store 版、すべての機能を使うなら GitHub 版をお選びください。

### GitHub 版のインストール手順

1. [最新版の HelpMeSSD-win-Setup.msi](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi) をダウンロードします。通常はこの 1 ファイルだけで十分です。
2. MSI を開き、インストール先と利用条件を確認してセットアップを進めます。
3. スタートメニューまたはデスクトップから **Help Me SSD** を起動します。高速スキャンに必要な管理者権限を許可しなくても、通常の方法で計測できます。

> [!IMPORTANT]
> **Windows の警告が表示されたら**
>
> GitHub 版にはコード署名がないため、SmartScreen が「Windows によって PC が保護されました」と表示する場合があります。ダウンロード元が[公式の Releases](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases) であることを確認してください。入手元やファイルに不安がある場合は実行を中止してください。

<details>
<summary>EXE 版・ポータブル版・更新・アンインストール</summary>

- [Setup.exe](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.exe) はセットアップの確認画面を省略します。インストール先と更新方法は MSI 版と同じです。
- [Portable.zip](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Portable.zip) はインストール不要です。すべて展開し、展開先の直下にある **`Help Me SSD.exe`** を開きます。
- インストーラー版は起動時に更新を確認します。お知らせから **「更新して再起動」** を選ぶと更新できます。自動確認は設定でオフにできます。`*.nupkg`、`RELEASES`、`releases.win.json` は更新用なので手動で取得する必要はありません。
- Microsoft Store 版は Store から更新されるため、上のファイルは必要ありません。
- アンインストールするには Windows の **「設定」→「アプリ」** で Help Me SSD を選びます。

</details>

## 安全性とプライバシー

- 移動や削除の前に確認画面が表示されます。別ドライブへの移動では、コピーした内容を照合してから元のデータを削除します。「完全に削除」を選んだものは元に戻せません。大切なデータは事前にバックアップしてください。
- 通常の操作は標準権限で行えます。NTFS の高速スキャンや保護された場所の操作では、管理者権限を求められる場合があります。
- ゲームやファイルの一覧、PC 名、ユーザー名は開発者に送信しません。Steam 更新センターはこの PC にある Steam の記録を読み取ります。
- 利用者数を数えるため、1 日 1 回ランダムな ID とアプリの版だけを送ります（設定 › 全般 でオフにできます）。ご意見は送信を押したときだけ送ります。
- アプリの更新確認と取得には GitHub を使用します（Microsoft Store 版は Store が更新します）。Steam ストアで容量を調べるときは入力したゲーム名を Steam に送信します。回線速度の測定を実行すると、Cloudflare から最大約 100 MB のテストデータを取得します。
- 詳しくは [プライバシー ポリシー](PRIVACY.md) をご覧ください。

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

**Want to play something new, but your SSD is full?** Help Me SSD is a free Windows app that helps you decide which game to uninstall. It lists games from Steam, Epic Games and other launchers by size, and shows how much space you’re missing and which games to clear out to make the new one fit.

**In the press:** included in the [December 22, 2026 news digest](https://forest.watch.impress.co.jp/docs/digest/2167108.html) of Mado no Mori (窓の杜), a Japanese software news site (in Japanese).

**[Download for Windows 10 / 11 (x64, MSI)](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi)** · **[Get it from Microsoft Store](https://apps.microsoft.com/detail/9PB1KW0LR6QL)** · [Which version to choose, and SmartScreen](#install) · [Release notes](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases)

![Make room for a new game: the drive drawn as a box, with a suggestion to clear out a 127 GB game not played for 214 days so that a 150 GB game fits](images/new-game-en.png)

*Screenshots use sample data.*

### Make room for a new game

Have 60 GB free and want to install a 100 GB game? Open **Tools → Make room for a new game**. Enter the size or look it up on the Steam Store, then pick a drive. The planner shows the shortfall and suggests games to compress, move or uninstall. It never automatically selects recently played games for moving or uninstalling. Compare the options without changing any files, then run the plan you choose in one go.

### What's new in v1.0

- **Your drives are now boxes.** The fill level matches how full the drive is, and the lid stops closing as it fills up. Games you haven't played in a long time gather dust; games with no play record stay clean.
- **Try the new game in the box.** Under **Tools → Make room for a new game**, take games out or compress them to see whether the new one fits. Nothing changes while you try, and you still confirm before anything is uninstalled or moved.
- **Keep the games you love.** Select a game and click **Keep** at the bottom right. It won't be suggested for uninstalling, or for moving to make room. Compression may still be suggested, since the game stays playable.
- **See the share at a glance.** The **Folder**, **Large files**, **Cleanup** and **Not games** tabs show how much of the drive the selected item takes up.
- **A livelier app.** Scanning, compressing, uninstalling and cleaning up are animated, and a short intro plays once (click to skip). Calm the effects down or turn them off under **Settings → Appearance → Effects**. Nothing moves while a full-screen game is running.
- **Less waiting.** Results from your last scan appear right away while new ones are prepared in the background.

![Home screen: games sorted by size, drives drawn as boxes, and dust on games that have not been played for a long time](images/home-en.png)

![A game marked Kept, which is never suggested for uninstalling](images/keep-en.png)

[v1.0.0 release notes](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/tag/v1.0.0)

<details>
<summary>Added in v0.11</summary>

- **Run the whole plan in one go.** Under **Tools → Make room for a new game**, the plan you choose compresses, then moves, then uninstalls, and you confirm each uninstall.
- **Plans can include compression.** If compressing or moving is enough, nothing gets uninstalled. If it isn't, you'll see which games to remove.
- **Drop just the DLC.** **Tools → Find removable DLC (Steam)** shows which Steam DLC you can remove and how much space each one takes. You remove it in Steam, and you can reinstall it anytime.
- **Free up space without deleting anything** (**Tools**, or Ctrl+E). Clean caches and compress games in one go. No games are removed, but cleaned caches and logs are deleted permanently, not sent to the Recycle Bin. This only goes so far, so think of it as a little extra room on top of choosing what to uninstall.

  ![Free up space without deleting anything: expected savings from cleaning caches and compressing games](images/without-deleting-en.png)

- **Automatic compression method.** Compression can pick the best method for each file.
- **More to clean up.** The **Cleanup** tab can now clear caches from creative apps, developer tools and browsers.

  ![Cleanup tab: each item shows what happens after cleaning](images/cleanup-en.png)

</details>

<details>
<summary>Added in v0.10</summary>

**v0.10.1**

- **See what else is using your drive.** The new **Not games** tab shows how much space WSL, the After Effects cache, browsers, Windows Update and more take up, grouped by the app they belong to. Select an entry to see what it is and how to reduce it. Nothing is deleted from this tab.

  ![Not games tab: what else is using the drive, grouped by app](images/not-games-en.png)

- **See how much you freed.** Drive cards show, for example, **+95 GB freed** after you free 1 GB or more. If an uninstall leaves a large folder behind, the bell lets you know, and you can check it before deleting.
- **Skip the Recycle Bin.** Folders of games not registered with a launcher can be deleted permanently. This frees space right away but cannot be undone. It is on by default; clear the checkbox in the confirmation to use the Recycle Bin.

**v0.10.0** (all under **Tools**)

- **Size history** shows each drive by day, split into games, apps, shader caches, recordings and other.
- **Weekly summary** looks back on storage changes and the games you played.
- **Recording space** shows where recordings from Xbox Game Bar, NVIDIA, OBS, Steam and others are saved and how much space they use.

Each game also shows playtime for the last 7 days, regular scans without administrator rights are much faster, and Home shows how many people used the app in the last week.

</details>

### Everyday checks

- **See what changed.** The home screen restores your previous list at startup. Open **Since last check** to compare free space by drive and see up to five games that changed size between scans. The first scan sets a baseline. Press **F5** for fresh measurements.
- **Jump back into a game.** Select a title under **Recently played** and click **Play**. Supported Steam, Epic Games and Xbox titles open through their launcher or Windows.
- **Check whether Steam updates will fit.** Open **Tools → Steam update center** to see [pending updates by drive](images/steam-updates-v090.png) (screenshot in Japanese). Space estimates include downloads, unpacking and a 2 GB buffer. Time estimates cover downloads only. **Free up space** suggests other games to move or remove, excluding those awaiting updates.
- **Get alerts for favorites.** Choose games under **Favorite alerts** and enable **Settings → General → Low-space alerts**. The tray app will notify you when it finds pending updates for those games.
- **Find out which games give you the most playtime per GB.** Open **Games & apps → Share image**. Rank your top 3, 5 or 10 by size or [Steam playtime per GB](images/playtime-v090.png) (sample in Japanese). Save a PNG or copy it to the clipboard. **Hide names and artwork** keeps the numbers visible. Nothing is posted automatically.

### Games and cleanup

Help Me SSD detects games from Steam, Epic Games, Xbox (PC Game Pass), Battle.net, EA app, Ubisoft Connect, GOG and some standalone launchers, plus apps registered in Windows.

- Sort by measured size, cleanup priority or estimated last use. Measurements include Steam Workshop content and shader caches.
- Move games to another drive or try reversible Windows compression on eligible titles. Games with anti-cheat are excluded from compression.
- Browse large files and folders, uninstall apps, and clean up leftover Steam folders, caches, logs and crash dumps.

### Install

Windows 10 version 1809 or later, or Windows 11 (x64). The app includes .NET and supports English and Japanese.

| | GitHub version (MSI) | [Microsoft Store version](https://apps.microsoft.com/detail/9PB1KW0LR6QL) |
| --- | --- | --- |
| SmartScreen warning | May appear | Does not appear |
| Updates | The app notifies you | Automatic through the Store (new versions may arrive later because of certification) |
| Fast scan with administrator rights | Yes | No (uses the regular scan) |
| Move, compress or delete games in folders that need administrator rights (such as parts of Program Files) | Yes | No |

Choose the Microsoft Store version for the simplest setup, or the GitHub version for every feature.

To install the GitHub version:

1. Download [HelpMeSSD-win-Setup.msi](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.msi). This is the only file you need for the standard installation.
2. Open the installer, review the location and terms, and follow the prompts.
3. Open **Help Me SSD** from the Start menu or desktop. You can use a regular scan without granting administrator rights.

> [!IMPORTANT]
> The GitHub version is unsigned. If SmartScreen displays **Windows protected your PC**, check that you downloaded the file from the [official releases page](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases). If you are unsure about the file or its source, close the installer.

<details>
<summary>Other downloads, updates and removal</summary>

- [Setup.exe](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Setup.exe) skips the setup wizard and uses the same install location and update settings as the MSI.
- For the [portable ZIP](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/releases/latest/download/HelpMeSSD-win-Portable.zip), extract the entire archive and run **`Help Me SSD.exe`** in the top-level folder.
- The installed app checks for updates at startup. Choose **Update and restart** to install an update. You can turn off automatic checks in Settings. The app handles `*.nupkg`, `RELEASES` and `releases.win.json` for you.
- The Microsoft Store version is updated by the Store and does not need any of these files.
- To uninstall, select Help Me SSD under **Settings → Apps** in Windows.

</details>

### Safety and privacy

- The app asks before moving or deleting files. When moving a game, it copies and verifies the data before deleting the original. Items you delete permanently cannot be restored. Back up important files first.
- Fast NTFS scans and changes in protected locations may require administrator rights. With automatic scanning enabled, the app measures sizes on first use and at startup after 24 hours have elapsed since the last measurement. It defers automatic scans when Windows reports a full-screen app or presentation.
- The app never sends your game or file lists, PC name or user name to the developer. The Steam update center reads local Steam records.
- To count active users, the app sends only a random ID and the app version once a day (turn off in Settings › General). Feedback is sent only when you press Send.
- The app contacts GitHub for updates (the Store version is updated by the Store), sends your search term to Steam when you look up a game, and downloads up to about 100 MB from Cloudflare when you start a speed test.
- See the [privacy policy](PRIVACY.md) for details.

### Feedback

See [CONTRIBUTING.md](CONTRIBUTING.md) and use [Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues) for bugs and requests. Include your Windows version, app version and steps to reproduce. Remove personal information from screenshots and logs before sharing. Logs are in `%LocalAppData%\HelpMeSSD\logs`. Report security issues privately via [SECURITY.md](SECURITY.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

### Terms and disclaimer

Free to use. Please do not redistribute the app or modified versions. The app is provided “as is” without warranty. The author is not liable for damage, including lost data, games that no longer start or the need to download them again. Back up important data first. See [LICENSE.md](LICENSE.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Help Me SSD is independent of Valve (Steam), Epic Games, Microsoft and other game or launcher providers.
