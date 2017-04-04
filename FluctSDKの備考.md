### サンプルアプリケーションについて

SampleAppフォルダ内のプロジェクトは、SDKが組み込まれた広告表示のサンプルアプリとなっております。

導入の際にあわせてご参考して頂きますようお願い致します。

<div align="center">
<img src="img/banner.png" />
　　　　　　　　
<img src="img/interstitial.png" />
</div>

### 取得情報について

FluctSDKでは下記情報を取得し、アプリ利用者に適切な広告を表示する目的で使用しています。

|   |               取得情報                |  備考 |
|:-:|:--------------------------------------| --------------- |
| 1 | OSのメジャーバージョン                | OSバージョン10.2.1 の場合、`10`
| 2 | Bundle Identifier                     | アプリ固有の識別子 `例： jp.fluct.SampleApp-Swift`
| 3 | IDFA (Identification For Advertisers) | 弊社でのIDFAの取り扱いは[プライバシーポリシー](https://corp.fluct.jp/privacy/ads.php)を参照してください
| 4 | キャリア情報                          | mobileCountryCode-mobileNetworkCode<br> `例 : 440-20`
| 5 | プラットフォーム情報                  | `例 : iPhone5,2` 

