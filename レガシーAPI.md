### :boom: 本APIの新規枠発行は停止しています。バナー/インステ広告の利用については弊社サポートにお問い合わせ下さい。

## レガシーバナーAPI

### バナー広告表示

バナー型の広告を表示します

バナー広告のサイズはデフォルトでは表示する端末のサイズに合わせてバナー広告を表示します

詳細は[バナー広告を画面サイズに合わせて拡大し広告表示](#バナー広告を画面サイズに合わせて拡大し広告表示拡大バナー)を参照してください

#### サンプルコード

<details open>
  <summary>Swift</summary>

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

</details>

<details>
  <summary>Objective-C</summary>

```objc
#import "ViewController.h"

// FluctSDK をインポートします
@import FluctSDK;

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    // 拡大させず指定したサイズ（320×50）で表示する場合, sizeAdjustをNOに設定しFSSBannerView を生成します
    FSSBannerView *bannerView = [[FSSBannerView alloc] initWithFrame:CGRectMake(0, 0, 320, 50) sizeAdjust:YES];
    // [FSSBannerView setMediaID:] を使用しメディアIDを設定します
    [bannerView setMediaID:@"0000005617"];
    // self.viewに追加します
    [self.view addSubview:bannerView];
}

@end
```

</details>

貴社アプリのメディアIDは弊社担当営業にお問い合わせください。

##### 広告サイズ変更（ビッグバナー用）サンプルコード

<details open>
  <summary>Swift</summary>

```swift
let bannerView = FSSBannerView.init(frame: CGRect(x: 0, y: 0, width: 320, height: 100))
bannerView.setMediaID("0000005618")
self.view.addSubview(bannerView)
```

</details>

<details>
  <summary>Objecitve-C</summary>

```objc
FSSBannerView *bannerView = [[FSSBannerView alloc] initWithFrame:CGRectMake(0, 0, 320, 100)];
[bannerView setMediaID:@"0000005618"];
[self.view addSubview:bannerView];
```

</details>

## コールバック関数の実装

バナー広告の各状態のコールバックを受け取ることが可能です。(任意）

#### ソースコード

<details open>
  <summary>Swift</summary>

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

</details>

<details>
  <summary>Objective-C</summary>

```objc
#import "ViewController.h"

@import FluctSDK;

// コールバックを受け取るためFSSBannerViewDelegateを採用します
@interface ViewController () <FSSBannerViewDelegate>

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    FSSBannerView *bannerView = [[FSSBannerView alloc] initWithFrame:CGRectMake(0, 0, 320, 50)];
    [bannerView setMediaID:@"0000005617"];
    // delegateを設定します
    banneriew.delegate = self;
    [self.view addSubview:bannerView];
}

// 下記のメソッドが呼ばれます。引数callbackTypeはFSSBannerViewCallbackTypeを参照してください
- (void)bannerView:(FSSBannerView *)bannerView callbackType:(FSSBannerViewCallbackType)callbackType {
    NSLog(@"%d", (int)callbackType);
}

@end
```

</details>

### バナー広告 コールバック（FSSBannerViewCallbackType）

バナー広告の表示状態を通知します。通知される状態は下記の通りです。

| enum | enum string (Objective-C / Swift)               | 詳細情報 |
|:----:|:--------------------------|:---------|
| 0    | FSSBannerViewCallbackTypeLoad / load | 広告ロードの際に通知されます。|
| 1    | FSSBannerViewCallbackTypeTap / tap | 広告がタップされた際に通知されます。|
| 2    | FSSBannerViewCallbackTypeOffline / offline | 広告表示の際に圏外状態の際に通知されます。|
| 3    | FSSBannerViewCallbackTypeMediaIdError / mediaIdError | 設定されている**メディアID**が不正な際に通知されます。|
| 4    | FSSBannerViewCallbackTypeNoConfig / noConfig | 広告情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 5    | FSSBannerViewCallbackTypeGetConfigError / getConfigError | 広告設定情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 6    | FSSBannerViewCallbackTypeNoAd / noAd | 広告在庫がない場合に通知されます。|
| 7    | FSSBannerViewCallbackTypeLoadFinish / loadFinish | 広告情報の読み込みが完了した際に通知されます。|
| 100  | FSSBannerViewCallbackTypeOtherError / otherError | 上記以外のエラーの際に通知されます。|


### UITabBarController 及び UINavigationController のView にバナー広告を表示する場合

`UINavigationController`もしくは`UITabViewController`のviewに直接`addSubview`する場合は`UIViewController`で表示する処理に加えて、下記のように `setRootViewController` メソッドを呼び出してください

上記以外の条件においてバナー広告を表示する場合は、 `setRootViewController` メソッドを呼び出す必要はありません

<details open>
  <summary>Swift</summary>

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

</details>

<details>
  <summary>Objective-C</summary>

```objc
#import "TabBarController.h"
@import FluctSDK;

@implementation TabBarController

- (void)viewDidLoad {
    [super viewDidLoad];
    FSSBannerView *bannerView = [[FSSBannerView alloc] initWithFrame:CGRectMake(0, 0, 320, 50)];
    [bannerView setMediaID:@"0000005617"];
    // 追加分
    [bannerView setRootViewController:self];
    [self.view addSubview:bannerView];
}

@end
```

</details>

### UITableViewCellにバナー広告を表示する場合

UITableViewCellにバナー広告を表示する場合、Cellの再利用時において広告の更新が行われません

Cellの再利用時に広告を更新したい場合、もしくは別のメディアIDを設定したい場合は `refreshBanner` メソッドを呼び出してください。

<details open>
  <summary>Swift</summary>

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

</details>

<details>
  <summary>Objective-C</summary>

```objc
#import "BannerTableViewCell.h"
#import "BannerTableViewController.h"
@import FluctSDK;

@interface BannerTableViewController ()
@end

@implementation BannerTableViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.estimatedRowHeight = 70;
}

- (NSInteger)tableView:(UITableView *)tableView
 numberOfRowsInSection:(NSInteger)section {
    return 30;
}

- (BannerTableViewCell *)tableView:(UITableView *)tableView
             cellForRowAtIndexPath:(NSIndexPath *)indexPath {

    // UITableViewCellのサブクラスBannerTableViewCellにFSSBannerViewのプロパティ(banner)を設定しています
    BannerTableViewCell *cell = [[BannerTableViewCell alloc] init];

    if (indexPath.row == 0) {
        cell = [tableView dequeueReusableCellWithIdentifier:@"banner"];
        [cell.banner setMediaID:(@"0000005617")];
    } else if (indexPath.row == 15) {
        // 再利用時に広告を更新する場合
        // ※ 広告の更新を行うごとに広告のインプレッションが発生します
        cell = [tableView dequeueReusableCellWithIdentifier:@"banner"];
        [cell.banner refreshBanner];
    } else if (indexPath.row == 29) {
        // 再利用時にメディアIDを変更する場合
        cell = [tableView dequeueReusableCellWithIdentifier:@"banner"];
        [cell.banner setMediaID:(@"0000005732")]; // 変更対象のメディアIDを設定してください
        [cell.banner refreshBanner];
    } else {
        cell = [tableView dequeueReusableCellWithIdentifier:@"other"];
    }

    return cell;
}
@end
```

</details>

### StoryboardでUIViewを設定して広告表示

StoryboardからUIViewで広告表示領域を確保して広告を表示することが可能です

表示したい領域にUIViewを設定します

![storyboard](img/storyboard.png)

設定したUIViewのCustom ClassにFSSBannerViewを設定します

![storyboard2](img/smart-banner-custom-class.png)

設定したUIViewに広告表示する実装を行います

<details open>
  <summary>Swift</summary>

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

</details>

<details>
  <summary>Objective-C</summary>

```objc
#import "BannerViewController.h"

// FluctSDK をインポートします
@import FluctSDK;

@interface BannerViewController ()
// Storyboard で生成した FSSBannerView を表示したいViewController に紐付けます
@property (weak, nonatomic) IBOutlet FSSBannerView *headerBanner;
@end

@implementation BannerViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // FSSBannerView.setMediaID() を使用しメディアIDを設定します
    [self.headerBanner setMediaID:@"0000005617"];
}

@end
```

</details>


### バナー広告を画面サイズに合わせて拡大し広告表示　（拡大バナー）

バナー広告を表示する端末サイズに合わせてバナー広告サイズを拡大することが可能です。

**例： iPhone6s Plus (414×768)**

#### Portrait モード

<div align="center">
<img src="img/smart-banner-portrait.png" />
</div>

#### Landscape モード

<div align="center">
<img src="img/smart-banner-landscape.png" />
</div>

#### ソースコード

<details open>
  <summary>Swift</summary>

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

</details>

#### FluctSDK v4.4.0 未満を使用している場合
**※ FluctBannerViewクラスは非推奨のため、FluctSDKを更新しFSSBannerViewクラスを使用してください。**

## レガシーインタースティシャルAPI

### インタースティシャル広告表示

インタースティシャル広告を表示します。

<details open>
  <summary>Swift</summary>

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

</details>

<details>
  <summary>Objective-C</summary>

```objc
#import "ViewController.h"

// FluctSDK をインポートします
@import FluctSDK;

@interface ViewController ()
// FSSInterstitialViewを保持するプロパティを追加します
@property (nonatomic, strong, readwrite) FSSInterstitialView *interstitialView;
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (IBAction)showInterstitial:(id)sender {
    // FSSInterstitialViewを生成します
    self.interstitialView = [[FSSInterstitialView alloc] init];
    // メディアIDを設定します。
    [self.interstitialView setMediaID: @"0000000108"];
    // -[FSSInterstitialView showInterstitialAd] を呼び出しインタースティシャル広告を表示します
    [self.interstitialView showInterstitialAd];
}

@end
```

</details>

弊社設定で表示率を設定することができます。表示率に関しては弊社担当営業にお問い合わせください。


### コールバック関数の実装

インタースティシャル広告の各状態のコールバックを受け取ることが可能です。

<details open>
  <summary>Swift</summary>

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
    func interstitialView(_ interstitialView: FSSInterstitialView!, callbackType: FSSInterstitialViewCallbackType) {
        print(callbackType)
    }
}
```

</details>

<details>
  <summary>Objective-C</summary>

```objc
#import "ViewController.h"

@import FluctSDK;

// コールバックを受け取るためFSSInterstitialViewDelegateを採用します
@interface ViewController () <FSSInterstitialViewDelegate>
@property (nonatomic, strong, readwrite) FSSInterstitialView *interstitialView;
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (IBAction)showInterstitial:(id)sender {
    self.interstitialView = [[FSSInterstitialView alloc] init];
    [self.interstitialView setMediaID: @"0000000108"];
    // delegateを設定します
    self.interstitialView.delegate = self;
    [self.interstitialView showInterstitialAd];
}

// 下記のメソッドが呼ばれます。引数callbackTypeはFSSInterstitialViewCallbackTypeを参照してください
- (void)interstitialView:(FSSInterstitialView *)interstitialView callbackType:(FSSInterstitialViewCallbackType)callbackType {
    NSLog(@"%ld", (long)callbackType);
}

@end
```

</details>


#### インタースティシャル広告 コールバック（FSSInterstitialViewCallbackType）

インタースティシャル広告の表示状態を通知します。通知される状態は下記の通りです。

| enum | enum string (Objective-C / Swift)                     | 詳細情報 |
|:----:|:--------------------------------|:---------|
| 0    | FSSInterstitialViewCallbackTypeShow / show           | 広告が表示された際に通知されます。|
| 1    | FSSInterstitialViewCallbackTypeTap / tap            | 広告がタップされた際に通知されます。<br>なお、広告がタップされた際はインタースティシャル広告は閉じられます|
| 2    | FSSInterstitialViewCallbackTypeClose / close          | 広告が閉じられた際に通知されます。|
| 3    | FSSInterstitialViewCallbackTypeCancel / cancel         | 広告表示が表示率に基づき表示されなかった際に通知されます。<br>表示率に関しては、弊社営業まで問い合わせください。|
| 4    | FSSInterstitialViewCallbackTypeOffline / offline        | 広告表示の際に圏外状態の際に通知されます。|
| 5    | FSSInterstitialViewCallbackTypeMediaIDError / mediaIDError   | 設定されている**メディアID**が不正な際に通知されます。|
| 6    | FSSInterstitialViewCallbackTypeNoConfig / noConfig       | **メディアID**に設定されてない際に通知されます。|
| 7    | FSSInterstitialViewCallbackTypeSizeError / sizeError      | 広告サイズが表示する端末サイズを超えた際に通知されます。|
| 8    | FSSInterstitialViewCallbackTypeGetConfigError / getConfigError | 広告情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 100  | FSSInterstitialViewCallbackTypeOtherError / otherError     | 上記以外のエラーの際に通知されます。<br>広告表示中に、同一インスタンスから広告表示要求が呼び出された際も通知されます。|


通常インタースティシャル広告はユーザー操作により非表示になりますが、明示的に非表示にすることも可能です。

<details open>
  <summary>Swift</summary>

```swift
override func willRotateToInterfaceOrientation(toInterfaceOrientation: UIInterfaceOrientation,
  duration: NSTimeInterval) {
      interstitialView?.dismissInterstitialAd()
}
```

</details>

<details>
  <summary>Objective-C</summary>

```objc
- (void)willRotateToInterfaceOrientation:(UIInterfaceOrientation)toInterfaceOrientation duration:(NSTimeInterval)duration {
    // 任意のタイミングで -[FSSInterstitialView dismissInterstitialAd] を呼び出しインタースティシャル広告を非表示にします。上記サンプルでは画面の回転時に非表示にしています
    [self.interstitialView dismissInterstitialAd];
}
```

</details>

任意のタイミングで FSSInterstitialView.dismissInterstitialAd() を呼び出しインタースティシャル広告を非表示にします。

上記サンプルでは画面の回転時に非表示にしています。

#### FluctSDK v4.4.0 未満を使用している場合

**※ FluctInterstitialViewクラスは非推奨のため、FluctSDKを更新しFSSInterstitialViewクラスを使用してください。**
