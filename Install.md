# インストール方法

LED_Signboardプログラムのインストール方法を説明します。 
手順が多いですが、１つづつ進めてください。

## Arduinoのインストール

お使いのPCに、Arduinoがインストールされていなければ、
[Arduino - Software](https://www.arduino.cc/en/Main/Software)
のページから、Arduino-IDEをダウンロード、インストールして下さい。
versionは、1.8以降のものにして下さい。最新のもので問題ないはずです。

## gitのインストール

これ以降のインストール作業で git というプログラムを使用しますので、
お使いのPCにgit がインストールされていない場合、インストールして下さい。

- (参考) [gitとは](http://www.humblesoft.com/wiki/?git%E3%81%A8%E3%81%AF)
- (参考) [Git - Gitのインストール](https://git-scm.com/book/ja/v2/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-Git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)

お使いのPCがWindowsの場合、以降の説明では Git for Windows を使用するものとして説明を行います。  
下のリンクに飛ぶと、Git for Windowsのダウンロードが始まりますので、
必要な方はダウンロードし、インストールを行って下さい。

- [Git - Downloading Package](https://git-scm.com/download/win)

## esp8266/Arduinoのインストール

esp8266/ArduinoはArduino-IDEで、esp8266用のプログラムを
作成できるようにする追加パッケージです。

下のページを参考にインストールして下さい。
- [ESP8266 Arduinoのインストール](http://www.humblesoft.com/wiki/?ESP8266%20Arduino%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)

## ソースファイルのダウンロード

[GitHubのLED_Signboardのページ](https://github.com/h-nari/LED_Signboard)から
LED_Signboardのソースファイルをダウンロードします。　　

GitHubからファイルをダウンロードするには,以下の２つの方法があります。

- zip ファイルでダウンロード
- git clone

zipの方がお手軽ですが、 gitの方には更新が楽という利点があります。
LED_Signboardは、しばらく、頻繁な更新が予想されますので、
可能であれば git cloneでのダウンロードをお勧めします。

参考:
- [GitHubからダウンロードする方法](http://www.humblesoft.com/wiki/?GitHub%E3%81%8B%E3%82%89%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)

## ライブラリのインストール

LED_Signboardをコンパイルするには、以下のArduino用ライブラリをインストールする必要があります。  
(各ライブラリのGitHubページにリンクが張ってあります)

- [Adafruit-GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) (Library Manager対応)
- [FsHandler](https://github.com/h-nari/FsHandler)
- [Humblesoft_LedMat](https://github.com/h-nari/Humblesoft_LedMat)
- [Humblesoft_GFX](https://github.com/h-nari/Humblesoft_GFX)
- [Fontx](https://github.com/h-nari/Fontx)

ライブラリをインストールするには、 以下の3つの方法があります。

- Arduino-IDEライブラリ・マネージャを使う方法、
- zipファイルをダウンロードしてインストールする方法
- git clone でインストールする方法

例によって、gitを使用すると更新が楽なので、可能であればgitでインストールする方法をお勧めします。  
また、Arduino-IDEのライブラリ・マネージャでのインストール可能なのはAdafruit-GFX-Libraryだけです。

ライブラリ・インストール方法の詳しい説明は、
[Arduinoライブラリのインストール](http://www.humblesoft.com/wiki/?Arduino%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
を御覧ください。

## conf.h の編集

LED_Signboardディレクトリに 設定ファイルを conf.h という名前で作成します。　　
手順は、

+ エキスプローラ等で conf.h-sample というファイルをコピーし、 conf.h という名前にする。
+ エディタ（メモ帳でも可）で、 conf.hを開き、　内容をお使いの環境に合わせて変更する。
　　- Arduino-IDEで LED_Signboard.inoファイルを開いて、修正することも可能です。
　　- 少なくとも、 WIFI_SSIDとWIFI_PASSWDの設定は行って下さい。

+ conf.h の内容についての説明は [conf.h解説](conf.h解説)を御覧ください

## コンパイル＆書込

+ LED_Signboardディレクトリにある LED_Signboard.ino ファイルを Arduino-IDEで開きます。
+ Arduino-IDEのメニュー　** ツール ** で、ボードの設定が正しいか確認します。
  - (参考) [ESP8266 Arduinoのインストール](http://www.humblesoft.com/wiki/?ESP8266%20Arduino%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
+ HSES-LMC1とPCを接続し、 HSES-LMC1に電源を供給します。
  - (参考) [HSES-LMC1にプログラムを書き込む方法](http://www.humblesoft.com/wiki/?HSES-LMC1%E3%81%AB%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%82%92%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%82%80%E6%96%B9%E6%B3%95)
  - (参考) [接続/ HSES-LMC1/ 製品情報/ ハンブルソフト](http://www.humblesoft.com/products/HSES-LMC/linkup.html)
+ HSES-LMC1に接続されているUSBシリアルアダプタのポートを Arduino-IDEのメニュー → ツール → シリアルポート に指定します。
+ Arduino-IDE の「マイコンボードに書き込む」ボタンをクリックします。
  - ボタンが分かりにくければ、メニュー　→ スケッチ → マイコンボードに書き込む　、または Ctrl + U キーの押下でもかまいません。
  - プログラムのコンパイル後、書込が行なわれます。
  - コンパイル時にエラーが出た場合、 以下のことを確認してみて下さい。
    - 全てのライブラリ(6個)のインストールができているか
    - ボードの設定に間違いはないか
  - プログラムの書込でエラーが出た場合、以下のことを確認してください。
    - HSES-LMC1に電源が供給されているか
    - HSES-LMC1とPCの接続は正しいか
    - Arduino-IDEの メニュー → ツール → シリアルポート の指定は正しいか
    - HSES-PROG以外のUSBシリアル・アダプタを使用している場合
      - 結線は正しいか
      - プログラム書き込みモードになっているか
      - (参考)[HSES-LMC1にプログラムを書き込む方法](http://www.humblesoft.com/wiki/?HSES-LMC1%E3%81%AB%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%82%92%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%82%80%E6%96%B9%E6%B3%95)
  - それでもエラーの原因がわからない場合、[ハンブルソフト・サポート掲示板](http://www.humblesoft.com/bbs/c-board.cgi)で質問して下さい。
    - Arduino-IDEのログ、ボードの設定、画面コピーなどがあると原因調査が捗ります。

  - プログラムが書き込まれると、HSES-LMC1は動作を始めますが、 SDカードが準備されていないと何も表示されません。

## microSD cardの準備

  - フォーマット済の microSDカードを準備します。容量はあまり必要ありません。 2GBでも十分です。
  - ダウンロードしたソースファイルの sdcardディレクトリ以下の内容を、PC上で、全てmicroSDカードにコピーします。
    - コピーしたあとのエキスプローラの画面コピーを以下に示します。

![SDカードにコピー後のエキスプローラ](https://raw.githubusercontent.com/h-nari/LED_Signboard/master/img/sc180420a2.PNG)

## インストール完了

これでインストールは完了です。  
このあとの操作方法は[使用説明書](Manual)を御覧ください。