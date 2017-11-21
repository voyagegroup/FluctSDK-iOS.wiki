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

```swift
FSSRewardedVideo.setDelegate(self)
```

#### 広告読み込み

```swift
let targeting = FSSAdRequestTargeting()

// fluct_userという文字列を sha256 ハッシュ関数にかけた結果の
// e313cbbd0628f189fc60ced535b64c92726f3f8d1dd2e04aa20847ff332c8278 という文字列が
// fluctのサーバに送信されます
targeting.userID = "fluct_user"

FSSRewardedVideo.sharedInstance().load(withGroupId: "YOUR_GROUP_ID", unitId: "YOUR_UNIT_ID", targeting: targeting)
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

```swift
if FSSRewardedVideo.sharedInstance().hasAdAvailable(forGroupId: "YOUR_GROUP_ID", unitId: "YOUR_UNIT_ID") {
    FSSRewardedVideo.sharedInstance().presentAd(forGroupId: "YOUR_GROUP_ID", unitId: "YOUR_UNIT_ID", from: self)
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
        FSSRewardedVideo.sharedInstance().load(withGroupId: YOUR_GROUP_ID, unitId: YOUR_UNIT_ID, targeting: targeting)
    }

    @IBAction func didTouchShowAd(_ sender: Any) {
        // 動画リワード広告が表示可能か確認
        if FSSRewardedVideo.sharedInstance().hasAdAvailable(forGroupId: "YOUR_GROUP_ID", unitId: "YOUR_UNIT_ID") {
            // 動画リワード広告の表示
            FSSRewardedVideo.sharedInstance().presentAd(forGroupId: "YOUR_GROUP_ID", unitId: "YOUR_UNIT_ID", from: self)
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

<br>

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

<br>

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

<br>

## 配信オプションについて

FluctSDKでは動画リワード広告の配信において下記のオプションを設定できます。

* テストモード
* デバッグモード
* アドネットワークの選択的配信

### 配信オプションの設定方法

* GitHubのFluctSDK-iOSリポジトリから [FluctSDK-info.plist](https://github.com/voyagegroup/FluctSDK-iOS/blob/master/SampleApp/Swift/SampleApp-Swift/FluctSDK-info.plist) をダウンロードして下さい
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

上記設定を反映させるには `FluctSDK-info.plist` を下記のように設定します

<div align="center">
<img src="img/RewardedVideo/FluctSDK-info-plist-example.png" />
</div>


