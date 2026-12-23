---
layout:         "web"
title:          "Web - FAQ"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       web/faq/
lang:           "en"
---

# General
---

### Troubleshooting When No Ads To Show
---

When no ad is shown after your website sent an ad request to Vpon, it could be one of the situations below:

* SERVER_ERROR: The ad request was unsuccessful since the server was temporarily unavailable. Please contact [Vpon FAE] if you see this message.
* NO_FILL: The ad request was successful. But you won't see Vpon ad since there was no appropriate ad to deliver in the period. Please try to send the request later or request our test ads for your testing.
* INVALID_REQUEST: The ad request was invalid. Please confirm that you have applied a correct License Key with the right platform and ad format setting to request ads.

If you still cannot find out why ads are not showing, please send the information below to [Vpon FAE]:

* License Key
* Time of occurrence (with time zone)
* The URL of your website
* Device model, OS version and browser version
* The Log you received


# Web
---

### How Can I Check The Status Of An Ad Request?
---

Please set `debug="true"` in your ad tag and reload the page. You will see Log as below in the Console of your browser's developer tools:

```
Vpadn-Status-Code -> -2
Vpadn-Status-Desc -> banner position with ad format not consistent
Vpadn-Status -> INVALID_REQUEST
```


### How Can I Test The Ads If I Got NO_FILL?
---

Please follow the sample code below to replace the parameter of vpon_ad_test from `0` to `1` to get Vpon Test Ads for your testing.


```html
<vpon vpon_ad_test="1"
          vpon_ad_licensy_key="License Key"
          vpon_ad_format="320x50_mb"
          debug="true"></vpon>
<script type="text/javascript"  src="https://m.vpon.com/sdk/vpadn-sdk.js"> </script>
```

<br>

### Can I Set Up Passback Ad For Vpon Mobile Web Ads?
---

Please refer to [Web SDK Callback Function] to implement the Passback Ad.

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
            // No ads, do something here.
          } else {
            // Ad Received.
          }
        }
  </script>
```

### Can I Integrate Vpon Web SDK To Display Ads In iOS Webview?
---

Yes, and please confirm below items if you're trying to display Vpon ads in iOS Webview:

* Create a new License Key for `Mobile Web` in Vpon Publisher Panel
* Make sure the Landing Page will be opened in the browser if the ads be clicked

You must implement `WKUIDelegate` to handle the click action if you're trying to display `WKWebView` to display Vpon ads.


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



[Web SDK Callback Function]: {{site.baseurl}}/web/original-banner/#callback
[Vpon FAE]: mailto:fae@vpon.com