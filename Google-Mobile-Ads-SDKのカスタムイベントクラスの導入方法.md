## Google-Mobile-Ads-SDKのカスタムイベントクラスの導入方法

### 実装サンプル

本記事における実装内容のサンプルは、下記リポジトリを参照してください。

- https://github.com/voyagegroup/GMA-Mediation-FluctSDK-iOS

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

### AdMobのメディエーショングループのカスタムイベントでFluctSDKを使用する際の設定する内容

#### 動画リワードの場合

eCPMの値は弊社担当営業より指定された数字を入力ください

| 項目 | 入力内容 |
|:-----|:----- |
| Class Name | GADMediationAdapterFluct |
| Parameter | `GroupID`,`UnitID` |

`GroupID`と`UnitID`は弊社担当営業にお問い合わせください

```
GroupID: 1000085420
UnitID: 1000127865
```

の場合

`1000085420,1000127865`

と`Parameter`に入力してください

#### 動画インタースティシャル

eCPMの値は弊社担当営業より指定された数字を入力ください

| 項目 | 入力内容 |
|:-----|:----- |
| Class Name | GADVideoInterstitialAdapterFluct |
| Parameter | `GroupID`,`UnitID` |

`GroupID`と`UnitID`は弊社担当営業にお問い合わせください

```
GroupID: 1000104107
UnitID: 1000160561
```

の場合

`1000104107,1000160561`

と`Parameter`に入力してください

### 実装方法

#### 動画リワード

GoogleMobileAdsのSDKの動画リワードの実装方法は下記のリンクを参照ください

##### AdMob

[動画リワード広告 | iOS | Google Developers](https://developers.google.com/admob/ios/rewarded-video?hl=ja)

##### Google AdManager

[Rewarded Ads: Publishers Get Started | Mobile Ads SDK for iOS | Google Developers](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/rewarded-video?hl=JA)

#### 配信オプションの設定

FluctSDKの[動画リワード広告実装#配信オプションの設定](動画リワード広告実装#配信オプションの設定)の機能をGoogleMobileAdsSDKから使用できます。

##### AdMobの場合

<details open>
	<summary>Swift</summary>

```swift
let setting = FSSRewardedVideoSetting.default
setting.isDebugMode = true
// UnityAdsとMaioを配信しない場合のサンプル
// 配信テストの用途でご使用ください
setting.activation.isUnityAdsActivated = false
setting.activation.isMaioActivated = false
let targeting = FSSAdRequestTargeting()
targeting.age = 30
let extra = GADMAdapterFluctExtras()
extra.setting = setting
extra.targeting = targeting
let request = GADRequest()
request.register(extra)
```

</details>

<details>
	<summary>Objective-C</summary>

```objc
FSSRewardedVideoSetting *setting = [FSSRewardedVideoSetting defaultSetting];
setting.debugMode = YES;
// UnityAdsとMaioを配信しない場合のサンプル
// 配信テストの用途でご使用ください
setting.activation.unityAdsActivated = NO;
setting.activation.maioActivated = NO;
FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];
targeting.age = 30;
GADMAdapterFluctExtras *extras = [GADMAdapterFluctExtras new];
extras.setting = setting;
extras.targeting = targeting;
GADRequest *request = [GADRequest request];
[request registerAdNetworkExtras:extras];
```

</details>

##### GAMの場合

<details open>
	<summary>Swift</summary>

```swift
let setting = FSSRewardedVideoSetting.default
setting.isDebugMode = true
// UnityAdsとMaioを配信しない場合のサンプル
// 配信テストの用途でご使用ください
setting.activation.isUnityAdsActivated = false
setting.activation.isMaioActivated = false
let targeting = FSSAdRequestTargeting()
targeting.age = 30
let extra = GADMAdapterFluctExtras()
extra.setting = setting
extra.targeting = targeting
let request = DFPRequest()
request.register(extra)
```

</details>

<details>
	<summary>Objective-C</summary>

```objc
FSSRewardedVideoSetting *setting = [FSSRewardedVideoSetting defaultSetting];
setting.debugMode = YES;
// UnityAdsとMaioを配信しない場合のサンプル
// 配信テストの用途でご使用ください
setting.activation.unityAdsActivated = NO;
setting.activation.maioActivated = NO;
FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];
targeting.age = 30;
GADMAdapterFluctExtras *extras = [GADMAdapterFluctExtras new];
extras.setting = setting;
extras.targeting = targeting;
DFPRequest *request = [DFPRequest request];
[request registerAdNetworkExtras:extras];
```

</details>

その他のオプションについては[動画リワード広告実装#配信オプションの設定](動画リワード広告実装#配信オプションの設定)を参照ください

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
