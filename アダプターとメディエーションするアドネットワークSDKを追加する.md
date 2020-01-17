動画リワードRTBの機能は`FluctSDK`に含まれるため、動画リワードRTBのみを利用する場合は以下の作業は必要ありません。

## CocoaPodsを利用して追加する

1. Podfileに対応しているアドネットワークを追加してください。

```ruby
# 全てのメディエーションを有効にする場合
pod 'FluctSDK-MediationAdapter'

# または

# 利用したい任意のメディエーションのみを有効にする場合
pod 'FluctSDK-MediationAdapter/AdColony'
pod 'FluctSDK-MediationAdapter/AdCorsa'
pod 'FluctSDK-MediationAdapter/AppLovin'
pod 'FluctSDK-MediationAdapter/maio'
pod 'FluctSDK-MediationAdapter/Mintegral'
pod 'FluctSDK-MediationAdapter/nend'
pod 'FluctSDK-MediationAdapter/Tapjoy'
pod 'FluctSDK-MediationAdapter/UnityAds'
```

対応している各アドネットワークSDKのバージョンについては、このリポジトリの[リリース](https://github.com/voyagegroup/FluctSDK-iOS/releases/latest)をご確認ください。

## 手動で追加する

1. [リリースページ](https://github.com/voyagegroup/FluctSDK-iOS/releases/latest)より最新の`FluctSDK-AdnetworkSupport.zip`ファイルをダウンロードし解凍します。

2. ダウンロードしたアドネットワーク各社のSDKとカスタムイベントクラスをXcodeのプロジェクトナビゲータにドラッグ＆ドロップします。

3. プロジェクトに追加したアドネットワークSDK、カスタムイベントをプロジェクトにリンクします。アドネットワーク各社のSDKは以下の `Linked Frameworks and Libraries` に必要なフレームワークが追加されているか確認してください。

<div align="center">
<img src="img/RewardedVideo/link-binary-with-libraries.png" />
</div>

4. カスタムイベントクラスは `TARGETS > Build Phases > Compile Sources` に追加してください。

<div align="center">
<img src="img/RewardedVideo/compile-sources.png" />
</div>
<br/>

5. 以下の各接続先アドネットワークに必要なフレームワークを追加して下さい。
* AppLovin.framework
  * AdSupport
  * AVFoundation
  * CoreGraphics
  * CoreMedia
  * CoreTelephony
  * StoreKit
  * SystemConfiguration
  * UIKit
  * WebKit
* Maio.framework
  * なし
* NendAd.embeddedframework
  * AdSupport.framework
  * Security.framework
  * ImageIO.framework
  * AVFoundation.framework
  * CoreMedia.framework
  * SystemConfiguration.framework
  * WebKit.framework
  * CoreLocation.framework (optional)
  * CoreMotion.framework (optional)
  * CoreTelephony.framework (optional)
* UnityAds.framework
  * なし
* Tapjoy.framework
  * AdSupport
  * CFNetwork
  * CoreData
  * CoreGraphics
  * CoreLocation (optional)
  * CoreMotion
  * CoreTelephony (古いバージョンのiOSと互換性が必要な場合はoptional)
  * Foundation
  * ImageIO.framework
  * libc++
  * libsqlite3.0
  * libxml2
  * libz
  * MapKit
  * MediaPlayer
  * MobileCoreServices
  * PassKit (古いバージョンのiOSと互換性が必要な場合はoptional)
  * QuartzCore
  * Security
  * StoreKit (古いバージョンのiOSと互換性が必要な場合はoptional)
  * SystemConfiguration
  * UIKit
  * WebKit
* AdColony.framework
  * libz.1.2.5.tbd
  * AdColony.framework
  * AdSupport.framework
  * AudioToolbox.framework
  * AVFoundation.framework
  * CoreMedia.framework
  * CoreTelephony.framework
  * EventKit.framework (Optional)
  * JavaScriptCore.framework
  * MessageUI.framework
  * MobileCoreServices.framework
  * Social.framework (Optional)
  * StoreKit.framework (Optional)
  * SystemConfiguration.framework
  * WatchConnectivity.framework (Optional)
  * WebKit.framework (Optional)
* GlossomAds.framework
  * AVFoundation.framework
  * AdSupport.framework
  * CoreGraphics.framework
  * CoreMedia.framework
  * CoreTelephony.framework
  * MediaPlayer.framework
  * StoreKit.framework
  * SystemConfiguration.framework
  * UIKit.framework
  * WebKit.framework
  * SafariServices.framework
* MTGSDK.framework + MTGSDKReward.framework
  * CoreGraphics.framework
  * Foundation.framework
  * UIKit.framework
  * libsqlite3.tbd
  * libz.tbd
  * AdSupport.framwork
  * StoreKit.framewrok
  * QuartzCore.framework
  * CoreTelephony.framework
  * MobileCoreServices.framework
  * Accelerate.framework
  * AVFoundation.framework
  * WebKit.framework

6. 以下の設定を行ってください。
  * AdColony.framework
    * **Target > Build Settings > Linking > Other Linker Flags** に以下を追加する。
      * -ObjC
      * -fobjc-arc
    * AdColonyの[Xcode Project SetupのStep 2以降](https://github.com/AdColony/AdColony-iOS-SDK-3/wiki/Xcode-Project-Setup#step-2-configuring-supported-orientations)を行う。
  * MTGSDK.framework + MTGSDKReward.framework
    * **Target > Build Settings > Linking > Other Linker Flags** に以下を追加する。
    * -ObjC
