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

[FluctSDKフォルダ](https://github.com/voyagegroup/FluctSDK-iOS/tree/master/FluctSDK)配下のファイルを全て対象のプロジェクトに追加してください。

SDKファイル一式を利用するようにXcodeを設定してください。 <br>
プロジェクト内の任意のグループを右クリックし、ポップアップメニューより、「Add Files to …」を選択し、ファイル選択ダイアログを表示させます。

![first](img/sdkfile-add.png)<br>

ファイル選択ダイアログにて、SDKファイル一式が入ったFluctSDKフォルダを選択し、Addボタンをクリックします<br>

![second](img/sdkfile-add2.png)<br>

プロジェクトを選択し、広告を導入するTARGETSを選択。<br>
Build Settings の OtherLinkerFlagsに [-ObjC] を設定します。

![third](img/sdkfile-add3.png)<br>

