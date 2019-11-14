## 動画リワード広告の表示

### AdMobのメディエーショングループのカスタムイベントでFluctSDKを使用する際の設定する内容

eCPMの値は弊社担当営業より指定された数字を入力ください。`GroupID`と`UnitID`は弊社担当営業にお問い合わせください。

| 項目 | 入力内容 |
|:-----|:----- |
| Class Name | GADMediationAdapterFluct |
| Parameter | `GroupID`,`UnitID` |

```
GroupID: 1000085420
UnitID: 1000127865
```

の場合

```
1000085420,1000127865
```

と`Parameter`に入力してください

### 広告の表示
[AdMobのガイド](https://developers.google.com/admob/ios/rewarded-video?hl=ja)を参照してください。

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

その他のオプションについては[動画リワード広告を表示する#配信オプションの設定方法](動画リワード広告を表示する#配信オプションの設定方法)を参照ください。

### 注意事項

- 以下のログが出力されている場合`GoogleMobileAdsMediationFluct`のファイルをターゲットに追加されていないので確認してください。
```
<Google> Cannot find an ad network adapter with the name(s): GADMediationAdapterFluct. Remember to link all required ad network adapters and SDKs, and set -ObjC in the 'Other Linker Flags' setting of your build target.
```

- `GoogleMobileAdsMediationFluct`は動画リワードの[新しいAPI（Beta版）](https://developers.google.com/admob/ios/rewarded-ads?hl=ja)にも対応しています。

## 動画インタースティシャル広告の表示

### AdMobのメディエーショングループのカスタムイベントでFluctSDKを使用する際の設定する内容

eCPMの値は弊社担当営業より指定された数字を入力ください。`GroupID`と`UnitID`は弊社担当営業にお問い合わせください。

| 項目 | 入力内容 |
|:-----|:----- |
| Class Name | GADVideoInterstitialAdapterFluct |
| Parameter | `GroupID`,`UnitID` |


```
GroupID: 1000104107
UnitID: 1000160561
```

の場合

```
1000104107,1000160561
```

と`Parameter`に入力してください。

### 広告の表示
[AdMobのガイド](https://developers.google.com/admob/ios/interstitial?hl=ja)を参照してください。

### 注意事項

以下のログが出力されている場合`GoogleMobileAdsMediationFluct`のファイルをターゲットに追加されていないので確認してください。

```
<Google> Cannot find Custom Event class named GADVideoInterstitialAdapterFluct.
```
