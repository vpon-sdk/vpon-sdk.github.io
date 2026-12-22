---
layout: "ios"
title: "常見問題"
lead: ""
description:
keywords: 'Keywords for this page, in the meta data'
permalink: /zh-tw/ios/faq/
lang: "zh-tw"
---

# General
---

### 廣告沒有成功展示時的狀況判斷
---

當您的應用程式或網站向 Vpon 發出廣告請求而沒有廣告展示時，您可以從回應的 Log 中初步判斷廣告沒有回傳的原因。

您可以在您的 IDE 或是瀏覽器的開發者工具中，看到類似以下的 Log：<br>
(以瀏覽器開發者工具為例)

```
Vpadn-Status-Code -> -2
Vpadn-Status-Desc -> banner position with ad format not consistent
Vpadn-Status -> INVALID_REQUEST
```

請參考以下訊息排除基本問題：

* SERVER_ERROR：廣告請求失敗，表示 Vpon Ad Server 無法回應您的廣告請求，請盡速與 [Vpon FAE] 聯繫
* NO_FILL：廣告請求成功，但由於當下的廣告檔期安排，暫無廣告回傳，建議可以稍候再進行測試，或是使用測試廣告以確保每次廣告請求都有廣告回傳
* INVALID_REQUEST：廣告請求失敗，表示廣告請求中傳入的參數有誤，請檢查是否使用了對應正確平台、版位的 Vpon License Key 來進行廣告請求

如果您仍無法確認沒有廣告展示的原因，請將以上的 Log 提供給 [Vpon FAE]，我們會協助您確認沒有廣告顯示的原因。


# Android
---

### 導入 Vpon SDK 時發現需要提供多種 Privacy Permission，請問是否所有的 Permission 都需要加入呢？
---

否，請參考 [Android SDK 權限說明]，除了必須加入的 Permission 外，您可以依實際狀況選擇是否加入額外的 Permission。

然多樣化的權限有助於增加使用者體驗的廣告投放，請在不影響使用者個人隱私且不違背平台 (Google Play / Apple Store) 的廣告政策下，斟酌加入相關權限。

<br>

### 導入 SDK 時，發生錯誤
---

若您在導入 Vpon SDK 或展示廣告時發生錯誤，可以參考以下訊息排除問題。

#### Retrofit Library

```
E/AndroidRuntime: FATAL EXCEPTION: AsyncTask #1
    java.lang.RuntimeException: An error occurred while executing doInBackground()
        at android.os.AsyncTask$3.done(AsyncTask.java:353)
        ...
     Caused by: java.lang.NoClassDefFoundError: Failed resolution of: Lretrofit2/Retrofit$Builder;
        at vpadn.bt.a(RestUtil.java:161)
        at vpadn.af$c.a(VponNativeAdController.java:1747)
        ...
     Caused by: java.lang.ClassNotFoundException: Didn't find class "retrofit2.Retrofit$Builder" on path:...
        at dalvik.system.BaseDexClassLoader.findClass(BaseDexClassLoader.java:125)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:379)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:312)
        ...
        Suppressed: java.io.IOException: No original dex files found for dex location /data/app/com.lilylee.vpon.vponnative-djN4vBXtkLUW-YF0pezrHQ==/split_lib_resources_apk.apk
        at dalvik.system.DexFile.openDexFileNative(Native Method)
        at dalvik.system.DexFile.openDexFile(DexFile.java:353)
        at dalvik.system.DexFile.<init>(DexFile.java:100)
        ...
```

Vpon SDK 內部使用 Retrofit，透過 Gradle 與 Vpon Maven Repository 導入 SDK 時會自動帶入，無需手動加入。此錯誤僅會出現在未透過 Gradle/Maven 解析傳遞相依性的手動匯入方式，請參考 [3rd-party Library 導入說明]。


#### min SDK version

