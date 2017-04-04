## バナー広告表示

バナー型の広告を表示します。<br>
バナー広告のサイズはデフォルトでは表示する端末のサイズに合わせてバナー広告を表示します。<br>
詳細は`Swift`の[バナー広告を画面サイズに合わせて拡大し広告表示](Swiftでのバナー広告実装#%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%82%92%E7%94%BB%E9%9D%A2%E3%81%AE%E3%82%B5%E3%82%A4%E3%82%BA%E3%81%AB%E5%90%88%E3%82%8F%E3%81%9B%E3%81%A6%E6%8B%A1%E5%A4%A7%E3%81%97%E5%BA%83%E5%91%8A%E8%A1%A8%E7%A4%BA%E6%8B%A1%E5%A4%A7%E3%83%90%E3%83%8A%E3%83%BC)を参照してください。

サンプルコード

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


貴社アプリのメディアIDは弊社担当営業にお問い合わせください。

広告サイズ変更（ビッグバナー用）サンプルコード

```objc
FSSBannerView *bannerView = [[FSSBannerView alloc] initWithFrame:CGRectMake(0, 0, 320, 100)];
[bannerView setMediaID:@"0000005618"];
[self.view addSubview:bannerView];
```

## コールバック関数の実装

バナー広告の各状態のコールバックを受け取ることが可能です。(任意）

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


バナー広告 コールバック（FSSBannerViewCallbackType）<br>
バナー広告の表示状態を通知します。通知される状態は下記の通りです。

| enum | enum string               | 詳細情報 |
|:----:|:--------------------------|:---------|
| 0    | FSSBannerViewCallbackTypeLoad           | 広告ロードの際に通知されます。|
| 1    | FSSBannerViewCallbackTypeTap            | 広告がタップされた際に通知されます。|
| 2    | FSSBannerViewCallbackTypeOffline        | 広告表示の際に圏外状態の際に通知されます。|
| 3    | FSSBannerViewCallbackTypeMediaIdError   | 設定されている**メディアID**が不正な際に通知されます。|
| 4    | FSSBannerViewCallbackTypeNoConfig       | 広告情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 5    | FSSBannerViewCallbackTypeGetConfigError | 広告設定情報が取得できなかった際に通知されます。<br>設定している**メディアID**を再度ご確認ください。|
| 6    | FSSBannerViewCallbackTypeNoAd           | 広告在庫がない場合に通知されます。|
| 7    | FSSBannerViewCallbackTypeLoadFinish     | 広告情報の読み込みが完了した際に通知されます。|
| 100  | FSSBannerViewCallbackTypeOtherError     | 上記以外のエラーの際に通知されます。|


## UITabBarController 及び UINavigationController のView にバナー広告を表示する場合

UINavigationControllerもしくはUITabViewControllerのviewに直接`addSubview`する場合は、<br>
UIViewController で表示する処理に加えて、下記のように `setRootViewController` メソッドを呼び出してください。<br>
上記以外の条件においてバナー広告を表示する場合は、 `setRootViewController` メソッドを呼び出す必要はありません。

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

## UITableViewCellにバナー広告を表示する場合

UITableViewCellにバナー広告を表示する場合、Cellの再利用時において広告の更新が行われません。<br>
Cellの再利用時に広告を更新したい場合、もしくは別のメディアIDを設定したい場合は `refreshBanner` メソッドを呼び出してください。<br>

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


## バナー広告を画面サイズに合わせて拡大し広告表示　（拡大バナー）

バナー広告を表示する端末サイズに合わせてバナー広告サイズを拡大することが可能です。<br>
コードからだけでなく、Storyboard 上からも拡大バナーを生成することが可能です。<br>
※ Storyboard から生成する方法の詳細は[Swift での実装手順](Swiftでのバナー広告実装)を参照してください。

```objc
#import "BannerViewController.h"

// FluctSDK をインポートします
@import FluctSDK;

@interface BannerViewController ()
// Storyboard で生成した FSSBannerView を表示したいViewController に紐付けます
@property (weak, nonatomic) IBOutlet FSSBannerView *IBBannerView;
@end

@implementation BannerViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // FSSBannerView を生成します
    FSSBannerView *bannerView = [[FSSBannerView alloc] initWithFrame:CGRectMake(0, 0, 320, 50)];
    // [FSSBannerView setMediaID:] を使用しメディア ID を設定します
    [bannerView setMediaID:@"0000005617"];
    [self.IBBannerView setMediaID:@"0000005617"];
    // self.view に追加します
    [self.view addSubview:bannerView];
}

@end
```


### FluctSDK v4.4.0 未満を使用している場合
**※ FluctBannerViewクラスは非推奨のため、FluctSDKを更新しFSSBannerViewクラスを使用してください。**
