## インタースティシャル広告表示

インタースティシャル広告を表示します。

```swift
import UIKit
// FluctSDKをインポートします
import FluctSDK

class InterstitialViewController: UIViewController {
    // FSSInterstitialViewを保持するプロパティを追加します
    var interstitialView: FSSInterstitialView? = nil
      
    override func viewDidLoad() {
        super.viewDidLoad()
    }
      
    @IBAction func showInterstitial(sender: AnyObject) {
        // FSSIntersititialViewの生成とメディアIDの設定
        interstitialView = FSSInterstitialView(mediaID: "0000000108")
        // FSSInterstitialView.showInterstitialAd() を呼び出しインタースティシャル広告を表示します
        interstitialView?.showInterstitialAd()
    }
}
```


弊社設定で表示率を設定することができます。表示率に関しては弊社担当営業にお問い合わせください。


## コールバック関数の実装

インタースティシャル広告の各状態のコールバックを受け取ることが可能です。

```swift
import UIKit
import FluctSDK

// コールバックを受け取るためFSSInterstitialViewDelegateを採用します。
class InterstitialViewController: UIViewController, FSSInterstitialViewDelegate {
   
    var interstitialView: FSSInterstitialView? = nil
      
    override func viewDidLoad() {
        super.viewDidLoad()
    }

    @IBAction func showInterstitial(sender: AnyObject) {
        interstitialView = FSSInterstitialView(mediaID: "0000000108")
        // delegateを設定します。
        interstitialView?.delegate = self
        interstitialView?.showInterstitialAd()
    }

    //下記のメソッドが呼ばれます。引数callbackTypeはFSSInterstitialViewCallbackTypeを参照してください
    func interstitialView(interstitialView: FSSInterstitialView!, callbackType: FSSInterstitialViewCallbackType) {
        print(callbackType)
    }
}
```


インタースティシャル広告 コールバック（FSSInterstitialViewCallbackType）<br>
インタースティシャル広告の表示状態を通知します。通知される状態は下記の通りです。

| enum | enum string                     | 詳細情報 |
|:----:|:--------------------------------|:---------|
| 0    | FSSInterstitialViewCallbackTypeShow           | 広告が表示された際に通知されます。|
| 1    | FSSInterstitialViewCallbackTypeTap            | 広告がタップされた際に通知されます。<br>なお、広告がタップされた際はインタースティシャル広告は閉じられます|
| 2    | FSSInterstitialViewCallbackTypeClose          | 広告が閉じられた際に通知されます。|
| 3    | FSSInterstitialViewCallbackTypeCancel         | 広告表示が表示率に基づき表示されなかった際に通知されます。<br>表示率に関しては、弊社営業まで問い合わせください。|
| 4    | FSSInterstitialViewCallbackTypeOffline        | 広告表示の際に圏外状態の際に通知されます。|
| 5    | FSSInterstitialViewCallbackTypeMediaIDError   | 設定されている**メディアID**が不正な際に通知されます。|
| 6    | FSSInterstitialViewCallbackTypeNoConfig       | **メディアID**に設定されてない際に通知されます。|
| 7    | FSSInterstitialViewCallbackTypeSizeError      | 広告サイズが表示する端末サイズを超えた際に通知されます。|
| 8    | FSSInterstitialViewCallbackTypeGetConfigError | 広告情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 100  | FSSInterstitialViewCallbackTypeOtherError     | 上記以外のエラーの際に通知されます。<br>広告表示中に、同一インスタンスから広告表示要求が呼び出された際も通知されます。|


通常インタースティシャル広告はユーザー操作により非表示になりますが、明示的に非表示にすることも可能です。

```swift
override func willRotateToInterfaceOrientation(toInterfaceOrientation: UIInterfaceOrientation,
  duration: NSTimeInterval) {
      interstitialView?.dismissInterstitialAd()
}
```

任意のタイミングで FSSInterstitialView.dismissInterstitialAd() を呼び出しインタースティシャル広告を非表示にします。<br>
上記サンプルでは画面の回転時に非表示にしています。


### FluctSDK v4.4.0 未満を使用している場合
**※ FluctInterstitialViewクラスは非推奨のため、FluctSDKを更新しFSSInterstitialViewクラスを使用してください。**