```
Manifest merger failed : uses-sdk:minSdkVersion 19 cannot be smaller than version 21 declared in library [com.vpon:vpadnSDK:5.8.0]
    Suggestion: use a compatible library with a minSdk of at most 19,
        or increase this project's minSdk version to at least 21,
        ...
```

由於 Vpon SDK 目前支援的 minSdkVersion 為 Android 5.0 (API Level 21) 以上的版本，若您在導入 SDK 時發生這樣的錯誤，請先確認您的 App 的 minSdkVersion 是否符合系統需求。


<!-- #### VpadnActivity

```
E/VPADN: [::VponInterstitialAdController::]  Don't add com.vpadn.widget.VpadnActivity to your AndroidManifest.xml
```

如果您要使用 Vpon 的插頁廣告的話，請務必按照 [Vpon 串接說明文件]，在您的 AndroidManifest.xml 中加入 VpadnAdcitiy。 -->

<br>

### Vpon 支援 AdMob (Google Ad Manager) Native Ad Mediation 嗎？
---

Vpon 目前以自訂事件的方式支援 AdMob (Google Ad Manager) Native Ad Mediation，請參考我們的 [Android 中介服務說明文件]，完成在 AdMob 後台的設定。

<br>

### 廣告請求回應為 NO_FILL，還有什麼方法可以進行測試？
---

Vpon 提供測試廣告，請參考 [Android 測試廣告]呼叫測試廣告，以便測試。



# iOS
---

### Vpon 支援 AdMob (Google Ad Manager) Native Ad Mediation 嗎？
---

Vpon 目前以自訂事件的方式支援 AdMob (Google Ad Manager) Native Ad Mediation，請參考我們的 [iOS 中介服務說明文件]，完成在 AdMob 後台的設定。


要透過 Google Mobile Ads SDK 進行 Native Ad 的串接，請務必確認您使用的是以下版本的 SDK 與 Adapter（透過 Swift Package Manager 安裝），並搭配 Custom Event 的設定，以免影響您的收益：

* **iOS 16.0 以上（建議）**：
  * Google Mobile Ads SDK `12.x – 13.x`
  * Vpon iOS SDK `5.8.2` 以上（`5.8.x`）
  * Vpon AdMob Adapter `3.0.0` 以上
* **iOS 12.0 – 15.x**：
  * Google Mobile Ads SDK `12.x`
  * Vpon iOS SDK `5.8.0`
  * Vpon AdMob Adapter `2.2.1`


<br>

### 可以利用 Webview 串接 Vpon Web SDK 嗎？
---

您可以透過 Webview 串接 Vpon Web SDK，在串接時，請務必確認以下項目：

* 請在 Vpon 開發者後台申請一組平台為`行動版網頁`的 License Key
* 請確保 Webview 內的廣告被點擊後，會跳轉至瀏覽器並完整顯示 Landing Page

若您是使用 `WKWebView` 來展示廣告，為確保廣告被點擊後會跳轉至瀏覽器並完整顯示 Landing Page，請務必實作 `WKUIDelegate`。

```objc
// WKUIDelegate Sample Code

(WKWebView *)webView:(WKWebView *)webView createWebViewWithConfiguration:(WKWebViewConfiguration *)configuration forNavigationAction:(WKNavigationAction *)navigationAction windowFeatures:(WKWindowFeatures *)windowFeatures {
    if (navigationAction.request.URL) {
        NSURL *url = navigationAction.request.URL;
        NSString *urlPath = url.absoluteString;
        if ([urlPath rangeOfString:@"https://"].location != NSNotFound ||
            [urlPath rangeOfString:@"http://"].location != NSNotFound) {
                [[UIApplication sharedApplication] openURL:url options:@{} completionHandler:^(BOOL success) {
                }];
            }
        }
    return nil;
}
```

<br>

### 廣告請求回應為 NO_FILL，還有什麼方法可以進行測試？
---

Vpon 提供測試廣告，請參考 [iOS 測試廣告]呼叫測試廣告，以便測試。

<br>


### 無法順利連接 IBOutlet 到 VponNativeAdView 的對應屬性
---

