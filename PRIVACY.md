# プライバシー ポリシー / Privacy Policy

最終更新 / Last updated: 2026-12-14

[日本語](#日本語) · [English](#english)

## 日本語

Help Me SSD（以下「本アプリ」）は、PC のストレージの使われ方を調べて表示するアプリです。調べた結果（ゲームやアプリの一覧、フォルダーやファイルの名前と大きさ、遊んだ記録など）は **お使いの PC の中だけに保存し、外部に送りません。**

本アプリがインターネットに送るのは、次の場合だけです。

| いつ | 送り先 | 送るもの | 保存 |
| --- | --- | --- | --- |
| 1 日 1 回（利用者数の集計。設定 › 全般 でオフにできる） | 作者のサーバー（helpmessd-community.vercel.app、Vercel / 東京） | 本アプリが作ったランダムな ID、本アプリの版 | ID は「何人いるか」を数える仕組み（HyperLogLog）に入れるだけで、ID そのものは保存しません。日ごとの数は 9 日で消えます |
| ご意見の画面で「送る」を押したとき | 同上 | 書いた本文、連絡先（書いた場合だけ）、本アプリの版、Windows の版、表示言語 | 最新 2,000 件まで。作者だけが読みます |
| 新作のための容量計画で、Steam のゲームを調べたとき | Steam（store.steampowered.com） | 調べるゲームの ID または名前、国コード | Steam のポリシーに従います |
| 「今すぐ回線速度を測る」を押したとき | Cloudflare（speed.cloudflare.com） | 測定用のダウンロードの依頼 | Cloudflare のポリシーに従います |
| 更新の確認（GitHub からダウンロードした版だけ。Microsoft Store 版では Store が更新します） | GitHub（github.com） | 最新版の情報の取得 | GitHub のポリシーに従います |

- どの通信でも、送り先のサーバーには通信の仕組み上 IP アドレスが届きます。作者のサーバーでは、IP アドレスを集計やご意見と結び付けて保存しません。
- PC 名、ユーザー名、メール アドレス、ゲームの一覧、ファイルの名前や中身は送りません。
- 広告や、行動を追跡する解析の仕組みは使っていません。データを売ったり、第三者に渡したりしません。
- 「X で紹介する」を押すと、X（旧 Twitter）の投稿画面をブラウザーで開きます。投稿するかどうかはご自身で決められます。
- 本アプリをアンインストールすると、PC に保存したデータ（`%AppData%\HelpMeSSD` など）も消せます。Microsoft Store 版はアンインストールで自動的に消えます。

お問い合わせ: [GitHub の Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues)、またはアプリのご意見の画面から。

このポリシーを変えるときは、このページを更新し、最終更新日を書き換えます。

## English

Help Me SSD ("the app") examines and shows how your PC's storage is used. What it finds (your games and apps, folder and file names and sizes, play history, and so on) is **stored only on your PC and is never sent anywhere.**

The app connects to the internet only in these cases:

| When | Destination | What is sent | Retention |
| --- | --- | --- | --- |
| Once a day (active-user count; turn off in Settings › General) | The author's server (helpmessd-community.vercel.app, Vercel / Tokyo) | A random ID created by the app, the app version | The ID is only added to a counter (HyperLogLog) that estimates how many users there are; the ID itself is not stored. Daily counts are deleted after 9 days |
| When you press "Send" in the feedback window | Same as above | Your message, contact details (only if you enter them), app version, Windows version, display language | The latest 2,000 messages, read only by the author |
| When the new-game space planner looks up a Steam game | Steam (store.steampowered.com) | The game's ID or name, a country code | Subject to Steam's policy |
| When you press "Measure line speed now" | Cloudflare (speed.cloudflare.com) | Requests for test downloads | Subject to Cloudflare's policy |
| Update checks (only the version downloaded from GitHub; the Microsoft Store version is updated by the Store) | GitHub (github.com) | Requests for the latest version information | Subject to GitHub's policy |

- For any connection, the receiving server necessarily sees your IP address. The author's server does not store IP addresses with the counts or feedback.
- The app never sends your PC name, user name, email address, game list, or file names or contents.
- The app uses no advertising and no tracking analytics. Data is never sold or shared with third parties.
- "Share on X" opens X's post page in your browser; you decide whether to post.
- When you uninstall the app you can also delete the data it stored on your PC (such as `%AppData%\HelpMeSSD`). The Microsoft Store version removes it automatically on uninstall.

Contact: [GitHub Issues](https://github.com/AMZ-jpcslr/Help-Me-SSD-Releases/issues), or the feedback window in the app.

If this policy changes, this page will be updated along with the date above.
