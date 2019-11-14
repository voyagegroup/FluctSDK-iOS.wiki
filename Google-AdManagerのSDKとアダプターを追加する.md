`GoogleMobileAdsMediationFluct`は`Google Mobile Ads SDK`(Google AdManagerのSDK)
の`7.42.2`以上を対象としているため`7.42.2`より古いのバージョンを使用している場合はアップデートしてください。

## CocoaPodsを利用して追加する

1. [スタートガイド](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/quick-start?hl=JA)を参照してGoogle Mobile Ads SDKを追加してください。

2. `Podfile`に`GoogleMobileAdsMediationFluct`を追加してください。
```ruby
pod 'GoogleMobileAdsMediationFluct'
```

3. コマンドラインでpod installを実行してください。
```
$ pod install
```

## 手動で追加する

1. [スタートガイド](https://developers.google.com/admob/ios/quick-start?hl=ja)を参照してGoogle Mobile Ads SDKを追加してください。

2. [リリースページ](https://github.com/voyagegroup/FluctSDK-iOS/releases/latest)より最新の`GoogleMobileAdsMediationFluct.zip`ファイルをダウンロードし解凍します。

3. ダウンロードしたカスタムイベントクラスをXcodeのプロジェクトナビゲータにドラッグ＆ドロップします。
