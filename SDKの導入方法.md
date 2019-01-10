### CocoaPodsを利用して追加する場合

Podfileを開いて下記を追加
```
pod 'FluctSDK'
```

コマンドラインでpod installを実行してください
```
$ pod install
```

CocoaPodsによって作られた.xcworkspaceファイルを開いてください


### 手動で追加する場合

[FluctSDK.embeddedframeworkフォルダ](https://github.com/voyagegroup/FluctSDK-iOS/tree/master/FluctSDK.embeddedframework)をXCodeのプロジェクトにドラッグ＆ドロップしてインポートしてください。

プロジェクトを選択し、広告を導入するTARGETSを選択。<br>
Build Settings の OtherLinkerFlagsに [-ObjC] を設定します。

![third](img/sdkfile-add3.png)<br>
