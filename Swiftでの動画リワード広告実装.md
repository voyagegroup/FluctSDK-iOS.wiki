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

```swift
FSSRewardedVideo.shared.delegate = self
```

#### 広告読み込み

```swift
let targeting = FSSAdRequestTargeting()
targeting.userID = "APP_USER_ID"

// targeting パラメータの設定は任意で、頂いたお問合わせの調査等で利用します。
FSSRewardedVideo.shared.load(withGroupId: "1000085420", unitId: "1000127865", targeting: targeting)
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
if FSSRewardedVideo.shared.hasAdAvailable(forGroupId: "1000085420", unitId: "1000127865") {
    FSSRewardedVideo.shared.presentAd(forGroupId: "1000085420", unitId: "1000127865", from: self)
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
        FSSRewardedVideo.shared.delegate = self
    }

    @IBAction func didTouchLoadAd(_ sender: Any) {
        // 動画リワード広告の読み込み
        let targeting = FSSAdRequestTargeting()
        targeting.userID = "fluct_user"
        FSSRewardedVideo.shared.load(withGroupId: 1000085420, unitId: 1000127865, targeting: targeting)
    }

    @IBAction func didTouchShowAd(_ sender: Any) {
        // 動画リワード広告が表示可能か確認
        if FSSRewardedVideo.shared.hasAdAvailable(forGroupId: "1000085420", unitId: "1000127865") {
            // 動画リワード広告の表示
            FSSRewardedVideo.shared.presentAd(forGroupId: "1000085420", unitId: "1000127865", from: self)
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

| enum  | enum string            | 詳細情報                                                                                                                                |
| :---: | :--------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| -1000 | Timeout                | fluctのサーバへの広告リクエストがタイムアウトした時に通知されます。                                                                     |
| -1001 | InitializeFailed       | SDKの初期化が失敗した時に通知されます。                                                                                                 |
| -1002 | LoadFailed             | 広告読み込みが失敗した時に通知されます。                                                                                                |
| -1003 | NotReady               | 広告再生をコールしたが広告再生の準備が完了していない時に通知されます。                                                                  |
| -1004 | NoAds                  | 広告在庫がない場合に通知されます。                                                                                                      |
| -1005 | BadRequest             | 広告リクエスト時に指定するグループID, ユニットIDが適切でない時に通知されます。                                                          |
| -1006 | PlayFailed             | 広告再生開始時に広告再生に失敗した時に通知されます。                                                                                    |
| -1007 | WrongConfiguration     | FluctSDK-info.plistで全てのアドネットワークが広告配信停止設定になっているか、広告枠の設定に問題があり広告配信出来ない時に通知されます。 |
| -1008 | NotConnectedToInternet | 広告リクエスト時にインターネットに接続されていなかった場合に通知されます。                                                              |
|  -1   | Unknown                | 上記以外のエラー時に通知されます。                                                                                                      |

## ターゲティングについて
FluctSDKではユーザーの属性をターゲティングに利用することができます。

### 性別
```swift
let targeting = FSSAdRequestTargeting()
targeting.gender = .female

FSSRewardedVideo.shared.load(withGroupId: "1000085420", unitId: "1000127865", targeting: targeting)
```

#### FSSGender

| enum  | enum string | 詳細情報 |
| :---: | :---------- | :------- |
|   0   | unknown     | 不明     |
|   1   | male        | 男性     |
|   2   | female      | 女性     |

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

FSSRewardedVideo.shared.load(withGroupId: "1000085420", unitId: "1000127865", targeting: targeting)
```

## 配信オプションについて

FluctSDKでは動画リワード広告の配信において下記のオプションを設定できます。

* テストモード
* デバッグモード
* アドネットワークの選択的配信

### 配信オプションの設定方法

広告取得を行う前に以下の設定を行うことで配信オプションを設定することができます。

```swift
// 1. 全てのアドネットワークが配信可・デバッグ/テストモードがOFFのデフォルト設定を取得する
let setting = FSSRewardedVideoSetting.default

// 2. 配信不可のアドネットワーク、デバッグ/テストモードの設定を変更する
setting.activation.isAdCorsaActivated = false
setting.activation.isNendActivated = false
setting.activation.isTapjoyActivated = false
setting.isTestMode = true
setting.isDebugMode = true

// 3. `FSSRewardedVideo.shared`の`setting`プロパティにセットする
FSSRewardedVideo.shared.setting = setting
```

## テストモードについて

`FSSRewardedVideoSetting` の `isTestMode` を `true` にすることでテストモードがONになり、テスト広告を表示確認することが出来ます。
（本番リリース時にはテストモードをOFFに設定してください）

## デバッグモードについて

`FSSRewardedVideoSetting` の `isDebugMode` を `true` にすることでデバッグモードがONになり、詳細なログを出力することが出来ます。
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

`FSSRewardedVideoSetting` の `activation` プロパティにある各アドネットワークの設定値を `false` に設定することで、そのアドネットワークから広告が配信されないようになります。

```swift
let setting = FSSRewardedVideoSetting.default

// AdColonyを配信不可にする
setting.activation.isAdColonyActivated = false

// AppLovinを配信不可にする
setting.activation.isAppLovinActivated = false

// fluctを配信不可にする
setting.activation.isFluctActivated = false

// maioを配信不可にする
setting.activation.isMaioActivated = false

// nendを配信不可にする
setting.activation.isNendActivated = false

// tapjoyを配信不可にする
setting.activation.isTapjoyActivated = false

// UnityAdsを配信不可にする
setting.activation.isUnityAdsActivated = false

// AdCorsaを配信不可にする
setting.activation.isAdCorsaActivated = false

// Mintegralを配信不可にする
setting.activation.isMintegralActivated = false

FSSRewardedVideo.shared.setting = setting
```

## `FSSRewardedVideoSetting` の設定例

* テストモードON
* デバッグモードOFF
* UnityAdsのみ配信する

```swift
let setting = FSSRewardedVideoSetting.default

// AdColonyを配信不可にする
setting.activation.isAdColonyActivated = false

// AppLovinを配信不可にする
setting.activation.isAppLovinActivated = false

// fluctを配信不可にする
setting.activation.isFluctActivated = false

// maioを配信不可にする
setting.activation.isMaioActivated = false

// nendを配信不可にする
setting.activation.isNendActivated = false

// tapjoyを配信不可にする
setting.activation.isTapjoyActivated = false

// UnityAdsを配信可にする
setting.activation.isUnityAdsActivated = true

// AdCorsaを配信不可にする
setting.activation.isAdCorsaActivated = false

// Mintegralを配信不可にする
setting.activation.isMintegralActivated = false

// テストモードをON
setting.isTestMode = true

// デバッグモードをOFF
setting.isDebugMode = false

FSSRewardedVideo.shared.setting = setting
```
