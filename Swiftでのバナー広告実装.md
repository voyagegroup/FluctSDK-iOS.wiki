## バナー広告表示

バナー型の広告を表示します。<br>
バナー広告のサイズはデフォルトでは表示する端末のサイズに合わせてバナー広告を表示します。<br>
詳細は下記の[バナー広告を画面サイズに合わせて拡大し広告表示](Swiftでのバナー広告実装#%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%82%92%E7%94%BB%E9%9D%A2%E3%81%AE%E3%82%B5%E3%82%A4%E3%82%BA%E3%81%AB%E5%90%88%E3%82%8F%E3%81%9B%E3%81%A6%E6%8B%A1%E5%A4%A7%E3%81%97%E5%BA%83%E5%91%8A%E8%A1%A8%E7%A4%BA%E6%8B%A1%E5%A4%A7%E3%83%90%E3%83%8A%E3%83%BC)を参照してください。

サンプルコード

```swift
import UIKit
// FluctSDK をインポートします
import FluctSDK

class BannerViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()

        // 拡大させず指定したサイズ（320×50）で表示する場合, sizeAdjustをfalseに設定しFSSBannerView を生成します
        // 下記のサンプルコードではsizeAdjustを明示的にtrueにしていますが、指定しない場合でもデフォルトでtrueになります
        let bannerView = FSSBannerView.init(frame: CGRect(x: 0, y: 0, width: 320, height: 50), sizeAdjust: true)
        // FSSBannerView.setMediaID() を使用しメディアIDを設定します
        bannerView.setMediaID("0000005617")
        // self.viewに追加します
        self.view.addSubview(bannerView)
    }
}
```


貴社アプリのメディアIDは弊社担当営業にお問い合わせください。

広告サイズ変更（ビッグバナー用）サンプルコード

```swift
let bannerView = FSSBannerView.init(frame: CGRect(x: 0, y: 0, width: 320, height: 100))
bannerView.setMediaID("0000005618")
self.view.addSubview(bannerView)
```

## コールバック関数の実装

バナー広告の各状態のコールバックを受け取ることが可能です。(任意）

```swift
import UIKit
import FluctSDK

// コールバックを受け取るためFSSBannerViewDelegateを採用します
class BannerViewController: UIViewController, FSSBannerViewDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()

        let bannerView = FSSBannerView.init(frame: CGRect(x: 0, y: 0, width: 320, height: 50))
        bannerView.setMediaID("0000005617")
        // delegateを設定します
        bannerView.delegate = self
        self.view.addSubview(bannerView)
    }

    // 下記のメソッドが呼ばれます。引数callbackTypeはFSSBannerViewCallbackTypeを参照してください
    func bannerView(_ bannerView: FSSBannerView, callbackType: FSSBannerViewCallbackType) {
        print(callbackType)
    }
}
```


バナー広告 コールバック（FSSBannerViewCallbackType）<br>
バナー広告の表示状態を通知します。通知される状態は下記の通りです。

| enum | enum string               | 詳細情報 |
|:----:|:--------------------------|:---------|
| 0    | load           | 広告ロードの際に通知されます。|
| 1    | tap            | 広告がタップされた際に通知されます。|
| 2    | offline        | 広告表示の際に圏外状態の際に通知されます。|
| 3    | mediaIdError   | 設定されている**メディアID**が不正な際に通知されます。|
| 4    | noConfig       | 広告情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 5    | getConfigError | 広告設定情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 6    | noAd           | 広告在庫がない場合に通知されます。|
| 7    | loadFinish     | 広告情報の読み込みが完了した際に通知されます。|
| 100  | otherError     | 上記以外のエラーの際に通知されます。|


## UITabBarController及びUINavigationControllerのViewにバナー広告を表示する場合

UINavigationControllerもしくはUITabViewControllerのviewに直接`addSubview`する場合は、<br>
UIViewController で表示する処理に加えて、下記のように `setRootViewController` メソッドを呼び出してください。<br>
上記以外の条件においてバナー広告を表示する場合は、 `setRootViewController` メソッドを呼び出す必要はありません。

```swift
import UIKit
import FluctSDK

class TabBarController: UITabBarController {
    override func viewDidLoad() {
        super.viewDidLoad()

        let bannerView = FSSBannerView.init(frame: CGRect(x: 0, y: 0, width: 320, height: 50))
        bannerView.setMediaID("0000005617")
        // 追加分
        bannerView.setRootViewController(self)
        self.view.addSubview(bannerView)
    }
}
```

## UITableViewCellにバナー広告を表示する場合

UITableViewCellにバナー広告を表示する場合、Cellの再利用時において広告の更新が行われません。<br>
Cellの再利用時に広告を更新したい場合、もしくは別のメディアIDを設定したい場合は `refreshBanner` メソッドを呼び出してください。<br>

```swift
import UIKit
import FluctSDK

class BannerTableViewController: UITableViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        self.tableView.estimatedRowHeight = 70
    }

    override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return 30
    }

    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> BannerTableViewCell {

        // UITableViewCellのサブクラスBannerTableViewCellにFSSBannerViewのプロパティ(banner)を設定しています
        var cell: BannerTableViewCell!

        if (indexPath.row == 0) {
            cell = tableView.dequeueReusableCell(withIdentifier: "banner", for: indexPath) as! BannerTableViewCell
            cell.banner.setMediaID("0000005617")
        } else if (indexPath.row == 15) {
            // 再利用時に広告を更新する場合
            // ※ 広告の更新を行うごとに広告のインプレッションが発生します
            cell = tableView.dequeueReusableCell(withIdentifier: "banner", for: indexPath) as! BannerTableViewCell
            cell.banner.refreshBanner()
        } else if (indexPath.row == 29) {
            // 再利用時にメディアIDを変更する場合
            cell = tableView.dequeueReusableCell(withIdentifier: "banner", for: indexPath) as! BannerTableViewCell
            cell.banner.setMediaID("0000005732") // 変更対象のメディアIDを設定してください
            cell.banner.refreshBanner()
        } else {
            cell = tableView.dequeueReusableCell(withIdentifier: "other", for: indexPath) as! BannerTableViewCell
        }

        return cell
    }
}
```

## StoryboardでUIViewを設定して広告表示

StoryboardからUIViewで広告表示領域を確保して広告を表示することが可能です。

表示したい領域にUIViewを設定します。

![storyboard](img/storyboard.png)

設定したUIViewのCustom ClassにFSSBannerViewを設定します。

![storyboard2](img/smart-banner-custom-class.png)

設定したUIViewに広告表示する実装を行います。

```swift
import UIKit
// FluctSDK をインポートします
import FluctSDK

class ManyBannerViewController: UIViewController {

    // Storyboardから対象のファイルに設定したUIViewを紐付けます
    @IBOutlet weak var headerBanner: FSSBannerView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // FSSBannerView.setMediaID() を使用しメディアIDを設定します
        headerBanner.setMediaID("0000005617")
    }
}
```



## バナー広告を画面のサイズに合わせて拡大し広告表示（拡大バナー）
バナー広告を表示する端末のサイズに合わせてバナー広告のサイズを拡大することが可能です。<br>
例： iPhone6s Plus (414×768)<br>

### Portrait モード
<div align="center">
<img src="img/smart-banner-portrait.png" />
</div>

### Landscape モード
<div align="center">
<img src="img/smart-banner-landscape.png" />
</div>

### 拡大バナーの生成

```swift
import UIKit
// FluctSDK をインポートします
import FluctSDK

class ManyBannerViewController: UIViewController, FSSBannerViewDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        // FSSBannerViewを生成します
        let bannerView = FSSBannerView.init(frame: CGRect(x: 0, y: 0, width: 320, height: 50))
        bannerView.delegate = self
        // FSSBannerView.setMediaID() を使用しメディアIDを設定します
        bannerView.setMediaID("0000005617")
        // self.viewに追加します
        self.view.addSubview(bannerView)
    }
}
```


### Storyboardから拡大バナー広告を生成

1. 表示したいViewControllerにUIViewを設定します。
1. UIViewのCustom Classに**FSSBannerView**を設定します。
1. UIViewのsizeAdjustを**ON**に設定します。（**デフォルト**はONの設定になっています）
1. UIViewに制約を設定します。
1. 表示するViewControllerにUIViewを紐付け、メディアIDを設定します。

#### 手順2
![smart-banner-custom-class](img/smart-banner-custom-class.png)<br>

#### 手順3
<div align="center">
<img src="img/smart-banner-adjust-flag.png" />
</div>

#### 手順4
Autolayout 制約は下記の設定を行ってください。

##### Example
1. Width = **320**
1. Height = **50**  （ビッグバナーの場合： **100**）
1. Align Center X
1. Bottom or Top (表示したい位置の値を設定してください。)

**※ Width, Heightの制約を上記の固定値で設定していない場合、拡大されないので必ず設定してください**

#### 手順5
```swift
import UIKit
// FluctSDK をインポートします
import FluctSDK

class ManyBannerViewController: UIViewController {
    // Storyboardから対象のファイルに設定したUIViewを紐付けます
    @IBOutlet weak var IBBannerView: FSSBannerView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // FSSBannerView.setMediaID() を使用しメディアIDを設定します
        IBBannerView.setMediaID("0000005617")
    }
}
```


### FluctSDK v4.4.0 未満を使用している場合
**※ FluctBannerViewクラスは非推奨のため、FluctSDKを更新しFSSBannerViewクラスを使用してください。**
