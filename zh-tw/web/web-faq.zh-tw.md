---
layout:         "web"
title:          "常見問題"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       /zh-tw/web/faq/
lang:           "zh-tw"
---

# General
---

### 廣告沒有成功展示時的狀況判斷
---

當您的網站向 Vpon 發出廣告請求而沒有廣告展示時，可能是以下幾種狀況：

* SERVER_ERROR：廣告請求失敗，表示 Vpon Ad Server 無法回應您的廣告請求，請盡速與 [Vpon FAE] 聯繫
* NO_FILL：廣告請求成功，但由於當下的廣告檔期安排，暫無廣告回傳，建議可以稍候再進行測試，或是使用測試廣告以確保每次廣告請求都有廣告回傳
* INVALID_REQUEST：廣告請求失敗，表示廣告請求中傳入的參數有誤，請檢查是否使用了對應正確平台、版位的 Vpon License Key 來進行廣告請求

如果您仍無法確認沒有廣告展示的原因，請將以下資訊提供給 [Vpon FAE]，我們會協助您確認沒有廣告顯示的原因：

* License Key
* 發生時間 (含時區)
* 網站網址
* 裝置型號、系統版本與瀏覽器版本
* 收到的 Log


# Web
---

### 如何查看廣告請求的回應狀態？
---

請在廣告標籤中設定 `debug="true"`，重新載入頁面後，即可在瀏覽器開發者工具的 Console 中，看到類似以下的 Log：

```
Vpadn-Status-Code -> -2
Vpadn-Status-Desc -> banner position with ad format not consistent
Vpadn-Status -> INVALID_REQUEST
```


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

### 可以在 iOS App 的 Webview 中串接 Vpon Web SDK 嗎？
---

您可以透過 Webview 串接 Vpon Web SDK，在串接時，請務必確認以下項目：

* 請在 Vpon 開發者後台申請一組平台為`行動版網頁`的 License Key
* 請確保 Webview 內的廣告被點擊後，會跳轉至瀏覽器並完整顯示 Landing Page

若您是使用 `WKWebView` 來展示廣告，為確保廣告被點擊後會跳轉至瀏覽器並完整顯示 Landing Page，請務必實作 `WKUIDelegate`。

```objc
// WKUIDelegate Sample Code

- (WKWebView *)webView:(WKWebView *)webView createWebViewWithConfiguration:(WKWebViewConfiguration *)configuration forNavigationAction:(WKNavigationAction *)navigationAction windowFeatures:(WKWindowFeatures *)windowFeatures {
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



[Web SDK Callback Function]: {{site.baseurl}}/zh-tw/web/original-banner/#callback
[Vpon FAE]: mailto:fae@vpon.com