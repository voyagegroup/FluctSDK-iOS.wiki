## 動画リワード広告表示
動画リワード広告を表示します<br>

### 対応バージョン

* FluctSDK `4.7.0` 以降<br>
* iOS `7.0` 以降

### 接続アドネットワーク

* AppLovin
* maio
* nend
  * iOS8.1以降
* UnityAds

<br>

## SDKのインストール手順

[動画リワード広告の導入方法](動画リワード広告の導入方法)を参照してください

<br>

## 実装方法

#### 初期化及びデリゲート設定

```objc
[FSSRewardedVideo setDelegate:self];
```

#### 広告読み込み

```objc
FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];

// fluct_userという文字列を sha256 ハッシュ関数にかけた結果の
// e313cbbd0628f189fc60ced535b64c92726f3f8d1dd2e04aa20847ff332c8278 という文字列が
// fluctのサーバに送信されます
targeting.userID = @"fluct_user";

// targeting パラメータの設定は任意で、頂いたお問合わせの調査等で利用します。
[[FSSRewardedVideo sharedInstance] loadRewardedVideoWithGroupId:@"YOUR_GROUP_ID" unitId:@"YOUR_UNIT_ID" targeting:targeting];
```

##### loadRewardedVideoWithGroupIdメソッドの targeting パラメータについて

ユーザIDがセットされた `targeting` オブジェクトを `loadRewardedVideoWithGroupId` にセットすることで、<br>
fluctの広告ログにユーザIDのハッシュ値が一定期間保持されます。<br>
fluctへのお問い合わせ時に、ユーザIDあるいはユーザIDのハッシュ値をお渡しいただくことで、<br>
ユーザIDに紐付いたログの調査が可能となります。

##### 利用例

特定のユーザがアプリ内の報酬（リワード）を取得するために、動画リワード広告を視聴完了したが報酬が付与されなかった時など

<br>

#### 広告表示（再生）

```objc
if ([[FSSRewardedVideo sharedInstance] hasAdAvailableForGroupId:@"YOUR_GROUP_ID" unitId:@"YOUR_UNIT_ID"]) {
    [[FSSRewardedVideo sharedInstance] presentRewardedVideoAdForGroupId:@"YOUR_GROUP_ID" unitId:@"YOUR_UNIT_ID" fromViewController:self];
}
```

#### サンプル実装

```objc
#import "RewardedVideoViewController.h"
@import FluctSDK;

@interface RewardedVideoViewController () <FSSRewardedVideoDelegate>
@property (weak, nonatomic) IBOutlet UIButton *showButton;
@end

@implementation RewardedVideoViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // デリゲート設定
    [FSSRewardedVideo setDelegate:self];
}

- (IBAction)didTouchLoadAd:(id)sender {
    // 動画リワード広告の読み込み
   FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];
    targeting.userID = @"fluct_user";
    [[FSSRewardedVideo sharedInstance] loadRewardedVideoWithGroupId:YOUR_GROUP_ID unitId:YOUR_UNIT_ID targeting:targeting];
}

- (IBAction)didTouchShowAd:(id)sender {
    // 動画リワード広告が表示可能か確認
    if ([[FSSRewardedVideo sharedInstance] hasAdAvailableForGroupId:@"YOUR_GROUP_ID" unitId:@"YOUR_UNIT_ID"]) {
        // 動画リワード広告の表示
        [[FSSRewardedVideo sharedInstance] presentRewardedVideoAdForGroupId:@"YOUR_GROUP_ID" unitId:@"YOUR_UNIT_ID" fromViewController:self];
    }
}

#pragma mark FSSRewardedVideoDelegate

- (void)rewardedVideoDidLoadForGroupID:(NSString *)groupId unitId:(NSString *)unitId {
    NSLog(@"rewarded video ad did load");
    self.showButton.enabled = YES;
}

- (void)rewardedVideoShouldRewardForGroupID:(NSString *)groupId unitId:(NSString *)unitId {
    NSLog(@"should rewarded for app user");
    self.showButton.enabled = NO;
}

- (void)rewardedVideoDidFailToLoadForGroupId:(NSString *)groupId unitId:(NSString *)unitId error:(NSError *)error {
    // refs: error code list are FSSRewardedVideoError.h
    NSLog(@"rewarded video ad load failed. Because %@", error);
}

- (void)rewardedVideoWillAppearForGroupId:(NSString *)groupId unitId:(NSString *)unitId {
    NSLog(@"rewarded video ad will appear");
}

- (void)rewardedVideoDidAppearForGroupId:(NSString *)groupId unitId:(NSString *)unitId {
    NSLog(@"rewarded video ad did appear");
}

- (void)rewardedVideoWillDisappearForGroupId:(NSString *)groupId unitId:(NSString *)unitId {
    NSLog(@"rewarded video ad will disappear");
}

- (void)rewardedVideoDidDisappearForGroupId:(NSString *)groupId unitId:(NSString *)unitId {
    NSLog(@"rewarded video ad did disappear");
}

- (void)rewardedVideoDidFailToPlayForGroupId:(NSString *)groupId unitId:(NSString *)unitId error:(NSError *)error {
    // refs: error code list are FSSRewardedVideoError.h
    NSLog(@"rewarded video ad play failed. Because %@", error);
}

@end
```

貴社アプリのグループID, ユニットIDは弊社担当営業にお問い合わせください。

## コールバックメソッドについて

`FSSRewardedVideoDelegate` を使用して動画リワード広告の処理に関する通知を受け取ることが出来ます

