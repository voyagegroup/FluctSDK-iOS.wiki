## 動画リワード広告表示
動画リワード広告を表示します

### 対応バージョン

* FluctSDK `4.7.0` 以降

### 接続アドネットワーク

* AppLovin
* maio
* nend
* UnityAds
* Tapjoy
* AdColony
* AdCorsa
* Mintegral

## SDKのインストール手順

[動画リワード広告の導入方法](動画リワード広告の導入方法)を参照してください

## 実装方法

#### 初期化及びデリゲート設定

```objc
FSSRewardedVideo.sharedInstance.delegate = self;
```

#### 広告読み込み

```objc
FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];
targeting.userID = @"APP_USER_ID";

// targeting パラメータの設定は任意で、頂いたお問合わせの調査等で利用します。
[FSSRewardedVideo.sharedInstance loadRewardedVideoWithGroupId:@"1000085420" unitId:@"1000127865" targeting:targeting];
```

##### loadRewardedVideoWithGroupIdメソッドの targeting パラメータについて

アプリのユーザIDがセットされた `targeting` オブジェクトを `loadRewardedVideoWithGroupId` にセットすることで、<br>
fluctの広告ログにアプリのユーザIDのハッシュ値が一定期間保持されます。<br>
fluctへのお問い合わせ時に、アプリのユーザIDあるいはアプリのユーザIDのハッシュ値をお渡しいただくことで、<br>
ユーザIDに紐付いたログの調査が可能となります。

##### 利用イメージ

<div align="center">
<img src="img/RewardedVideo/fluct-support-from-userid.png" />
</div>

#### 広告表示（再生）

```objc
if ([FSSRewardedVideo.sharedInstance hasAdAvailableForGroupId:@"1000085420" unitId:@"1000127865"]) {
    [FSSRewardedVideo.sharedInstance presentRewardedVideoAdForGroupId:@"1000085420" unitId:@"1000127865" fromViewController:self];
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
    FSSRewardedVideo.sharedInstance.delegate = self;
}

- (IBAction)didTouchLoadAd:(id)sender {
    // 動画リワード広告の読み込み
    FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];
    targeting.userID = @"fluct_user";
    [FSSRewardedVideo.sharedInstance loadRewardedVideoWithGroupId:1000085420 unitId:1000127865 targeting:targeting];
}

- (IBAction)didTouchShowAd:(id)sender {
    // 動画リワード広告が表示可能か確認
    if ([FSSRewardedVideo.sharedInstance hasAdAvailableForGroupId:@"1000085420" unitId:@"1000127865"]) {
        // 動画リワード広告の表示
        [FSSRewardedVideo.sharedInstance presentRewardedVideoAdForGroupId:@"1000085420" unitId:@"1000127865" fromViewController:self];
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

## エラーコードについて

Errorの詳細は`FSSRewardedVideoErrorCode`から確認できます<br>
Errorは`rewardedVideoDidFailToLoadForGroupId:` , `rewardedVideoDidFailToPlayForGroupId:` で通知されます

| enum  | enum string                                   | 詳細情報                                                                                                                                |
| :---: | :-------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| -1000 | FSSRewardedVideoAdErrorTimeout                | fluctのサーバへの広告リクエストがタイムアウトした時に通知されます。                                                                     |
| -1001 | FSSRewardedVideoAdErrorInitializeFailed       | SDKの初期化が失敗した時に通知されます。                                                                                                 |
| -1002 | FSSRewardedVideoAdErrorLoadFailed             | 広告読み込みが失敗した時に通知されます。                                                                                                |
| -1003 | FSSRewardedVideoAdErrorNotReady               | 広告再生をコールしたが広告再生の準備が完了していない時に通知されます。                                                                  |
| -1004 | FSSRewardedVideoAdErrorNoAds                  | 広告在庫がない場合に通知されます。                                                                                                      |
| -1005 | FSSRewardedVideoAdErrorBadRequest             | 広告リクエスト時に指定するグループID, ユニットIDが適切でない時に通知されます。                                                          |
| -1006 | FSSRewardedVideoAdErrorPlayFailed             | 広告再生開始時に広告再生に失敗した時に通知されます。                                                                                    |
| -1007 | FSSRewardedVideoAdErrorWrongConfiguration     | FluctSDK-info.plistで全てのアドネットワークが広告配信停止設定になっているか、広告枠の設定に問題があり広告配信出来ない時に通知されます。 |
| -1008 | FSSRewardedVideoAdErrorNotConnectedToInternet | 広告リクエスト時にインターネットに接続されていなかった場合に通知されます。                                                              |
|  -1   | Unknown                                       | 上記以外のエラー時に通知されます。                                                                                                      |

## ターゲティングについて
FluctSDKではユーザーの属性をターゲティングに利用することができます。

### 性別
```objc
FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];
targeting.gender = FSSGenderMale;