透過 Swift Package Manager 導入 `VpadnSDKAdKit` 時，Interface Builder 可能無法自動在 Connections Inspector 中列出 `VponNativeAdView` 的屬性。

請在 Xcode 專案中新增一個標頭檔 `VponNativeAdViewCopy.h`（**Objective-C 與 Swift 專案皆適用**），貼上以下內容，並注意**加入專案即可，不要勾選任何 Target**（Target Membership 全不勾）：

```objc
#ifndef VponNativeAdViewCopy_h
#define VponNativeAdViewCopy_h

#import <UIKit/UIKit.h>

@class VponMediaView;
@class VponNativeAd;

SWIFT_CLASS("_TtC13VpadnSDKAdKit16VponNativeAdView")
@interface VponNativeAdView : UIView
@property (nonatomic, weak) IBOutlet UIView * _Nullable iconView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable coverImageView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable ratingValueView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable ratingScaleView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable headlineView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable bodyView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable callToActionView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable socialContextView;
@property (nonatomic, weak) IBOutlet VponMediaView * _Nullable mediaView;
@property (nonatomic, weak) IBOutlet UIView * _Nullable advertise;
@property (nonatomic, strong) VponNativeAd * _Nullable nativeAd;
- (nonnull instancetype)initWithFrame:(CGRect)frame OBJC_DESIGNATED_INITIALIZER;
- (nullable instancetype)initWithCoder:(NSCoder * _Nonnull)coder OBJC_DESIGNATED_INITIALIZER;
@end

#endif /* VponNativeAdViewCopy_h */
```

此時回到 `.xib` 檔案，即可在右側 Connections Inspector 面板看見全部 10 個 `IBOutlet` 並進行連接。

# Web
---

### 廣告請求回應為 NO_FILL，還有什麼方法可以進行測試？
---

Vpon 提供測試廣告，請參考以下範例，將 vpon_ad_test 的參數設置為 `1`，即可取測試廣告。

```html
<vpon vpon_ad_test="1"
          vpon_ad_licensy_key="License Key"
          vpon_ad_format="320x50_mb"
          debug="true"></vpon>
<script type="text/javascript"  src="https://m.vpon.com/sdk/vpadn-sdk.js"> </script>
```

<br>

### Vpon Mobile Web 廣告有提供 Passback 嗎？
---

Vpon 提供沒有廣告回傳時的 Callback Function，請參考 [Web SDK Callback Function]，在沒有廣告時使用您指定的 Passback。

```html
<vpon vpon_ad_test="0"
        vpon_ad_licensy_key="License Key"
        vpon_ad_format="320x50_mb"
        debug="true"
        ad_request_callback="vponCallBackMethod"></vpon>
  <script type="text/javascript"  src="https://m.vpon.com/sdk/vpadn-sdk.js"> </script>
  <script>
        function vponCallBackMethod(adStatus) {
          if (adStatus != 0) {
            // 沒有廣告回傳，執行其它操作
          } else {
            // 有廣告回傳
          }
        }
  </script>
```



[Android SDK 權限說明]: {{site.baseurl}}/zh-tw/android/integration-guide/#加入-permission
[Vpon Proguard Configuration]: {{site.baseurl}}/zh-tw/android/integration-guide/#proguard-configuration
[3rd-party Library 導入說明]: {{site.baseurl}}/zh-tw/android/integration-guide/#3rd-party-library
[Android 中介服務說明文件]: {{site.baseurl}}/zh-tw/android/mediation/admob/#customevent
[Android 測試廣告]: {{site.baseurl}}/zh-tw/android/#license-key-for-testing
[iOS 中介服務說明文件]: {{site.baseurl}}/zh-tw/ios/mediation/admob/#customevent
[iOS 測試廣告]: {{site.baseurl}}/zh-tw/ios/banner/#測試廣告
[Web SDK Callback Function]: {{site.baseurl}}/zh-tw/web/original-banner/#callback
[Vpon FAE]: mailto:fae@vpon.com