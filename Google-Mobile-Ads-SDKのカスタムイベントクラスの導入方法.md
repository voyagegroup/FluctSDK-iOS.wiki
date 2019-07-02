## Google-Mobile-Ads-SDKのカスタムイベントクラスの導入方法

### FluctSDKのインストール

[SDKの導入方法](SDKの導入方法)を参照してください

### 動画リワード広告の導入

[動画リワード広告の導入方法](動画リワード広告の導入方法)を参照してください。  
動画リワード広告と動画インタースティシャル広告どちらの場合も必要です。

### Google-Mobile-Ads-SDKのインストール

#### AdMob

[スタートガイド | iOS | Google Developers](https://developers.google.com/admob/ios/quick-start?hl=ja)を参照してください

#### Google AdManager

[Get Started | Mobile Ads SDK for iOS | Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/quick-start?hl=JA)を参照してください

### アダプターのインストール

#### CocoaPodsを利用して追加する場合

`Podfile`に`GoogleMobileAdsMediationFluct`を追加してください

```ruby
pod 'GoogleMobileAdsMediationFluct'
```

#### 手動で追加する場合

##### カスタムイベントを実装したファイルの取得

[リリースページ](https://github.com/voyagegroup/FluctSDK-iOS/releases/latest)より最新の`GoogleMobileAdsMediationFluct.zip`ファイルをダウンロードし解凍します

##### プロジェクトへの追加

ダウンロードしたカスタムイベントクラスをXcodeのプロジェクトナビゲータにドラッグ＆ドロップします

### 実装方法

#### 動画リワード

GoogleMobileAdsのSDKの動画リワードの実装方法は下記のリンクを参照ください

##### AdMob

[動画リワード広告 | iOS | Google Developers](https://developers.google.com/admob/ios/rewarded-video?hl=ja)

##### Google AdManager

[Rewarded Ads: Publishers Get Started | Mobile Ads SDK for iOS | Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/rewarded-video?hl=JA)

#### 動画インタースティシャル

GoogleMobileAdsのSDKのインタースティシャルの実装方法は下記のリンクを参照ください

##### AdMob

[インタースティシャル広告 | iOS | Google Developers](https://developers.google.com/admob/ios/interstitial?hl=ja)

##### Google AdManager

[Interstitial Ads | Mobile Ads SDK for iOS | Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/interstitial?hl=ja)


### 注意事項

- `GoogleMobileAdsMediationFluct`は最新版の`FluctSDK`をサポートしているため、過去バージョンを使用している場合は更新してください
- `GoogleMobileAdsMediationFluct`は`Google-Mobile-Ads-SDK`の`7.42.2`以上を対象としているため`7.42.2`より古いのバージョンを使用している場合はアップデートしてください

#### 動画リワード

以下のログが出力されている場合`GoogleMobileAdsMediationFluct`のファイルをターゲットに追加されていないので確認してください

```
<Google> Cannot find an ad network adapter with the name(s): GADMediationAdapterFluct. Remember to link all required ad network adapters and SDKs, and set -ObjC in the 'Other Linker Flags' setting of your build target.
```

- `GoogleMobileAdsMediationFluct`は動画リワードの新しいAPI（Beta版）にも対応しています
	- 新しいAPIについては以下を参照ください
		- AdMob
			- [リワード広告 - 新しい API（ベータ版） | iOS | Google Developers](https://developers.google.com/admob/ios/rewarded-ads?hl=ja)
		- Google AdManager
			- [Rewarded Ads - New APIs (Beta) | Mobile Ads SDK for iOS | Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/rewarded-ads)

#### 動画インタースティシャル

以下のログが出力されている場合`GoogleMobileAdsMediationFluct`のファイルをターゲットに追加されていないので確認してください

```
<Google> Cannot find Custom Event class named GADVideoInterstitialAdapterFluct.
```
