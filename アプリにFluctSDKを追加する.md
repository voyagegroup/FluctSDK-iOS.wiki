## CocoaPodsを利用して追加する

1. Podfileにポッドを追加してください。
```
pod 'FluctSDK'
```

2. コマンドラインでpod installを実行してください
```
$ pod install
```

## 手動で追加する
1. [FluctSDK.embeddedframeworkフォルダ](https://github.com/voyagegroup/FluctSDK-iOS/tree/master/FluctSDK.embeddedframework)をXCodeのプロジェクトにドラッグ＆ドロップしてインポートしてください。

2. 以下のフレームワークを追加してください。
  - AdSupport
  - AVFoundation
  - CoreMedia
  - CoreTelephony
  - SystemConfiguration
  - StoreKit
  - WebKit
  - libxml2

3. プロジェクトと広告を導入するTARGETSを選択し、
Build Settings の OtherLinkerFlagsに [-ObjC] を設定します。

![third](img/sdkfile-add3.png)<br>