### 広告読み込み完了

```objc
- (void)rewardedVideoDidLoadForGroupID:(NSString *)groupId unitId:(NSString *)unitId;
```

### 広告読み込み失敗

```objc
- (void)rewardedVideoDidFailToLoadForGroupId:(NSString *)groupId unitId:(NSString *)unitId error:(NSError *)error;
```

### 広告表示失敗

```objc
- (void)rewardedVideoDidFailToPlayForGroupId:(NSString *)groupId unitId:(NSString *)unitId error:(NSError *)error;
```

### 広告画面表示前

```objc
- (void)rewardedVideoWillAppearForGroupId:(NSString *)groupId unitId:(NSString *)unitId;
```

### 広告画面表示後

```objc
- (void)rewardedVideoDidAppearForGroupId:(NSString *)groupId unitId:(NSString *)unitId;
```

### 広告画面を閉じる前

```objc
- (void)rewardedVideoWillDisappearForGroupId:(NSString *)groupId unitId:(NSString *)unitId;
```

### 広告画面を閉じた後

```objc
- (void)rewardedVideoDidDisappearForGroupId:(NSString *)groupId unitId:(NSString *)unitId;
```

### リワード付与通知

```objc
- (void)rewardedVideoShouldRewardForGroupID:(NSString *)groupId unitId:(NSString *)unitId;
```

<br>

## エラーコードについて

Errorの詳細は`FSSRewardedVideoErrorCode`から確認できます<br>
Errorは`rewardedVideoDidFailToLoadForGroupId:` , `rewardedVideoDidFailToPlayForGroupId:` で通知されます

| enum  | enum string                               | 詳細情報 |
|:-----:|:------------------------------------------|:---------|
| -1000 | FSSRewardedVideoAdErrorTimeout                | fluctのサーバへの広告リクエストがタイムアウトした時に通知されます。|
| -1001 | FSSRewardedVideoAdErrorInitializeFailed       | SDKの初期化が失敗した時に通知されます。|
| -1002 | FSSRewardedVideoAdErrorLoadFailed             | 広告読み込みが失敗した時に通知されます。|
| -1003 | FSSRewardedVideoAdErrorNotReady               | 広告再生をコールしたが広告再生の準備が完了していない時に通知されます。|
| -1004 | FSSRewardedVideoAdErrorNoAds                  | 広告在庫がない場合に通知されます。|
| -1005 | FSSRewardedVideoAdErrorBadRequest             | 広告リクエスト時に指定するグループID, ユニットIDが適切でない時に通知されます。|
| -1006 | FSSRewardedVideoAdErrorPlayFailed             | 広告再生開始時に広告再生に失敗した時に通知されます。|
| -1007 | FSSRewardedVideoAdErrorWrongConfiguration     | FluctSDK-info.plistで全てのアドネットワークが広告配信停止設定になっているか、広告枠の設定に問題があり広告配信出来ない時に通知されます。|
| -1008 | FSSRewardedVideoAdErrorNotConnectedToInternet | 広告リクエスト時にインターネットに接続されていなかった場合に通知されます。|
| -1    | Unknown                                       | 上記以外のエラー時に通知されます。|

<br>

## 配信オプションについて

FluctSDKでは動画リワード広告の配信において下記のオプションを設定できます。

* テストモード
* デバッグモード
* アドネットワークの選択的配信

### 配信オプションの設定方法

* FluctSDK-iOSリポジトリのReleasesから [FluctSDK-info.plist](https://github.com/voyagegroup/FluctSDK-iOS/releases/lateste) をダウンロードして下さい
* ダウンロードしたFluctSDK-info.plistは `Copy Bundle Resources` に追加してください

<div align="center">
<img src="img/RewardedVideo/copy-bundle-resources.png" />
</div>

## テストモードについて

テストモードをONにすることで、テスト広告を表示確認することが出来ます

### 設定方法

`FluctSDK-info.plist` の `TestMode` を`YES` にすることでテストモードがONになります<br>
（本番リリース時にはテストモードをOFFに設定してください）

<br>

## デバッグモードについて

デバッグモードをONにすることで、詳細なログを出力することが出来ます

### 設定方法

`FluctSDK-info.plist` の `DebugMode` を`YES` にすることでデバッグモードがONになります<br>
（本番リリース時にはデバッグモードをOFFに設定してください）

<br>

### テストモード / デバッグモード対応アドネットワーク

| アドネットワーク | テストモード | デバッグモード |
|:----------------:|:------------:|:--------------:|
| AppLovin         | ◯            | -
| maio             | ◯            | -
| nend             | -            | -
| UnityAds         | ◯            | ◯

<br>

## アドネットワークの選択的配信について

動画リワード広告を配信するアドネットワークを制限することが出来ます

### 設定方法

`FluctSDK-info.plist` の `ActiveAdnetworks` にあるアドネットワークを `NO` にすることで、 `NO` に設定されたアドネットワークからは配信されないようになります。全てのアドネットワークが `NO` に設定されている場合は広告表示不可となり、`rewardedVideoDidFailToLoadForGroupID` コールバックメソッドが通知され、errorには `WrongConfiguration` が返ってきます

<br>

## FluctSDK-info.plistの設定例

* テストモードON
* デバッグモードOFF
* UnityAdsのみ配信する

上記設定を反映させるには`FluctSDK-info.plist`を下記のように設定します

<div align="center">
<img src="img/RewardedVideo/FluctSDK-info-plist-example.png" />
</div>

