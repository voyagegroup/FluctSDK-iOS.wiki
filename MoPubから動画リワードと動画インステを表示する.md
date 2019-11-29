## 動画リワードの表示

### 広告表示

[Rewarded Video Ads | MoPub iOS SDK | MoPub Developers](https://developers.mopub.com/publishers/ios/rewarded-video/)を参照してください。

### ログ

もしカスタムイベントがしっかり動作した場合、以下のようなログがMoPubから出力されます。

```
[MoPub][MPRewardedVideoAdManager] Rewarded video ad is fetching ad type: custom
[MoPub][MPRewardedVideoAdapter] Looking for custom event class named FluctRewardedVideoCustomEvent.
[MoPub][FluctRewardedVideoCustomEvent] Adapter FluctRewardedVideoCustomEvent attempting to load ad
```

上記のログが出ていない場合はNetworkの設定に不備があるので[MoPubのNetworkにfluctを追加する方法](MoPubのNetworkにfluctを追加する方法)を参考に値の確認をお願いします。

### 選択オプションの設定

FluctSDKの[動画リワード広告を表示する#配信オプションの設定方法](動画リワード広告を表示する#配信オプションの設定方法)の昨日をMoPubから使用できます。

<details open>
    <summary>Swift</summary>

```swift
let settings = FSSRewardedVideoSetting.default
settings.isDebugMode = true
settings.isTestMode = false
// テストでmintegral以外配信しない場合のサンプル
// 配信テストの用途でご使用ください 
settings.activation.isAdColonyActivated = false
settings.activation.isMaioActivated = false
settings.activation.isNendActivated = false
settings.activation.isFluctActivated = false
settings.activation.isTapjoyActivated = false
settings.activation.isAdCorsaActivated = false
settings.activation.isAppLovinActivated = false
settings.activation.isUnityAdsActivated = false
settings.activation.isMintegralActivated = true
let mediationSettings = FluctInstanceMediationSettings()
mediationSettings.setting = settings
MPRewardedVideo.loadAd(withAdUnitID: "MoPub AdUnit ID", withMediationSettings: [mediationSettings])
```
</details>

<details>
    <summary>Objective-C</summary>

```objc
FSSRewardedVideoSetting *setting = FSSRewardedVideoSetting.defaultSetting;
setting.debugMode = YES;
setting.testMode = NO;
setting.activation.adColonyActivated = NO;
setting.activation.maioActivated = NO;
setting.activation.nendActivated = NO;
setting.activation.fluctActivated= NO;
setting.activation.tapjoyActivated = NO;
setting.activation.adCorsaActivated = NO;
setting.activation.appLovinActivated = NO;
setting.activation.unityAdsActivated = NO;
setting.activation.mintegralActivated = NO;
FluctInstanceMediationSettings *mediationSettings = [FluctInstanceMediationSettings new];
mediationSettings.setting = setting;
[MPRewardedVideo loadRewardedVideoAdWithAdUnitID:@"MoPub AdUnit ID" withMediationSettings:@[mediationSettings]];
```
</details>

その他のオプションについては[動画リワード広告を表示する#配信オプションの設定方法](動画リワード広告を表示する#配信オプションの設定方法)を参照ください。


## 動画インタースティシャル広告の表示

### 広告表示

[Interstitial Ads | MoPub iOS SDK | MoPub Developers](https://developers.mopub.com/publishers/ios/interstitial/)を参照してください。

### ログ

もしカスタムイベントがしっかり動作した場合、以下のようなログがMoPubから出力されます。

```
[MoPub][MPInterstitialAdManager] Interstitial ad view is fetching ad type: custom
[MoPub][MPInterstitialCustomEventAdapter] Looking for custom event class named FluctVideoInterstitialCustomEvent.
[MoPub][FluctVideoInterstitialCustomEvent] Adapter FluctVideoInterstitialCustomEvent attempting to load ad
```

上記のログが出ていない場合はNetworkの設定に不備があるので[MoPubのNetworkにfluctを追加する方法](MoPubのNetworkにfluctを追加する方法)を参考に値の確認をお願いします。