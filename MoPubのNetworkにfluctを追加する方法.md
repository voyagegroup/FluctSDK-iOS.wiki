## MoPub管理画面でカスタムイベントとしてfluctを登録する

[Networks Tab: Manage Mediation Networks | MoPub Publisher UI | MoPub Developers](https://developers.mopub.com/publishers/ui/networks/)にしたがって、CustomEventを登録していきます。

eCPM、GroupID、UnitIDは弊社担当営業にお問い合わせください。

### Custom SDK Networkの作成

![screenshot01](./img/mopub-custom-sdk-network-01.png)

[MoPub - Networks](https://app.mopub.com/networks)へ遷移して **Custom networks**セクションの**Custom SDK network**を選択します。

### Networkの設定

![screenshot02](./img/mopub-custom-sdk-network-02.png)

**Network name**は任意の値を入力してください。

### Default CPM

![screenshot03](./img/mopub-custom-sdk-network-03.png)

Nextボタンを押してください。

### Custom eventの値を設定する

![screenshot04](./img/mopub-custom-sdk-network-04.png)

各フォーマットに合わせて値を設定していきます。

Custom event class dataはjson形式で入力する必要があるので、間違いに気をつけてください

GroupIDとUnitIDは弊社担当営業にお問い合わせください。

| 種別 | format | Custom event class | Custom event class data |
|:-----|:-------|:------------------:|:-----------------------:|
| バナー | banner | FluctBannerCustomEvent | {"groupID": "グループID", "unitID": "ユニットID"} |
| レクタングル | Medium rectangle| FluctBannerCustomEvent | {"groupID": "グループID", "unitID": "ユニットID"} |
| 動画インタースティシャル | Fullscreen | FluctVideoInterstitialCustomEvent | {"groupID": "グループID", "unitID": "ユニットID"} |
| 動画リワード | Rewarded video | FluctRewardedVideoCustomEvent | {"groupID": "グループID", "unitID": "ユニットID"} |

上記の設定でNetworkの作成は完了です。

## 固定eCPMの設定

新しく作成したsegmentかすでに運用しているsegmentに対して新しく作成したnetworkが配信されるように設定を追加していきます。

### Segmentの新規作成

[MoPub - Segments](https://app.mopub.com/segments)画面から`Create Segment`ボタンを押します。

![screenshot05](./img/mopub-custom-sdk-network-05.png)

上記の画面に対して必要な値を入れてsaveボタンを押してください。

### 固定eCPMを入力して稼働させる

![screenshot06](./img/mopub-custom-sdk-network-06.png)

eCPMに適切な値を入れて、`Enabled`のswitchをonにすると`Status`が`Running`に変わります。

上記の設定で配信準備は完了です。