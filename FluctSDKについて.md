## 概要

### 動作開発環境

* 対象OS
  * iOS6.0以上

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

### メディアIDについて
「メディアID」は弊社システムでアプリの広告枠を表すIDとなっています。<br>
貴社アプリのメディアIDは弊社担当営業にお問い合わせください。

広告表示のテスト用メディアIDには以下を使用してください
* バナー広告: `0000005617`
* インタースティシャル広告: `0000000108`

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

