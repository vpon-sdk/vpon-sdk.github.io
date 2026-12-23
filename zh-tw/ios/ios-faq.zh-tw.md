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

當您的應用程式或網站向 Vpon 發出廣告請求而沒有廣告展示時，可能是以下幾種狀況：

* SERVER_ERROR：廣告請求失敗，表示 Vpon Ad Server 無法回應您的廣告請求，請盡速與 [Vpon FAE] 聯繫
* NO_FILL：廣告請求成功，但由於當下的廣告檔期安排，暫無廣告回傳，建議可以稍候再進行測試，或是使用測試廣告以確保每次廣告請求都有廣告回傳
* INVALID_REQUEST：廣告請求失敗，表示廣告請求中傳入的參數有誤，請檢查是否使用了對應正確平台、版位的 Vpon License Key 來進行廣告請求

如果您仍無法確認沒有廣告展示的原因，請將以下資訊提供給 [Vpon FAE]，我們會協助您確認沒有廣告顯示的原因：

* License Key
* 發生時間 (含時區)
* Vpon SDK 版本
* App 的 Package Name / Bundle ID 與版本，或網站網址
* 裝置型號與系統版本，或瀏覽器版本
* 收到的 Log、errorCode 或 Error


# iOS
---

### 如何確認廣告是否正常展示？
---

以下說明適用於 Vpon SDK v5.8.0 及以上版本。請將 `logLevel` 設為 `.default`，在 Xcode Console 中以 `<VPON>` 篩選 Log，並依序確認以下三項：

| 項目 | 正常時會看到 | 沒有看到時，請檢查 |
|---|---|---|
| 取得廣告 | `[AD LIFECYCLE] Received invoked` | 是否已呼叫 `initializeSdk()`，以及 App 收到的 Error |
| 廣告出現在畫面上 | `[AD LIFECYCLE] OnShow invoked` | 廣告是否已加到畫面上，且沒有被隱藏或移出畫面 |
| 送出曝光 | `Send on impression successfully (1/1)` | 廣告是否被其他 view 覆蓋、設為半透明，或露出的範圍不足 |

當沒有取得廣告時，App 會收到類似以下的 Error。SERVER_ERROR、NO_FILL、INVALID_REQUEST 都會回傳相同的 Error，無法從 App 端分辨：

```
Error Domain=com.vpon.vpadnsdk Code=-999 "No ads"
```

當廣告被其他 view 覆蓋時，會看到類似以下的 Log，列出可見的比例與覆蓋住廣告的 view，請參考 [addFriendlyObstruction] 進行調整：

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: Visible ratio (39.999996%) is not reached.  Because: 
{
 OnScreen(100.0%) - Overlap(60.0%, <UIView: 0x102028ca0; frame = (41 100; 300 150); ...> = 60.0%,
}
```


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


[iOS 中介服務說明文件]: {{site.baseurl}}/zh-tw/ios/mediation/admob/#customevent
[iOS 測試廣告]: {{site.baseurl}}/zh-tw/ios/banner/#測試廣告
[Vpon FAE]: mailto:fae@vpon.com
[addFriendlyObstruction]: {{site.baseurl}}/zh-tw/ios/addfriendlyobstruction/
