## 動画リワード広告の表示

### 広告の表示
[Google Ad Managerのガイド](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/rewarded-video?hl=JA)を参照してください。

### 配信オプションの設定
FluctSDKの[動画リワード広告を表示する#配信オプションの設定方法](動画リワード広告を表示する#配信オプションの設定方法)の機能をGoogleMobileAdsSDKから使用できます。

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

その他のオプションについては[動画リワード広告を表示する#配信オプションの設定方法](動画リワード広告を表示する#配信オプションの設定方法)を参照ください。

### 注意事項

- 以下のログが出力されている場合`GoogleMobileAdsMediationFluct`のファイルをターゲットに追加されていないので確認してください。
```
<Google> Cannot find an ad network adapter with the name(s): GADMediationAdapterFluct. Remember to link all required ad network adapters and SDKs, and set -ObjC in the 'Other Linker Flags' setting of your build target.
```

- `GoogleMobileAdsMediationFluct`は[動画リワードの新しいAPI（Beta版）](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/rewarded-ads)にも対応しています。


## 動画インタースティシャル広告の表示

### 広告の表示
[Google AdManagerのガイド](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/interstitial?hl=ja)を参照してください。

### 注意事項
- 以下のログが出力されている場合`GoogleMobileAdsMediationFluct`のファイルをターゲットに追加されていないので確認してください。
```
<Google> Cannot find Custom Event class named GADVideoInterstitialAdapterFluct.
```
