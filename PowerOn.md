# 起動

HSES-LMC1の起動方法について説明します。

## シリアルモニター

LED_Signboardプログラムは、様々な情報をシリアルポートを通して出力します。  
問題が発生した時は、解決のための重要な情報源となります。
特に初回起動時には、IPアドレスを確認する必要がありますので、
Arduino-IDEのシリアルモニターを起動してください。
シリアルモニターの通信速度は115200bpsです。

- (参考) [シリアルモニターの起動方法](Serial_monitor)

## SDカードを挿入

microSDカードをHSES-LMC1のソケットに挿入します。  
初めて使用する場合は、microSDカードの内容を全て消去後、
ソースファイルのsdcardディレクトリ以下の内容をすべてコピーしてください。

- (参考) [microSD cardの準備](https://github.com/h-nari/LED_Signboard/wiki/Install#microsd-card%E3%81%AE%E6%BA%96%E5%82%99)

## 接続

HSES-LMC1, LEDマトリックスモジュール、電源（まだAC100Vには接続しないでください）, USBシリアルモジュールを接続します。

- (参考) [接続/ HSES-LMC1/ 製品情報/ ハンブルソフト](http://www.humblesoft.com/products/HSES-LMC/linkup.html)

## 電源投入

電源をAC100Vに接続します。
電源のOn/Offは AC100V側で行って下さい。
AC100Vに接続された状態で、DCジャック差し込むと
HSES-LMC1側に高電圧が印加され、
故障の原因となる可能性があります。

## シリアル・モニターの出力を確認

正常に起動すると、シリアルモニタの出力は次のようになります。
（一部、環境によって異なります）

![起動後のシリアルモニタ画面](https://raw.githubusercontent.com/h-nari/LED_Signboard/master/img/sc180421a1.PNG)

IPアドレスの値を確認し、記録しておいて下さい。