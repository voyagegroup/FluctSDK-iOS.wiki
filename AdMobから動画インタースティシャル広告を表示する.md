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
