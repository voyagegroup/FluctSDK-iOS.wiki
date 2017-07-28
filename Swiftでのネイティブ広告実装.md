## ネイティブ広告表示
ネイティブ広告を表示します<br>
ネイティブ広告ではアプリのコンテンツに馴染んだ広告表示が可能です。<br>

fluctのネイティブ広告は、SSP側でデザインを制作する仕様となっております。<br>

営業担当からご案内させていただくデザイン仕様書にご記入いただけましたら<br>
弊社デザイン制作チームが対応させていただきます

### 対応バージョン

* FluctSDK `5.0.0` 以降<br>
* iOS `7.0` 以降

## 実装方法

サンプルコード

```swift
import UIKit
// FluctSDK をインポートします
import FluctSDK

class NativeViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()

        // FSSNativeView を生成します
        // 生成の際にサイズ, GroupID, UnitIDを指定します
        let nativeView = FSSNativeView.init(frame: CGRect.init(x: 0, y: 0, width: 320, height: 50), groupID: "1000076934", unitID: "1000115021")
        // 広告リクエストを送ります
        nativeView.loadRequest()
        // self.viewに追加します
        self.view.addSubview(nativeView)
    }
}
```
貴社アプリのGroupID, UnitIDは弊社担当営業にお問い合わせください。


## コールバック関数の実装

ネイティブ広告の各状態のコールバックを受け取ることが可能です。(任意）

```swift
import UIKit
import FluctSDK

// コールバックを受け取るためFSSNativeViewDelegateを採用します
class NativeViewController: UIViewControlleri, FSSNativeViewDelegate {
    override func viewDidLoad() {
        super.viewDidLoad()

        let nativeView = FSSNativeView.init(frame: CGRect.init(x: 0, y: 0, width: 320, height: 50), groupID: "1000076934", unitID: "1000115021")
        // delegateを設定します
        nativeView.delegate = self
        nativeView.loadRequest()
        self.view.addSubview(nativeView)
    }

    // 広告リクエストが正常に完了した時, FSSNativeViewがクリックされた時
    // 下記のメソッドが呼ばれます。引数callbackTypeはFSSNativeViewCallbackTypeを参照してください
    func nativeView(_: FSSNativeView, callbackType: FSSNativeViewCallbackType) {
        print(callbackType)
    }

    // 広告リクエストにおいてエラーが発生した時
    // 下記のメソッドが呼ばれます。引数callbackErrorTypeはFSSErrorTypeを参照してください
    func nativeView(_: FSSNativeView, callbackErrorType: FSSErrorType) {
        print(callbackErrorType)
    }
}
```


ネイティブ広告 コールバック（`FSSNativeViewCallbackType`）<br>
バナー広告の表示状態を通知します。通知される状態は下記の通りです。

| enum | enum string               | 詳細情報 |
|:----:|:--------------------------|:---------|
| 0    | loadFinish     | 広告情報の読み込みが完了した際に通知されます。|
| 1    | tap            | 広告がタップされた際に通知されます。|

Errorの詳細は`FSSErrorType`から取得できます

| enum | enum string               | 詳細情報 |
|:----:|:--------------------------|:---------|
| 0    | noAd           | 広告在庫がない場合に通知されます。|
| 1    | badRequest     | リクエストした際の広告情報が不適切な場合に通知されます。|
| 2    | networkConnection     | ネットワークに未接続の場合に通知されます。|
| 3    | serverError     | アドサーバで問題がある際に通知されます。|
| 4    | other     | 上記以外のエラー時に通知されます。|

## UITableViewCellにネイティブ広告を表示

UITableViewCellにネイティブ広告を表示する場合, `FSSNativeTableViewCell` を利用すると<br>
cellの再利用時に広告を更新します

Storyboardで設定したcellをreuseする場合は, UITableViewCellのCustom Classを `FSSNativeTableViewCell` に設定し, 
reuseIdentifierを設定して下さい。

![native-class](img/native-custom-cell.png)

```swift
import UIKit
import FluctSDK

class NativeTableViewController: UITableViewController {

    var cell: FSSNativeTableViewCell!

    override func viewDidLoad() {
        super.viewDidLoad()
        self.tableView.estimatedRowHeight = 50
       // storyboardで reuse identifierを設定しない場合に設定
       // self.tableView.register(FSSNativeTableViewCell.self, forCellReuseIdentifier: "test")
    }

    override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return 50
    }

    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        if indexPath.row == 0 {
            cell = tableView.dequeueReusableCell(withIdentifier: "native", for: indexPath) as! FSSNativeTableViewCell
            cell.loadAd(withGroupID: "1000076934", unitID: "1000115021")
        } else if indexPath.row == 20 {
            // ※広告の更新を行うため広告のインプレッションが発生します
            cell = tableView.dequeueReusableCell(withIdentifier: "native", for: indexPath) as! FSSNativeTableViewCell
            cell.loadAd(withGroupID: "1000076934", unitID: "1000115021")
        } else {
            let otherCell: UITableViewCell = tableView.dequeueReusableCell(withIdentifier: "other", for: indexPath)
            return otherCell
        }
        return cell
    }
}
```

## StoryboardでFSSNativeViewを設定して広告表示

StoryboardからUIViewで広告表示領域を確保して広告を表示することが可能です。

表示したい領域にUIViewを設定します。

設定したUIViewのCustom ClassにFSSNativeViewを設定します。

![native-class](img/native-custom-class.png)

設定したUIViewに広告表示する実装を行います。

```swift
import UIKit
import FluctSDK

class FooterNativeViewController: UIViewController {

    // Storyboardから対象のファイルに設定したUIViewを紐付けます
    @IBOutlet weak var nativeView: FSSNativeView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // FSSNativeView.setGroupID() を使用しGroupID, UnitIDを設定します
        nativeView.setGroupID("1000076934", unitID: "1000115021")
        nativeView.loadRequest()
    }
}
```

## サンプルのグループID, ユニットIDで広告が表示されない場合

端末の言語設定が `日本語` 以外になっていないかご確認下さい
言語設定が `日本語` に設定されていないとサンプルのIDは表示されません。
