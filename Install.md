# インストール方法

LED_Signboardプログラムのインストール方法を説明します。 
手順が多いですが、１つづつ進めてください。

## Arduinoのインストール

お使いのPCに、Arduinoがインストールされていなければ、
[Arduino - Software](https://www.arduino.cc/en/Main/Software)
のページから、Arduino-IDEをダウンロード、インストールして下さい。
versionは、1.8以降のものにして下さい。最新のもので問題ないはずです。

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
## microSD cardの準備
