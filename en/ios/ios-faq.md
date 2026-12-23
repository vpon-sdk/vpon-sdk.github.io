---
layout:         "ios"
title:          "FAQ"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       ios/faq/
lang:            "en"
---

# General
---

### Troubleshooting When No Ads To Show
---

When no ad is shown after your application or website sent an ad request to Vpon, it could be one of the situations below:

* SERVER_ERROR: The ad request was unsuccessful since the server was temporarily unavailable. Please contact [Vpon FAE] if you see this message.
* NO_FILL: The ad request was successful. But you won't see Vpon ad since there was no appropriate ad to deliver in the period. Please try to send the request later or request our test ads for your testing.
* INVALID_REQUEST: The ad request was invalid. Please confirm that you have applied a correct License Key with the right platform and ad format setting to request ads.

If you still cannot find out why ads are not showing, please send the information below to [Vpon FAE]:

* License Key
* Time of occurrence (with time zone)
* Vpon SDK version
* Package name / Bundle ID and version of your app, or the URL of your website
* Device model and OS version, or browser version
* The Log, errorCode or Error you received


# iOS
---

### How Can I Check If The Ad Is Displayed Properly?
---

The instructions below apply to Vpon SDK v5.8.0 and above. Please set `logLevel` to `.default`, filter the Log by `<VPON>` in Xcode Console, and check the three items below in order:

| Item | What you will see | If not, please check |
|---|---|---|
| Ad received | `[AD LIFECYCLE] Received invoked` | Whether `initializeSdk()` has been called, and the Error your app receives |
| Ad shown on the screen | `[AD LIFECYCLE] OnShow invoked` | Whether the ad has been added to the screen, and is not hidden or moved off the screen |
| Impression sent | `Send on impression successfully (1/1)` | Whether the ad is covered by other views, translucent, or not sufficiently exposed |

When no ad is returned, your app will receive an Error as below. SERVER_ERROR, NO_FILL and INVALID_REQUEST all return the same Error and cannot be told apart in the app:

```
Error Domain=com.vpon.vpadnsdk Code=-999 "No ads"
```

When the ad is covered by other views, you will see Log as below, which shows the visible ratio and the view that covers the ad. Please refer to [addFriendlyObstruction] to adjust it:

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: Visible ratio (39.999996%) is not reached.  Because: 
{
 OnScreen(100.0%) - Overlap(60.0%, <UIView: 0x102028ca0; frame = (41 100; 300 150); ...> = 60.0%,
}
```


### Can I Display Native Ad Via AdMob (Google Ad Manager)?

---

Vpon support to display Native Ad via AdMob (Google Ad Manager) Custom Event. Please refer to [iOS Mediation Instruction] to finish your setting on AdMob.

Please make sure the SDK and adapter versions you're using meet the requirements below (via Swift Package Manager):

* **iOS 16.0+ (Recommended)**:
  * Google Mobile Ads SDK `12.x – 13.x`
  * Vpon iOS SDK `5.8.2` or above (`5.8.x`)
  * Vpon AdMob Adapter `3.0.0` or above
* **iOS 12.0 – 15.x**:
  * Google Mobile Ads SDK `12.x`
  * Vpon iOS SDK `5.8.0`
  * Vpon AdMob Adapter `2.2.1`


<br>

### Can I Integrate Vpon Web SDK To Display Ads In iOS Webview?
---

Yes, and please confirm below items if you're trying to display Vpon ads in iOS Webview:

* Create a new License Key for `Mobile Web` in Vpon Publisher Panel
* Make sure the Landing Page will be opened in the browser if the ads be clicked

You must implement `WKUIDelegate` to handle the click action if you're trying to display `WKWebView` to display Vpon ads.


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

### How Can I Test The Ads Uf I Got NO_FILL?
---

Please try to request Vpon Test Ads for your testing. To display Vpon Test Ads, please refer to [iOS Test Ads].


<br>

### Unable to connect IBOutlet to VponNativeAdView
---

When integrating `VpadnSDKAdKit` via Swift Package Manager, Interface Builder may not automatically list `VponNativeAdView` outlets in the Connections Inspector.

Add a new header file `VponNativeAdViewCopy.h` to your Xcode project (**for both Objective-C and Swift projects**) with the following content, and **do NOT check any target** in Target Membership when adding the file:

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

Return to your `.xib` file and all 10 `IBOutlet` properties will appear in the Connections Inspector for linking.


[iOS Mediation Instruction]: {{site.baseurl}}/ios/mediation/admob/#customevent
[iOS Test Ads]: {{site.baseurl}}/ios/banner/#request-for-test-ad
[Vpon FAE]: mailto:fae@vpon.com
[addFriendlyObstruction]: {{site.baseurl}}/ios/addfriendlyobstruction/
