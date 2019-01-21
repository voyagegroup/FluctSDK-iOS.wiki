## 動画リワード広告表示
動画リワード広告を表示します

### 対応バージョン

* FluctSDK `4.7.0` 以降

### 接続アドネットワーク

* AppLovin
* maio
* nend
  * iOS8.1以降
* UnityAds
* Tapjoy
* AdColony
* AdCorsa

## SDKのインストール手順

[動画リワード広告の導入方法](動画リワード広告の導入方法)を参照してください

## 実装方法

#### 初期化及びデリゲート設定

```swift
FSSRewardedVideo.setDelegate(self)
```

#### 広告読み込み

```swift
let targeting = FSSAdRequestTargeting()
targeting.userID = "APP_USER_ID"

// targeting パラメータの設定は任意で、頂いたお問合わせの調査等で利用します。
FSSRewardedVideo.sharedInstance().load(withGroupId: "1000085420", unitId: "1000127865", targeting: targeting)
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

```swift
if FSSRewardedVideo.sharedInstance().hasAdAvailable(forGroupId: "1000085420", unitId: "1000127865") {
    FSSRewardedVideo.sharedInstance().presentAd(forGroupId: "1000085420", unitId: "1000127865", from: self)
}
```

#### サンプル実装

```swift
import UIKit
import FluctSDK

class RewardedVideoViewController: UIViewController, FSSRewardedVideoDelegate {
    @IBOutlet weak var showButton: UIButton!

    override func viewDidLoad() {
        super.viewDidLoad()
        // デリゲート設定
        FSSRewardedVideo.setDelegate(self)
    }

    @IBAction func didTouchLoadAd(_ sender: Any) {
        // 動画リワード広告の読み込み
        let targeting = FSSAdRequestTargeting()
        targeting.userID = "fluct_user"
        FSSRewardedVideo.sharedInstance().load(withGroupId: 1000085420, unitId: 1000127865, targeting: targeting)
    }

    @IBAction func didTouchShowAd(_ sender: Any) {
        // 動画リワード広告が表示可能か確認
        if FSSRewardedVideo.sharedInstance().hasAdAvailable(forGroupId: "1000085420", unitId: "1000127865") {
            // 動画リワード広告の表示
            FSSRewardedVideo.sharedInstance().presentAd(forGroupId: "1000085420", unitId: "1000127865", from: self)
        }
    }

    // MARK: FSSRewardedVideoDelegate

    func rewardedVideoDidLoad(forGroupID groupId: String, unitId: String) {
        print("rewarded video ad did load")
        showButton.isEnabled = true
    }

    func rewardedVideoShouldReward(forGroupID groupId: String, unitId: String) {
        print("should rewarded for app user")
        showButton.isEnabled = false
    }

    func rewardedVideoDidFailToLoad(forGroupId groupId: String, unitId: String, error: Error) {
        // refs: error code list are FSSRewardedVideoError.h
        print("rewarded video ad load failed. Because \(error)")
    }

    func rewardedVideoWillAppear(forGroupId groupId: String, unitId: String) {
        print("rewarded video ad will appear")
    }

    func rewardedVideoDidAppear(forGroupId groupId: String, unitId: String) {
        print("rewarded video ad did appear")
    }

    func rewardedVideoWillDisappear(forGroupId groupId: String, unitId: String) {
        print("rewarded video ad will disappear")
    }

    func rewardedVideoDidDisappear(forGroupId groupId: String, unitId: String) {
        print("rewarded video ad did disappear")
    }

