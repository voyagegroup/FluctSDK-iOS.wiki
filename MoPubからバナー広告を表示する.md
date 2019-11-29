## バナー広告の表示

### 広告表示

[Banner Ads | MoPub iOS SDK | MoPub Developers](https://developers.mopub.com/publishers/ios/banner/)を参照してください。

### ログ

もしカスタムイベントがしっかり動作した場合、以下のようなログがMoPubから出力されます。

```
[MoPub][MPBannerAdManager] Banner ad view is fetching ad type: custom
[MoPub][MPBannerCustomEventAdapter] Looking for custom event class named FluctBannerCustomEvent.
[MoPub][FluctBannerCustomEvent] Adapter FluctBannerCustomEvent attempting to load ad
```

上記のログが出ていない場合はNetworkの設定に不備があるので[MoPubのNetworkにfluctを追加する方法](MoPubのNetworkにfluctを追加する方法)を参考に値の確認をお願いします。