# conf.h 解説

conf.h は、LED_Signboard プログラムの動作を設定するファイルです。  
ソース中の conf.h-sampleファイルをコピーし、
それぞれの環境に合った conf.hファイルを作成して下さい。

## conf.h-sample ファイルの中身

以下に、 conf.h-sample ファイルの内容を示します。  
最新の conf.h-sampleの中身は[ここ](https://github.com/h-nari/LED_Signboard/blob/master/LED_Signboard/conf.h-sample)
で参照可能です。  
最低でも、WIFI_SSID と WIFI_PASSWORDは、
お使いのWiFi環境に合わせて設定する必要があります。  
他は、変更しなくても使用は可能です。

    #define USE_NETWORK 1   // 0:networkを使用しない, 1:networkを使用する
    #if USE_NETWORK
    #define USE_FIX_IP 0    // 固定IPを使用
    #define USE_AUTH 0      // アクセスするのにユーザ名/パスワードが必要になる
    #define USE_SDFS 0      // SDカードの内容の参照・アップロード等を
                            // できるようにする(開発用)
    #define USE_OTA  0 　　　　 // WiFi経由でプログラムを書き込めるようにする(開発$$

    #define WIFI_SSID   　　　　　　　"_your_wifi_ssid_"
    #define WIFI_PASSWORD       "_your_wifi_passwd_"

    #if USE_FIX_IP
    #define IP_ADDR             IPAddress(192,168,1,123)
    #define GATEWAY             IPAddress(192,168,1,1)
    #define NETMASK             IPAddress(255,255,255,0)
    #define DNS_SERVER  　　　　　　　IPAddress(192,168,1,1)
    #endif

    #if USE_AUTH
    #define WWW_USER    "LEDMAN"
    #define WWW_PASSWD  "ESP8266RGB"
    #endif

    #if USE_OTA
    #define OTA_PASSWORD    "led_signboard"
    #define OTA_PORT    　　　　8266
    #endif

    #endif /* USE_NETWORK */

##　設定項目の説明

conf.hの各設定項目について、説明します。

### USE_NETWORK

この値を0にすると、WiFi接続を使用しません。  
当然 Web経由のメッセージ編集機能も使用できません。  
WiFiが使用できない環境で、編集はできなくても良いが
表示は行いたい、というような場合に0にしてください。

1にしていても、WiFi接続ができなければ
自動的に表示のみを行うモードになります。

### WIFI_SSID, WIFI_PASSWORD

お使いの 無線LAN(WiFi)ルータのSSIDとパスワードを設定します。 
無線LANに接続しないと、このプログラムは動作しません。

### USE_FIX_IP 

固定IPアドレスを使用する場合には 1を設定して下さい。
0を指定すると、固定IPアドレスではなく、無線ルータ等からDHCPで割り当てられる
IPアドレスが使用されます。

最初は、DHCPで割り当てられたIPアドレスで問題ないと思いますが、
ルータの電源を入れ直した時にIPアドレスが変更されてしまう可能性が高いので、
実際に運用するのであれば、固定IPアドレスの方が良いでしょう。

固定IPアドレスを使用する場合、　**IP_ADDR, GATEWAY, NETMASK, DNS_SERVER**に
それぞれ 使用する固定IPアドレス、ゲートウェイのアドレス、ネットマスク、DNSサーバのアドレスを
指定してやる必要があります。

### USE_AUTH

LED_SignboardのWeb serverをパスワードで保護しない場合には**0**を、する場合には**1**を指定して下さい。

LED_Signboardプログラムは Web Serverとして動作し、
ブラウザからアクセスして、表示内容の作成や編集を行います。

パスワードで保護しない場合、IPアドレスを知っていれば、誰でも表示内容の作成・編集ができてしまいます。
特定の人にしか作成・編集を許さないのであれば、1を設定して下さい。

アクセスするためのユーザ名とパスワードは、それぞれ **WWW_USER, WWW_PASSWD** で指定します。

### USE_SDFS

USE_SDFSを1にするとSDカードの中のファイルの参照、アップロード、削除をWeb経由で行えるようになります。
プログラム開発用の機能で、通常の使用では必要ありません。

### USE_OTA

USE_OTAを1にすると、2回め以降のプログラムの書込をOTA(Over the Air, 無線LAN経由）で行うことができます。
開発用の機能で、通常は必要ありません。