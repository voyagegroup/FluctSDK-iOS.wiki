## 概要

### 動作開発環境

* 対象OS
  * iOS7.0以上

### パッケージ内容
```
├── FluctSDK
│   ├── FluctSDK.framework （FluctSDK本体）
│   └── GSMMovieResources.bundle （リソースファイル）
├── LICENSE （SDKのライセンス）
├── README.md （SDKの更新情報）
└── SampleApp （FluctSDKサンプルプロジェクト）
    ├── Objective-C
    └── Swift
```

### 依存フレームワーク

依存フレームワークについては[こちら](../blob/master/FluctSDK/FluctSDK.framework/Modules/module.modulemap)を参照してください

### 広告表示に必要なIDについて
弊社システムではアプリの広告枠を表すIDとして「メディアID」, 「グループID + ユニットID」<br>
を使用して広告表示を行ないます。
「メディアID」はバナー広告とインタースティシャル広告の実装で必要となり,<br>
「グループID + ユニットID」はネイティブ広告の実装で必要となります。

#### テスト用のID
* メディアID
  * バナー広告
    * テスト用ID: `0000005617`
  * インタースティシャル広告
    * テスト用ID: `0000000108`

* グループID + ユニットID
  * ネイティブ広告
    * テスト用ID
      * グループID: `1000076934`
      * ユニットID: `1000115021`

貴社アプリの広告表示に必要なIDは弊社担当営業にお問い合わせください。

### バナー広告について

Webで一般的なバナー型の広告を表示します。
標準サイズは 320 x 50 (pt)です。
<div align="center">
<img src="img/banner.png" />
</div>


### バナー広告の拡大機能について
バナー広告を端末のサイズに合わせて拡大します。

#### ポートレート
<div align="center">
<img src="img/smart-banner-portrait.png" />
</div>

#### ランドスケープ
<div align="center">
<img src="img/smart-banner-landscape.png" />
</div>


### インタースティシャル広告について

アプリケーションの画面全体を覆うように表示する広告です
<div align="center">
<img src="img/interstitial.png" />
</div>

### ネイティブ広告について

ネイティブ広告ではアプリのコンテンツに馴染んだ広告を表示します。
<div align="center">
<img src="img/native.png" />
</div>

### 動画リワード広告について

アプリ内で使用可能なアイテムやポイントをユーザーに付与する代わりに、約15〜30秒の動画広告を表示します。

