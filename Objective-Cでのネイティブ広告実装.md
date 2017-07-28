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

```objc
#import "NativeViewController.h"

// FluctSDK をインポートします
@import FluctSDK;

@implementation NativeViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    FSSNativeView *nativeView = [[FSSNativeView alloc] initWithFrame:CGRectMake(0, 0, 320, 50) groupID: @"1000076934" unitID: @"1000115021"];
    // 広告リクエストを送ります
    [nativeView loadRequest];
    // self.viewに追加します
    [self.view addSubview:nativeView];
}

@end
```

貴社アプリのGroupID, UnitIDは弊社担当営業にお問い合わせください。


## コールバック関数の実装

ネイティブ広告の各状態のコールバックを受け取ることが可能です。(任意）

```objc
#import "NativeViewController.h"

@import FluctSDK;

// コールバックを受け取るためFSSNativeViewDelegateを採用します
@interface ViewController () <FSSNativeViewDelegate>

@end

@implementation NativeViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    FSSNativeView *nativeView = [[FSSNativeView alloc] initWithFrame:CGRectMake(0, 0, 320, 50) groupID: @"1000076934" unitID: @"1000115021"];
    // delegateを設定します
    nativeView.delegate = self;
    [nativeView loadRequest];
    [self.view addSubview:nativeView];
}

// 広告リクエストが正常に完了した時, FSSNativeViewがクリックされた時
// 下記のメソッドが呼ばれます。引数callbackTypeはFSSNativeViewCallbackTypeを参照してください
- (void)nativeView:(FSSNativeView *)nativeView callbackType:(FSSNativeViewCallbackType)callbackType {
    NSLog(@"%d", (int)callbackType);
}

// 広告リクエストにおいてエラーが発生した時
// 下記のメソッドが呼ばれます。引数callbackErrorTypeはFSSErrorTypeを参照してください
- (void)nativeView:(FSSNativeView *)nativeView callbackErrorType:(FSSErrorType)callbackErrorType {
    NSLog(@"%d", (int)callbackErrorType);
}

@end
```


ネイティブ広告 コールバック（`FSSNativeViewCallbackType`）<br>
バナー広告の表示状態を通知します。通知される状態は下記の通りです。


| enum | enum string               | 詳細情報 |
|:----:|:--------------------------|:---------|
| 0    | FSSNativeViewCallbackTypeLoadFinish     | 広告情報の読み込みが完了した際に通知されます。|
| 1    | FSSNativeViewCallbackTypeTap            | 広告がタップされた際に通知されます。|

Errorの詳細は`FSSErrorType`から取得できます

| enum | enum string               | 詳細情報 |
|:----:|:--------------------------|:---------|
| 0    | FSSErrorTypeNoAd           | 広告在庫がない場合に通知されます。|
| 1    | FSSErrorTypeBadRequest     | リクエストした際の広告情報が不適切な場合に通知されます。|
| 2    | FSSErrorTypeNetworkConnection     | ネットワークに未接続の場合に通知されます。|
| 3    | FSSErrorTypeServerError     | アドサーバで問題がある際に通知されます。 |
| 4    | FSSErrorTypeOther     | 上記以外のエラー時に通知されます。|


## UITableViewCellにネイティブ広告を表示

UITableViewCellにネイティブ広告を表示する場合, `FSSNativeTableViewCell` を利用すると<br>
cellの再利用時に広告を更新します

```objc
#import "BannerTableViewController.h"
@import FluctSDK;

@interface BannerTableViewController ()
// ネイティブ広告表示用のCustom Cellをプロパティとして宣言
@propety (nonatomic) FSSNativeTableViewCell *cell;
@end

@implementation NativeTableViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.estimatedRowHeight = 50;
    // storyboardで reuse identifierを設定しない場合に設定
    // [self.tableView registerClass:FSSNativeTableViewCell.class forCellReuseIdentifier:@"test"];
}

- (NSInteger)tableView:(UITableView *)tableView
 numberOfRowsInSection:(NSInteger)section {
    return 50;
}

- (BannerTableViewCell *)tableView:(UITableView *)tableView
             cellForRowAtIndexPath:(NSIndexPath *)indexPath {

    if (indexPath.row == 0) {
        self.cell = [tableView dequeueReusableCellWithIdentifier:@"native" forIndexPath:indexPath];
        [self.cell loadAdWithGroupID:@"1000076934" unitID:@"1000115021"];
    } else if (indexPath.row == 20) {
        // ※広告の更新を行うため広告のインプレッションが発生します
        self.cell = [tableView dequeueReusableCellWithIdentifier:@"native" forIndexPath:indexPath];
        [self.cell loadAdWithGroupID:@"1000076934" unitID:@"1000115021"];
    } else {
        UITableViewCell *otherCell = [tableView dequeueReusableCellWithIdentifier:@"other"];
        return otherCell;
    }
    return self.cell;
}

@end
```

## サンプルのグループID, ユニットIDで広告が表示されない場合

端末の言語設定が `日本語` 以外になっていないかご確認下さい
言語設定が `日本語` に設定されていないとサンプルのIDは表示されません。
