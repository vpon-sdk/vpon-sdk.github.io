---
layout:         "android"
title:          "常見問題"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       /zh-tw/android/faq/
lang:           "zh-tw"
---

# General
---

### 廣告沒有成功展示時的狀況判斷
---

當您的應用程式向 Vpon 發出廣告請求而沒有廣告展示時，可能是以下幾種狀況：

* SERVER_ERROR：廣告請求失敗，表示 Vpon Ad Server 無法回應您的廣告請求，請盡速與 [Vpon FAE] 聯繫
* NO_FILL：廣告請求成功，但由於當下的廣告檔期安排，暫無廣告回傳，建議可以稍候再進行測試，或是使用測試廣告以確保每次廣告請求都有廣告回傳
* INVALID_REQUEST：廣告請求失敗，表示廣告請求中傳入的參數有誤，請檢查是否使用了對應正確平台、版位的 Vpon License Key 來進行廣告請求

如果您仍無法確認沒有廣告展示的原因，請將以下資訊提供給 [Vpon FAE]，我們會協助您確認沒有廣告顯示的原因：

* License Key
* 發生時間 (含時區)
* Vpon SDK 版本
* App 的 Package Name 與版本
* 裝置型號與 Android 版本
* 收到的 Log 與 errorCode


# Android
---

### 如何確認目前使用的 SDK 版本？
---

請在 Logcat 中以 `tag:VPON` 篩選 Log。App 建立廣告物件時，會看到類似以下的 Log：

```
I/VPON: [::SDK-VERSION::]  v5.8.0
```

> **Note:** 同一個橫幅廣告物件再次呼叫 `loadAd()` 時，不會重複印出版本。


### 如何確認廣告是否正常展示？
---

以下說明適用於 Vpon SDK v5.8.0 及以上版本。請在 Logcat 中以 `tag:VPON` 篩選 Log，並確認以下三項是否都有出現 (先後順序可能因廣告格式而不同)：

| 項目 | 正常時會看到 | 沒有看到時，請檢查 |
|---|---|---|
| 取得廣告 | App 收到 `onAdLoaded` callback (不會印在 Log 中) | `onAdFailedToLoad` 的 errorCode，以及下方廣告請求失敗的 Log |
| 廣告出現在畫面上 | `[::Visible::]  response.code : 200` | 廣告是否已加到畫面上，且沒有被隱藏或移出畫面 |
| 送出曝光 | `[::Impression::]  response.code : 200` | 廣告是否被其他 view 覆蓋、設為半透明，或露出的範圍不足 |

當廣告請求失敗時，會看到類似以下的 Log，格式為 `[狀態碼|狀態|說明]`：

```
W/VPON: [::AD-REQ-RESPONSE::]  [-8|INVALID_REQUEST|unknown license]
```

當廣告被其他 view 覆蓋時，會看到類似以下的 Log，列出可見的比例與覆蓋住廣告的 view，請參考 [addFriendlyObstruction] 進行調整：

```
W/VPON: [::AbsExposureListener::]  <License Key>: Visible ratio (32.41%) is not reach. Because:
{
OnScreen(100.00%) - Overlap(67.59%, android.view.View{df7d81e VFED..C.. ........ 0,275-1080,878} = 32.41%
}
```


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


<!-- <br>

### 在 Google Play 上架審核時，因為所含 SDK 預設會收集裝置的位置資訊或在背景中收集地理位置資訊而遭拒絕上架
---

Vpon SDK 僅會在 App 經 User 同意提供權限後，嘗試抓取地理位置資訊。對於這些資訊的使用，可以參考我們的[隱私條款]。

Google Play 近期開始要求 App 對於隱私資料的收集與使用訊息揭露要保持一致性，請參考以下資訊以通過 Google Play 的隱私政策審查：

* 請參考 [Android - Privacy Details]，確認 Data Safety Form 有勾選與地理位置資訊的使用用途，包含收集與分享
* 請在 App 中加上隱私政策的連結，並確認隱私政策包含對地理位置資訊收集與使用的說明
* 根據 [Google Play 政策要求]，App 在彈窗向 User 要求提供地理位置資訊權限前，需要以醒目提示說明資料使用的用途。可以參考以下文案：「 App 會收集和使用你的定位資料來提供更合適你的個人化用戶體驗，例如 [特定功能]，以及讓第三方平台提供更合適的廣告。」
* 在審核前，請將曾被 Google Play 拒絕上架的版本移除
* 在審核 (或審核被拒絕後提出申訴) 時，附上 App 的操作影片，影片需包含 Launch App 後如何觸發醒目提示的彈窗、在 User 同意後才顯示要求提供權限的彈窗，並顯示 App 中與該權限相關的功能。關於影片的說明，可以參考 [Google 的 Best Practice]

<br> -->


[Android SDK 權限說明]: {{site.baseurl}}/zh-tw/android/integration-guide/#加入-permission
[3rd-party Library 導入說明]: {{site.baseurl}}/zh-tw/android/integration-guide/#3rd-party-library
[Android 中介服務說明文件]: {{site.baseurl}}/zh-tw/android/mediation/admob/#customevent
[Android 測試廣告]: {{site.baseurl}}/zh-tw/android/#license-key-for-testing
[Vpon FAE]: mailto:fae@vpon.com
[隱私條款]: https://www.vpon.com/en/privacy-policy/
[Google Play 政策要求]: https://support.google.com/googleplay/android-developer/answer/10144311
[Google 的 Best Practice]: https://support.google.com/googleplay/android-developer/answer/11150561
[Android - Privacy Details]: https://wiki.vpon.com/android/app-privacy-details/
[addFriendlyObstruction]: {{site.baseurl}}/zh-tw/android/addfriendlyobstruction/
