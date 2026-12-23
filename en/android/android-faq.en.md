---
layout:         "android"
title:          "FAQ"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       android/faq/
lang:           "en"
---

# General
---

### Troubleshooting When No Ads To Show
---

When no ad is shown after your application sent an ad request to Vpon, it could be one of the situations below:

* SERVER_ERROR: The ad request was unsuccessful since the server was temporarily unavailable. Please contact [Vpon FAE] if you see this message.
* NO_FILL: The ad request was successful. But you won't see Vpon ad since there was no appropriate ad to deliver in the period. Please try to send the request later or request our test ads for your testing.
* INVALID_REQUEST: The ad request was invalid. Please confirm that you have applied a correct License Key with the right platform and ad format setting to request ads.

If you still cannot find out why ads are not showing, please send the information below to [Vpon FAE]:

* License Key
* Time of occurrence (with time zone)
* Vpon SDK version
* Package name and version of your app
* Device model and Android version
* The Log and errorCode you received


# Android
---

### How Can I Check Which SDK Version I Am Using?
---

Please filter the Log by `tag:VPON` in Logcat. You will see Log as below when your app creates an ad object:

```
I/VPON: [::SDK-VERSION::]  v5.8.0
```

> **Note:** The version is not printed again when you call `loadAd()` on the same banner ad object.


### How Can I Check If The Ad Is Displayed Properly?
---

The instructions below apply to Vpon SDK v5.8.0 and above. Please filter the Log by `tag:VPON` in Logcat, and check if all of the three items below occur (the order may vary by ad format):

| Item | What you will see | If not, please check |
|---|---|---|
| Ad received | Your app receives the `onAdLoaded` callback (not printed in the Log) | The errorCode of `onAdFailedToLoad`, and the Log of a failed ad request below |
| Ad shown on the screen | `[::Visible::]  response.code : 200` | Whether the ad has been added to the screen, and is not hidden or moved off the screen |
| Impression sent | `[::Impression::]  response.code : 200` | Whether the ad is covered by other views, translucent, or not sufficiently exposed |

When an ad request fails, you will see Log as below. The format is `[Status Code|Status|Description]`:

```
W/VPON: [::AD-REQ-RESPONSE::]  [-8|INVALID_REQUEST|unknown license]
```

When the ad is covered by other views, you will see Log as below, which shows the visible ratio and the view that covers the ad. Please refer to [addFriendlyObstruction] to adjust it:

```
W/VPON: [::AbsExposureListener::]  <License Key>: Visible ratio (32.41%) is not reach. Because:
{
OnScreen(100.00%) - Overlap(67.59%, android.view.View{df7d81e VFED..C.. ........ 0,275-1080,878} = 32.41%
}
```


### Is It Necessary To Add All Vpon Recommend Privacy Permissions To My App?
---

No, please refer to [Android SDK Permission Setting] to add required permissions. And you can add the optional permissions for your requirement.

Since that the optional permissions will help us to optimize ad performance and user experience, we recommend that you can add the optional permissions on the occasion that can be complicant with the platform restrictions and privacy regulation.


<br>

### Errors Occurred While Importing Vpon SDK
---

Please refer to the instruction below to simply troubleshoot and fix the errors.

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

Vpon SDK uses Retrofit internally. When integrating via Gradle and Vpon's Maven repository, Retrofit is automatically resolved as a transitive dependency. This error occurs only if the SDK was imported manually without its transitive dependencies—please refer to [Import 3rd-party Library].


#### minSdkVersion

```
Manifest merger failed : uses-sdk:minSdkVersion 19 cannot be smaller than version 21 declared in library [com.vpon:vpadnSDK:5.8.0]
    Suggestion: use a compatible library with a minSdk of at most 19,
        or increase this project's minSdk version to at least 21,
        ...
```

Vpon SDK supports minSdkVersion Android 5.0 (API Level 21) and above. Please make sure you have adjusted the minSdkVersion of your app to API Level 21 or above.


<!-- #### VpadnActivity

```
E/VPADN: [::VponInterstitialAdController::]  Don't add com.vpadn.widget.VpadnActivity to your AndroidManifest.xml
```

Please follow [Vpon 串接說明文件] to add VpadnActivity in your AndroidManifest.xml
如果您要使用 Vpon 的插頁廣告的話，請務必按照 [Vpon 串接說明文件]，在您的 AndroidManifest.xml 中加入 VpadnActivity -->

<br>

### Can I Display Native Ad Via AdMob (Google Ad Manager)?

---

Vpon support to display Native Ad via AdMob (Google Ad Manager) Custom Event. Please refer to [Android Mediation Instruction] to finish your setting on AdMob.


<br>

### How Can I Test The Ads Uf I Got NO_FILL?
---

Please try to request Vpon Test Ads for your testing. To display Vpon Test Ads, please refer to [Android Test Ads].


[Android SDK Permission Setting]: {{site.baseurl}}/android/integration-guide/#permission
[Import 3rd-party Library]: {{site.baseurl}}/android/integration-guide/#3rd-party-library
[Android Mediation Instruction]: {{site.baseurl}}/android/mediation/admob/#customevent
[Android Test Ads]: {{site.baseurl}}/android/#license-key-for-testing
[Vpon FAE]: mailto:fae@vpon.com
[addFriendlyObstruction]: {{site.baseurl}}/android/addfriendlyobstruction/