[FSSRewardedVideo.sharedInstance loadRewardedVideoWithGroupId:@"1000085420" unitId:@"1000127865" targeting:targeting];
```

#### FSSGender

| enum  | enum string      | 詳細情報 |
| :---: | :--------------- | :------- |
|   0   | FSSGenderUnknown | 不明     |
|   1   | FSSGenderMale    | 男性     |
|   2   | FSSGenderFemale  | 女性     |

### 生年月日/年齢
```objc
FSSAdRequestTargeting *targeting = [FSSAdRequestTargeting new];

//ageまたはbirthdayを設定してください。
targeting.age = 30;

NSDateComponents *components = [NSDateComponents new];
components.year = 1988;
components.month = 1;
components.day = 1;
targeting.birthday = [[[NSCalendar alloc] initWithCalendarIdentifier:NSCalendarIdentifierGregorian] dateFromComponents:components];

[FSSRewardedVideo.sharedInstance loadRewardedVideoWithGroupId:@"1000085420" unitId:@"1000127865" targeting:targeting];
```

## 配信オプションについて

FluctSDKでは動画リワード広告の配信において下記のオプションを設定できます。

* テストモード
* デバッグモード
* アドネットワークの選択的配信

### 配信オプションの設定方法

広告取得を行う前に以下の設定を行うことで配信オプションを設定することができます。

```objc
// 1. 全てのアドネットワークが配信可・デバッグ/テストモードがOFFのデフォルト設定を取得する
FSSRewardedVideoSetting *setting = FSSRewardedVideoSetting.defaultSetting;

// 2. 配信不可のアドネットワーク、デバッグ/テストモードの設定を変更する
setting.activation.adCorsaActivated = NO;
setting.activation.nendActivated = NO;
setting.activation.tapjoyActivated = NO;
setting.testMode = YES;
setting.debugMode = YES;

// 3. `FSSRewardedVideo.sharedInstance`の`setting`プロパティにセットする
FSSRewardedVideo.sharedInstance.setting = setting;
```

## テストモードについて

`FSSRewardedVideoSetting` の `testMode` を `YES` にすることでテストモードがONになり、テスト広告を表示確認することが出来ます。
（本番リリース時にはテストモードをOFFに設定してください）

## デバッグモードについて

`FSSRewardedVideoSetting` の `debugMode` を `YES` にすることでデバッグモードがONになり、詳細なログを出力することが出来ます。
（本番リリース時にはデバッグモードをOFFに設定してください）

### テストモード / デバッグモード対応アドネットワーク

| アドネットワーク | テストモード | デバッグモード |
| :--------------: | :----------: | :------------: |
|     AppLovin     |      ◯       |       -        |
|       Maio       |      ◯       |       -        |
|       nend       |      -       |       -        |
|    Unity Ads     |      ◯       |       ◯        |
|      Tapjoy      |      -       |       ◯        |
|     AdColony     |      ◯       |       ◯        |
|     AdCorsa      |      -       |       -        |
|     Mintegral    |      -       |       -        |

## アドネットワークの選択的配信について

動画リワード広告を配信するアドネットワークを制限することが出来ます。

### 設定方法

`FSSRewardedVideoSetting` の `activation` プロパティにある各アドネットワークの設定値を `NO` に設定することで、そのアドネットワークから広告が配信されないようになります。

```objc
// AdColonyを配信不可にする
setting.activation.adColonyActivated = NO;

// AppLovinを配信不可にする
setting.activation.appLovinActivated = NO;

// fluctを配信不可にする
setting.activation.fluctActivated = NO;

// maioを配信不可にする
setting.activation.maioActivated = NO;

// nendを配信不可にする
setting.activation.nendActivated = NO;

// tapjoyを配信不可にする
setting.activation.tapjoyActivated = NO;

// UnityAdsを配信不可にする
setting.activation.unityAdsActivated = NO;

// AdCorsaを配信不可にする
setting.activation.adCorsaActivated = NO;

// Mintegralを配信不可にする
setting.activation.mintegralActivated = NO;
```

## `FSSRewardedVideoSetting` の設定例

* テストモードON
* デバッグモードOFF
* UnityAdsのみ配信する

```objc
FSSRewardedVideoSetting *setting = FSSRewardedVideoSetting.defaultSetting;

// AdColonyを配信不可にする
setting.activation.adColonyActivated = NO;

// AppLovinを配信不可にする
setting.activation.appLovinActivated = NO;

// fluctを配信不可にする
setting.activation.fluctActivated = NO;

// maioを配信不可にする
setting.activation.maioActivated = NO;

// nendを配信不可にする
setting.activation.nendActivated = NO;

// tapjoyを配信不可にする
setting.activation.tapjoyActivated = NO;

// UnityAdsを配信可にする
setting.activation.unityAdsActivated = YES;

// AdCorsaを配信不可にする
setting.activation.adCorsaActivated = NO;

// Mintegralを配信不可にする
setting.activation.mintegralActivated = NO;

// テストモードをON
setting.testMode = YES;

// デバッグモードをOFF
setting.debugMode = NO;

FSSRewardedVideo.sharedInstance.setting = setting;
```
