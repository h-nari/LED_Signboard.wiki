# 更新

このプログラムは、まだ発展途上ですし、
バグ修正、機能追加等の理由で
頻繁な更新が予想されます。

すべての更新を反映する必要はありませんが、
動作に不具合があった場合は、
まず全ての更新を行い、最新版で不具合が発生するかどうか確認して下さい。

gitでダウンロードを行っていれば、更新は簡単です。

## 更新を知る

更新の有無を知るには 
[GitHubのLed_Signboardのページ](https://github.com/h-nari/LED_Signboard)
を見るのが速いでしょう。　各ファイル、ディレクトリの最後の更新の日付が表示されています。

各ファイルをアクセスし、Historyをクリックすると、変更履歴と変更内容も表示できます。

また、大きな変更が合った場合には、
[README.mdの変更履歴](https://github.com/h-nari/LED_Signboard/blob/master/README.md#%E5%A4%89%E6%9B%B4%E5%B1%A5%E6%AD%B4)に記載していく予定です。

## LED_Signboard プログラムの更新

LED_Signboardをダウンロードしたフォルダーでコマンドプロンプトを開きます。
git for Windowsの場合、エキスプローラでコンテキストメニューから**Git Bash Here**を呼び出して下さい。

コマンドラインで、以下のコマンドを実行します。

    $ git pull

これで、プログラム関連ファイルは更新されました。

再度、[プログラムのコンパイルと書込](https://github.com/h-nari/LED_Signboard/wiki/Install#%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E6%9B%B8%E8%BE%BC)を行って下さい。

### SDカード内容の更新

Webページのデザインやjavascriptプログラムが変更された場合には、
[sdcardフォルダー](https://github.com/h-nari/LED_Signboard/tree/master/sdcard)の中身が変更されます。
このような場合は、 sdcardフォルダーの staticおよびtemplateフォルダーの中身をすべて sdメモリ内の
同名のフォルダーに上書きして下さい。

## ライブラリの更新

[LES_Signboardが使用しているライブラリ](https://github.com/h-nari/LED_Signboard/wiki/Install#%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)が更新されることも予想されます。
特に Humblesoft_GFX, Humblesoft_LedMatは頻繁に更新されます。

ライブラリが更新された場合は、ライブラリのフォルダーでコマンドプロンプトを起動し、
以下のコマンドを実行して下さい。

    $ git pull

このあと、[プログラムのコンパイルと書込](https://github.com/h-nari/LED_Signboard/wiki/Install#%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E6%9B%B8%E8%BE%BC)を行って下さい。