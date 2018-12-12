# 広告表示用JavaScriptタグを用いた広告実装

fluctの広告タグをWebViewにロードして配信する際におけるターゲティングパラメータの連携方法について說明します。
この方法での広告実装の場合は、FluctSDK-iOSを導入する必要はありません。

## 概要

fluctの管理画面で作成した `fluct広告表示用JavaScriptタグ` （以下 `fluct広告タグ` ）をWebView内の広告を表示したい箇所に配置することによって、
JavaScriptを用いた広告の表示を行うことができます。  
この広告配信方法では広告効果を高めるためにターゲティングパラメータをfluct広告タグに付与する実装をしていただく必要があります。

実装のサンプル： [SampleApp](https://github.com/voyagegroup/FluctSDK-iOS/tree/master/SampleApp/Swift/Javascript) （Swiftのみ）

### fluct広告タグの例

```html
<!--      fluct グループ名「テストサイト（スマホアプリ）_320×50_アプリ_インライン_テストページ」      -->
<script type="text/javascript" src="https://cdn-fluct.sh.adingo.jp/a.js?G=`SOME_GROUP_ID`"></script>
<!--      fluct ユニット名「テストサイト（スマホアプリ）_320×50_アプリ_インライン_テストページ」     -->
<script type="text/javascript">
//<![CDATA[
if(typeof(adingoFluct)!="undefined") adingoFluct.showAd(`SOME_UNIT_ID`);
//]]>
</script>
```

※ `SOME_GROUP_ID` と `SOME_UNIT_ID` は枠毎に設定されるIDです。

### ターゲティングパラメータの種類

`ifa`, `lmt`, `bundle` の3つの値をネイティブのコードを用いて取得する必要があります。

* `ifa`
    * 広告識別子（ `IDFA` ）を表す
    * UUIDv4の文字列（例： `201F2EB1-8041-9E39-CD07-FCBBA5A29B41` ）
* `lmt`
    * `Limit Ad Tracking` を表す
    * ユーザが設定した、追跡型広告（ターゲティング広告）の制限の可否を示す
    * `0` または `1` の数値
        * `0`： 追跡型広告を __許可__
        * `1`： 追跡型広告を __拒否__
    * __注意事項__
        * `lmt` の値が `1` の場合は広告のターゲティングを利用できませんが、広告効果を高めることが出来るため取得した `ifa` 及び `lmt` は付与してください
        * iOS10以降で `lmt` の値が `1` の場合は、`ifa` の値が `00000000-0000-0000-0000-000000000000` となります
* `bundle`
    * `Bundle Identifier` の値
    * アプリを一意に特定するためのID
    * 一般的に `com.example.exampleapp` のようにドメインを逆転させたものにアプリのIDを付加した形式の文字列

## 実装

### ターゲティングパラメータの取得方法

#### `ifa`

[Documentation - ASIdentifierManager](https://developer.apple.com/library/ios/documentation/AdSupport/Reference/ASIdentifierManager_Ref/index.html#//apple_ref/occ/cl/ASIdentifierManager)

```swift
import AdSupport

let ifa = ASIdentifierManager.shared().advertisingIdentifier.uuidString
```

#### `lmt`

[Documentation - ASIdentifierManager](https://developer.apple.com/library/ios/documentation/AdSupport/Reference/ASIdentifierManager_Ref/index.html#//apple_ref/occ/cl/ASIdentifierManager)

```swift
import AdSupport

// true: 0, false: 1 となります
let lmt = ASIdentifierManager.shared().isAdvertisingTrackingEnabled ? 0 : 1
```

#### `bundle`

[Documentation - Bundle](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSBundle_Class/index.html#//apple_ref/occ/instp/NSBundle/bundleIdentifier)

```swift
let bundle = Bundle.main.bundleIdentifier!
```

## ターゲティングパラメータの連携方法

ターゲティングパラメータの連携方法として2通りの実装方法があります

* [連携方法1](広告表示用JavaScriptタグを用いた広告実装#連携方法1の実装方法)： 広告配信サーバへのリクエストパラメータに追加
* [連携方法2](広告表示用JavaScriptタグを用いた広告実装#連携方法2の実装方法)： JavaScriptのWindowオブジェクトを経由して付与

---

### 連携方法1の実装方法

#### 1. fluct広告タグの広告配信サーバへのリクエストURLにターゲティングパラメータのGETパラメータを追加

GETパラメータの値には `置換用文字列` を入れます。 `置換用文字列` は任意の値を設定してください。（例では `${FLUCT_IFA}`, `${FLUCT_LMT}`, `${FLUCT_BUNDLE}` ）

```html
<script type="text/javascript" src="https://cdn-fluct.sh.adingo.jp/a.js?G=1000000606&ifa=${FLUCT_IFA}&lmt=${FLUCT_LMT}&bundle=${FLUCT_BUNDLE}"></script>
```

<details>

<summary>ad.html</summary>

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
<!--      fluct グループ名「JSタグテスト用（スマホアプリ）_320×50_アプリ_インライン_JSタグテスト」      -->
  <script type="text/javascript" src="https://cdn-fluct.sh.adingo.jp/a.js?G=1000000606&ifa=${FLUCT_IFA}&lmt=${FLUCT_LMT}&bundle=${FLUCT_BUNDLE}"></script>
</head>
<body>
<!--      fluct ユニット名「JSタグテスト用（スマホアプリ）_320×50_アプリ_iOS_インライン_JSタグテスト」     -->
  <span style="text-align: center">
    <script type="text/javascript">
        //<![CDATA[
        if(typeof(adingoFluct)!="undefined") adingoFluct.showAd('1000000932');
        //]]>
    </script>
  </span>
  <p>fluct ad sample</p>
  <p>fluct ad sample</p>
  <p>fluct ad sample</p>
</body>
</html>
```

</details>

#### 2. fluct広告タグを埋め込んだHTMLを表示する前に置換用文字列を実際の値へ置換する

HTMLファイルを文字列として取得し、置換用文字列の値を実際のターゲティングパラメータの値に置換します。
`ifa` と `lmt` はユーザ操作により動的に変更される可能性があるため、表示するたびに書き換えてください。

```swift
import AdSupport

class SampleViewController: UIViewController {

    // ...

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        let ifa = ASIdentifierManager.shared().advertisingIdentifier.uuidString
        let lmt = ASIdentifierManager.shared().isAdvertisingTrackingEnabled ? 0 : 1
        let bundle = Bundle.main.bundleIdentifier!

        let filepath = Bundle.main.path(forResource: "ad", ofType: "html")!
        let adhtml = try! String(contentsOfFile: filepath, encoding: .utf8)
            .replacingOccurrences(of: "${FLUCT_IFA}", with: ifa)
            .replacingOccurrences(of: "${FLUCT_LMT}", with: "\(lmt)")
            .replacingOccurrences(of: "${FLUCT_BUNDLE}", with: bundle)

        // ...
    }
}
```

#### 3. 置換したHTMLをWebViewで読み込む

##### WKWebViewの場合

```swift
import AdSupport
import WebKit

class SampleViewController: UIViewController {

    @IBOutlet weak var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        // let adhtml = ...

        // 置換したHTMLの文字列を読み込む
        webView.loadHTMLString(adhtml, baseURL: URL(string: "http://fluct.jp")!)
    }
}
```

##### UIWebViewの場合

```swift
import AdSupport

class SampleViewController: UIViewController {

    @IBOutlet weak var webView: UIWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        // let adhtml = ...

        // 置換したHTMLの文字列を読み込む
        webView.loadHTMLString(adhtml, baseURL: URL(string: "http://fluct.jp")!)
    }
}
```

#### 4. 広告クリック時に外部Safariを開く

##### WKWebViewの場合

ViewControllerに `WKNavigationDelegate` を準拠させ、 `WKWebView` の `navigationDelegate` を設定します。
`WKNavigationDelegate` の `webView(_:decidePolicyFor:decisionHandler:)` （ `navigationAction: WKNavigationAction` を引数にとるもの）を
実装し、その中で広告クリック時に外部Safariで開くように設定を追加します。

```swift
import WebKit

class SampleViewController: UIViewController, WKNavigationDelegate {

    @IBOutlet weak var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        // Delegateの設定を追加
        webView.navigationDelegate = self

        // webView.loadHTMLString(...)
    }

    func webView(_ webView: WKWebView, decidePolicyFor navigationAction: WKNavigationAction, decisionHandler: @escaping (WKNavigationActionPolicy) -> Void) {

        // リンククリックによるリクエストか判定
        let isLinkClick = navigationAction.navigationType == .linkActivated

        // 外部Safariではなく、アプリ内で遷移させたいURLか判定
        let isAppInViewDomain = navigationAction.request.url?.host == APP_IN_VIEW_DOMAIN

        if isLinkClick, !isAppInViewDomain {
            UIApplication.shared.open(navigationAction.request.url!)
            decisionHandler(.cancel)
            return
        }

        decisionHandler(.allow)
    }
}
```

##### UIWebViewの場合

ViewControllerに `UIWebViewDelegate` を準拠させ、 `UIWebView` の `delegate` を設定します。
`UIWebViewDelegate` の `webView(_:shouldStartLoadWith:navigationType:)` を実装し、
その中で広告クリック時に外部Safariで開くように設定を追加します。

```swift
class SampleViewController: UIViewController, UIWebViewDelegate {

    @IBOutlet weak var webView: UIWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        // Delegateの設定を追加
        webView.delegate = self

        // webView.loadHTMLString(...)
    }

    func webView(_ webView: UIWebView, shouldStartLoadWith request: URLRequest, navigationType: UIWebViewNavigationType) -> Bool {

        // リンククリックによるリクエストか判定
        let isLinkClick = navigationAction.navigationType == .linkActivated

        // 外部Safariではなく、アプリ内で遷移させたいURLか判定
        let isAppInViewDomain = navigationAction.request.url?.host == APP_IN_VIEW_DOMAIN

        if isLinkClick, !isAppInViewDomain {
            UIApplication.shared.open(navigationAction.request.url!)
            return false
        }

        return true
    }
}
```

---

### 連携方法2の実装方法

<details>

<summary>ad.html</summary>

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
<!--      fluct グループ名「JSタグテスト用（スマホアプリ）_320×50_アプリ_インライン_JSタグテスト」      -->
  <script type="text/javascript" src="https://cdn-fluct.sh.adingo.jp/a.js?G=1000000606"></script>
</head>
<body>
<!--      fluct ユニット名「JSタグテスト用（スマホアプリ）_320×50_アプリ_iOS_インライン_JSタグテスト」     -->
  <span style="text-align: center">
    <script type="text/javascript">
        //<![CDATA[
        if(typeof(adingoFluct)!="undefined") adingoFluct.showAd('1000000932');
        //]]>
    </script>
  </span>
  <p>fluct ad sample</p>
  <p>fluct ad sample</p>
  <p>fluct ad sample</p>
</body>
</html>
```

</details>

#### 1. windowオブジェクトにターゲティングパラメータを格納する

##### WKWebViewの場合

```swift
import WebKit

class SampleViewController: UIViewController {

    @IBOutlet weak var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        // 独自のConfigurationを作成
        let configuration = createWebviewConfiguration()

        // WKWebViewはコードから生成
        let webView = WKWebView(frame: view.frame, configuration: configuration)
        webView.navigationDelegate = self

        // 任意のViewに追加
        view.addSubview(webView)

        // ...
    }

    public func createWebviewConfiguration() -> WKWebViewConfiguration {
        // ターゲティングパラメータの取得
        let ifa = AdTargetingParameter.idetifierForAdvertising
        let lmt = AdTargetingParameter.limitAdTracking
        let bundle = AdTargetingParameter.bundleIdentifier

        // windowオブジェクトにターゲティングパラメータを格納する
        let js = "window.fluctAdParam = {'ifa': '\(ifa)', 'lmt': '\(lmt)', 'bundle': '\(bundle)'}"

        // Documentの読み込み開始時に実行されるように設定
        let userScript = WKUserScript(source: js, injectionTime: .atDocumentStart, forMainFrameOnly: true)
        let userContentController = WKUserContentController()
        userContentController.addUserScript(userScript)

        let config = WKWebViewConfiguration()
        config.userContentController = userContentController

        return config
    }
}
```

##### UIWebViewの場合

```swift
class SampleViewController: UIViewController {

    @IBOutlet weak var webView: UIWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        let ifa = ASIdentifierManager.shared().advertisingIdentifier.uuidString
        let lmt = ASIdentifierManager.shared().isAdvertisingTrackingEnabled ? 0 : 1
        let bundle = Bundle.main.bundleIdentifier!

        // windowオブジェクトにターゲティングパラメータを格納する
        let js = "window.fluctAdParam = {'ifa': \(ifa), 'lmt': \(lmt), 'bundle': \(bundle)}"
        webView.stringByEvaluatingJavaScript(from: js)

        // ...
    }
}
```

#### 2. 広告タグをWebViewで読み込む

##### WKWebViewの場合

```swift
class ViewController: UIViewController {

    @IBOutlet weak var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()

        // view.addSubview(...)

        let filepath = Bundle.main.path(forResource: "ad", ofType: "html")!
        let adhtml = try! String(contentsOfFile: filepath, encoding: .utf8)

        webView.loadHTMLString(adhtml, baseURL: URL(string: "http://fluct.jp")!)
    }
}
```

##### UIWebViewの場合

```swift
class ViewController: UIViewController {

    @IBOutlet weak var webView: UIWebView!

    override func viewDidLoad() {
        super.viewDidLoad()

        // webView.stringByEvaluatingJavaScript(...)

        let filepath = Bundle.main.path(forResource: "ad", ofType: "html")!
        let adhtml = try! String(contentsOfFile: filepath, encoding: .utf8)

        webView.loadHTMLString(adhtml, baseURL: URL(string: "http://fluct.jp")!)
    }
}
```

#### 3. 広告クリック時に外部Safariを開く

##### WKWebViewの場合

ViewControllerに `WKNavigationDelegate` を準拠させ、 `WKWebView` の `navigationDelegate` を設定します。
`WKNavigationDelegate` の `webView(_:decidePolicyFor:decisionHandler:)` （ `navigationAction: WKNavigationAction` を引数にとるもの）を
実装し、その中で広告によるリンククリックの場合に外部Safariで開くように設定を追加します。

```swift
import WebKit

class SampleViewController: UIViewController, WKNavigationDelegate {

    @IBOutlet weak var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        // Delegateの設定を追加
        webView.navigationDelegate = self

        // webView.loadHTMLString(...)
    }

    func webView(_ webView: WKWebView, decidePolicyFor navigationAction: WKNavigationAction, decisionHandler: @escaping (WKNavigationActionPolicy) -> Void) {

        // リンククリックによるリクエストか判定
        let isLinkClick = navigationAction.navigationType == .linkActivated

        // 外部Safariではなく、アプリ内で遷移させたいURLか判定
        let isAppInViewDomain = navigationAction.request.url?.host == APP_IN_VIEW_DOMAIN

        if isLinkClick, !isAppInViewDomain {
            UIApplication.shared.open(navigationAction.request.url!)
            decisionHandler(.cancel)
            return
        }

        decisionHandler(.allow)
    }
}
```

##### UIWebViewの場合

ViewControllerに `UIWebViewDelegate` を準拠させ、 `UIWebView` の `delegate` を設定します。
`UIWebViewDelegate` の `webView(_:shouldStartLoadWith:navigationType:)` を実装し、
その中で広告によるリンククリックの場合に外部Safariで開くように設定を追加します。

```swift
class SampleViewController: UIViewController, UIWebViewDelegate {

    @IBOutlet weak var webView: UIWebView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // ...

        // Delegateの設定を追加
        webView.delegate = self

        // webView.loadHTMLString(...)
    }

    func webView(_ webView: UIWebView, shouldStartLoadWith request: URLRequest, navigationType: UIWebViewNavigationType) -> Bool {

        // リンククリックによるリクエストか判定
        let isLinkClick = navigationAction.navigationType == .linkActivated

        // 外部Safariではなく、アプリ内で遷移させたいURLか判定
        let isAppInViewDomain = navigationAction.request.url?.host == APP_IN_VIEW_DOMAIN

        if isLinkClick, !isAppInViewDomain {
            UIApplication.shared.open(navigationAction.request.url!)
            return false
        }

        return true
    }
}
```

---

## ターゲティングパラメータの確認方法

1. （初回のみ）macOS Safariの環境設定の `詳細` タブにある `メニューバーに"開発"メニューを表示` にチェック
2. Simulatorまたはデバッグ接続している実機端末でアプリ内で広告を表示している画面を表示（実機端末の場合は、iOSの設定アプリ → `Safari` → `詳細` → `Webインスペクタ` をONに設定）
3. macOS Safariの `開発` → `(接続しているSimulatorまたは実機端末名)` → 表示中のWebViewを選択
4. ネットワークタブで `sh.adingo.jp` へのリクエストパラメータに `ifa`, `lmt`, `bundle` の値が正しく入っているか確認
