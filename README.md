# Blue Archive Strike

非公式・ファンメイドの対戦ゲーム「Blue Archive Strike」の配布場所です。
個人が趣味で作っているもので、『ブルーアーカイブ』の権利者および Valve とは関係がありません。

## 遊び方

1. **[BlueArchiveStrike_setup.zip](https://github.com/ymd3bro/bas-files/releases/download/live/BlueArchiveStrike_setup.zip)** をダウンロードして、好きな場所に展開（解凍）する
2. 中の `Blue Archive Strike.exe` をダブルクリックする
3. 利用規約が出るので、読んで、同意できる場合だけ「同意して始める」を押す
4. ゲームのデータ（約 1.6 GB）が自動で入り、ゲームが始まる

2 回目からは、同じ exe を起動するだけです。
新しい版があれば起動のときに自動で入ります（入れ終わるまでゲームは始まりません）。

### 必要なもの

- Windows 10 / 11（64bit）、空き容量 約 10 GB
- Steam（無料）にログインしていること
- Steam の無料ツール「Source SDK Base 2013 Multiplayer」
  （入っていなければ、起動したときに Steam のインストール画面が開きます）

### うまくいかないとき

- 初めて起動するとき、Windows が「Windows によって PC が保護されました」と表示することがあります。
  その場合は「詳細情報」→「実行」で進めます。
- ファイルが壊れたかもしれないときは、`Blue Archive Strike.exe -repair` で起動すると、全ファイルを確かめて壊れた分だけ取り直します。
- 更新の記録は、ゲームのフォルダの `.update\log.txt` に残ります。

## バグ報告

不具合を見つけたら、このリポジトリの [Issues](https://github.com/ymd3bro/bas-files/issues) に書いてください（GitHub のアカウントが要ります）。

- 何をしたときに、何が起きたか
- どのマップ・どのモードだったか
- 更新や起動の不具合なら、ゲームのフォルダにある `.update\log.txt` の最後の数行

## このリポジトリのファイルについて

[Releases](https://github.com/ymd3bro/bas-files/releases) にある zip 以外のファイル（`*.pack` など）は、起動用 exe が自動で取り込むためのものです。手でダウンロードする必要はありません。