    func rewardedVideoDidFailToPlay(forGroupId groupId: String, unitId: String, error: Error) {
        // refs: error code list are FSSRewardedVideoError.h
        print("rewarded video ad play failed. Because \(error)")
    }
}
```

貴社アプリのグループID, ユニットIDは弊社担当営業にお問い合わせください。

## コールバックメソッドについて

`FSSRewardedVideoDelegate` を使用して動画リワード広告の処理に関する通知を受け取ることが出来ます

### 広告読み込み完了

```swift
func rewardedVideoDidLoad(forGroupID groupId: String, unitId: String)
```

### 広告読み込み失敗

```swift
func rewardedVideoDidFailToLoad(forGroupId groupId: String, unitId: String, error: Error)
```

### 広告表示失敗

```swift
func rewardedVideoDidFailToPlay(forGroupId groupId: String, unitId: String, error: Error)
```

### 広告画面表示前

```swift
func rewardedVideoWillAppear(forGroupId groupId: String, unitId: String)
```

### 広告画面表示後

```swift
func rewardedVideoDidAppear(forGroupId groupId: String, unitId: String)
```

### 広告画面を閉じる前

```swift
func rewardedVideoWillDisappear(forGroupId groupId: String, unitId: String)
```

### 広告画面を閉じた後

```swift
func rewardedVideoDidDisappear(forGroupId groupId: String, unitId: String)
```

### リワード付与通知

```swift
func rewardedVideoShouldReward(forGroupID groupId: String, unitId: String)
```

## エラーコードについて

Errorの詳細は`FSSRewardedVideoErrorCode`から確認できます<br>
Errorは`rewardedVideoDidFailToLoadForGroupId:` , `rewardedVideoDidFailToPlayForGroupId:` で通知されます

| enum  | enum string        | 詳細情報 |
|:-----:|:-------------------|:---------|
| -1000 | Timeout                | fluctのサーバへの広告リクエストがタイムアウトした時に通知されます。|
| -1001 | InitializeFailed       | SDKの初期化が失敗した時に通知されます。|
| -1002 | LoadFailed             | 広告読み込みが失敗した時に通知されます。|
| -1003 | NotReady               | 広告再生をコールしたが広告再生の準備が完了していない時に通知されます。|
| -1004 | NoAds                  | 広告在庫がない場合に通知されます。|
| -1005 | BadRequest             | 広告リクエスト時に指定するグループID, ユニットIDが適切でない時に通知されます。|
| -1006 | PlayFailed             | 広告再生開始時に広告再生に失敗した時に通知されます。|
| -1007 | WrongConfiguration     | FluctSDK-info.plistで全てのアドネットワークが広告配信停止設定になっているか、広告枠の設定に問題があり広告配信出来ない時に通知されます。|
| -1008 | NotConnectedToInternet | 広告リクエスト時にインターネットに接続されていなかった場合に通知されます。|
| -1    | Unknown                | 上記以外のエラー時に通知されます。|

## ターゲティングについて
FluctSDKではユーザーの属性をターゲティングに利用することができます。

### 性別
```swift
let targeting = FSSAdRequestTargeting()
targeting.gender = .female

FSSRewardedVideo.sharedInstance().load(withGroupId: "1000085420", unitId: "1000127865", targeting: targeting)
```

#### FSSGender

| enum  | enum string                               | 詳細情報 |
|:-----:|:------------------------------------------|:---------|
| 0 | unknown                | 不明
| 1 | male                   | 男性
| 2 | female                 | 女性

### 生年月日/年齢
```swift
let targeting = FSSAdRequestTargeting()

//ageまたはbirthdayを設定してください。
targeting.age = 30

var components = DateComponents()
components.month = 1
components.day = 1
components.year = 1988
targeting.birthday = Calendar.current.date(from: components)

FSSRewardedVideo.sharedInstance().load(withGroupId: "1000085420", unitId: "1000127865", targeting: targeting)
```

## 配信オプションについて

FluctSDKでは動画リワード広告の配信において下記のオプションを設定できます。

* テストモード
* デバッグモード
* アドネットワークの選択的配信

### 配信オプションの設定方法

* GitHubのFluctSDK-iOSリポジトリから [FluctSDK-info.plist]() をダウンロードして下さい
* ダウンロードしたFluctSDK-info.plistは `Copy Bundle Resources` に追加してください

<div align="center">
<img src="img/RewardedVideo/copy-bundle-resources.png" />
</div>

## テストモードについて

テストモードをONにすることで、テスト広告を表示確認することが出来ます

### 設定方法

`FluctSDK-info.plist` の `TestMode` を`YES` にすることでテストモードがONになります<br>
（本番リリース時にはテストモードをOFFに設定してください）

## デバッグモードについて

デバッグモードをONにすることで、詳細なログを出力することが出来ます

### 設定方法

`FluctSDK-info.plist` の `DebugMode` を`YES` にすることでデバッグモードがONになります<br>
（本番リリース時にはデバッグモードをOFFに設定してください）

### テストモード / デバッグモード対応アドネットワーク

| アドネットワーク | テストモード | デバッグモード |
|:----------------:|:------------:|:--------------:|
| AppLovin         | ◯           | -              |
| Maio             | ◯           | -              |
| nend             | -            | -              |
| Unity Ads        | ◯           | ◯             |
| Tapjoy           | -            | ◯             |
| AdColony         | ◯           | ◯             |
| AdCorsa             | -            | -              |

## アドネットワークの選択的配信について

動画リワード広告を配信するアドネットワークを制限することが出来ます

### 設定方法

`FluctSDK-info.plist` の `ActiveAdnetworks` にあるアドネットワークを `NO` にすることで、 `NO` に設定されたアドネットワークからは配信されないようになります。全てのアドネットワークが `NO` に設定されている場合は広告表示不可となり、`rewardedVideoDidFailToLoadForGroupID` コールバックメソッドが通知され、errorには `WrongConfiguration` が返ってきます

## FluctSDK-info.plistの設定例

* テストモードON
* デバッグモードOFF
* UnityAdsのみ配信する

上記設定を反映させるには `FluctSDK-info.plist` を下記のように設定します

<div align="center">
<img src="img/RewardedVideo/FluctSDK-info-plist-example.png" />
</div>
