
## MoPub SDKを追加する

[Get Started with the MoPub SDK for iOS | MoPub iOS SDK | MoPub Developers](https://developers.mopub.com/publishers/ios/get-started/)を参照して`mopub-ios-sdk`を追加してください。

## CocoaPodsを利用して追加する

1. `Podfile`に`MoPubMediationAdapterFluct`を追加してください。

```
pod 'MoPubMediationAdapterFluct'
```

2. コマンドラインで `pod install` を実行してください。

```
$ pod install
```

## 手動で追加する

1. [リリースページ](https://github.com/voyagegroup/FluctSDK-iOS/releases/latest)より最新の`MoPubMediationAdapterFluct.zip`をダウンロードし解凍します。
2. ダウンロードしたカスタムイベントクラスをXcodeのプロジェクトナビゲータにドラッグ&ドロップします。