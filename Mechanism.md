# 動作の仕組

HSES-LMC1上でLED_Signboardプログラムが動作する仕組を説明します。

## SDメモリの中身

SDメモリの内容を説明する図を下に示します。

<img src="https://raw.githubusercontent.com/h-nari/LED_Signboard/master/img/fig180423a0.png">

LED_Signboardプログラムが動作するには、
以下のファイル・フォルダーが必要です。

- 設定内容を示す config.jsn 
- 表示内容を含む スクリプトフォルダー
- webの各ページに対応した htmlのファイルを格納した template フォルダー
- javascriptプログラムやスタイルシート等を格納した static フォルダー
SDメモリのトップフォルダーに config.jsn と 表示内容が含まれた

これらのファイルは、表示のサンプルも含めて 配布ファイルに含まれていますので、
それらをSDカードにコピーすることで、すぐに使用可能です。

## LEDへの表示動作

LEDの表示動作で、SDメモリ内のファイルが、どのように使用されるか説明します。

<img src="https://raw.githubusercontent.com/h-nari/LED_Signboard/master/img/fig180424a1.png">

LED_Signboardプログラムは、起動時 設定ファイル config.jsn を読み込み、
LEDの構成等の設定を行い、次に config.jsn内でscriptとしてしてされている
フォルダー内のindex.jsnファイルを読み込みます。

index.jsnには、表示するメッセージの並びが記述されており、
LED_Signboardおプログラムは、その順に従い
メッセージファイル msg??.jsn (??にはメッセージ番号が入ります）を読み込み
表示を行います。

index.jsnに記述されたメッセージをすべて表示し終わると、
また最初にもどり表示を続けます。

SDメモリー内には、複数のスクリプト・フォルダーを置くことができます。
config.jsnで指定されたものが表示されます。

## Web Serverとしての動作

Web Serverとしての動作を説明します。

<img src="https://raw.githubusercontent.com/h-nari/LED_Signboard/master/img/fig180424a2.png">

PCのブラウザが Web Serverにアクセスすると、templateフォルダー内の
対応するファイルの内容が返信されます。
トップに対しては index.htm, 設定は config.htm, メッセージ一覧は list.htm, メッセージ編集は edit.htm
という感じです。

それぞれのページには javascriptのプログラムの読み込みが設定されていますので、
static フォルダー内のjavascriptプログラムがブラウザに読み込まれ、動作します。

このjavascriptプログラムの動きで、 各ファイルが読み込まれブラウザに表示されます。
また書込ボタン等をクリックするとjavascriptのプログラムが起動し、ブラウザ画面上の情報を集め、
ファイルのアップロードが行なわれ、ｓｄカード側にファイルが書き込まれます。