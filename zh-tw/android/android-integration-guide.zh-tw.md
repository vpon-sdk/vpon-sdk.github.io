---
layout:         "android"
title:          "Android - 串接說明"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       zh-tw/android/integration-guide/
lang:           "zh-tw"
---
# 串接準備
---
在開始串接 SDK 前，請確認您已經擁有 Vpon 開發商帳號，並已經取得您的 License Key。如果您還沒完成註冊，請先[註冊帳號]。

取得 Vpon 開發商帳號後，請參考以下說明完成 Vpon Android SDK 的串接：

1. 導入 SDK 到您的專案中
2. 加入所需的 3rd-party Library
3. 確認 AndroidManifest.xml 中的 Activity 設定（VponAdActivity 已由 SDK 宣告）
4. 在 AndroidManifest.xml 中設定必要的 Permission
5. 在 Application 或 MainActivity 初始化 SDK

# 導入 SDK
---
您可以使用 Gradle 來導入 Vpon SDK。

開啟 Android Studio Project 層級的 `build.gradle` 檔案，在下方所示 allprojects 的 repositories 加入 Maven Repository

```javascript
allprojects {
    repositories {
        maven{
            url 'https://m.vpon.com/sdk/android/maven'
        }
    }
}
```

加入 Maven Repository 後，開啟 App 層級下的 `build.gradle` 加入 Vpon SDK 指定版本的編譯相依性

```javascript
dependencies {
    ...
    implementation 'com.vpon:vpadnSDK:latest.release'
}
```


<!-- ## 手動 (手動下載並串接) {#manual-sdk}
---
要手動在應用程式中加入 Vpon SDK，您需要完成以下步驟：

1. [由此下載最新版本的 Vpon SDK](../download)
2. 在 Android Studio 專案中加入 Vpon SDK

### Android Studio
1. 在 Android 中的應用程式專案找到 `libs` (路徑：`project_name` -> `app` -> `libs`)
![]({{site.imgurl}}/ProjectLibFolder.jpg)

2. 滑鼠右鍵點選 `libs` 後，左鍵點選 [Reveal in Finder]
![]({{site.imgurl}}/DropJarFileToLibFolder.jpg)

3. 將下載下來的 jar / aar 檔複製到 `libs` 資料夾 (也可以直接將 jar / aar 檔拖移至專案的 `libs`)
![]({{site.imgurl}}/MainInterface.jpg)

4. 回到 Android 專案，`libs` 會多出一個 Vpon 的 jar / aar 檔，右鍵點擊 jar / aar 檔並選擇 [Add as library]。再到 App 層級下的 build.gradle，將 dependencies 的部份修改如下：

```xml
dependencies {
    ...
    implementation fileTree(include: ['*.jar', '*.aar'], dir: 'libs')
}
```

如下圖所示，如果 jar /aar 檔被讀到了，將顯示在 dependencies 中
![]({{site.imgurl}}/ModifyBuildGradle2.jpg) -->


# 3rd-party Library
---
透過 Gradle 與 Vpon Maven Repository 導入 Vpon SDK 時，Gradle 會自動帶入以下相依套件，無需手動加入：

* `com.squareup.retrofit2:retrofit`
* `org.jetbrains.kotlin:kotlin-stdlib`
* `org.jetbrains.kotlinx:kotlinx-coroutines-android`
* `com.google.android.gms:play-services-appset`

請在 App 層級的 `build.gradle` 中手動加入以下兩個套件：

* `com.google.android.gms:play-services-ads-identifier` 18.1.0：在 Vpon SDK 中為 `compileOnly` 相依，若您的專案尚未引入該套件（例如透過 `play-services-ads`），請手動加入。
* `androidx.constraintlayout:constraintlayout` 2.1.4 以上：若您的專案尚未引入該套件，請手動加入。

```groovy
dependencies {
    // 若專案尚未引入 Google Play Services Ads Identifier，請手動加入
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
    // 若專案尚未引入 ConstraintLayout（2.1.4 以上），請手動加入
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
}
```


# VponAdActivity
---
Vpon SDK 已在 SDK 本身的 AndroidManifest.xml 中宣告 `com.vpon.ads.VponAdActivity`，建置時會由 manifest merger 自動併入您的 App，不需要在您的 AndroidManifest.xml 中手動加入。

建議您在放置廣告的 Activity 中加入硬體加速，請參考如下：

```xml
<activity
  android:name="com.vpadn.example.MainActivity"
  android:label="@string/app_name"
  android:configChanges="keyboardHidden|orientation"
  android:hardwareAccelerated="true">
  <intent-filter>
    <action android:name="android.intent.action.MAIN"/>
    <category android:name="android.intent.category.LAUNCHER"/>
  </intent-filter>
</activity>
```


# 加入 Permission
---
請在您的 AndroidManifest.xml 加入以下 Permission：

```xml
<!-- Required Permissions -->
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

<!-- Optional Permissions. Use for optimize ad performance -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>
```



# 初始化 SDK {#initial-sdk}
---
為了提高 SDK 的效能，請在 Application 或 MainActivity 初始化 SDK：

```java
// Initial SDK in Application
public class CustomApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        VponMobileAds.initialize(getBaseContext());
    }
}
```




# Proguard Configuration
---
請在 Proguuard Config 中增加以下設定：

```xml
-dontwarn c.**
-dontwarn com.vpon.**
-dontwarn vpadn.**
-keep class c.**{ *; }
-keep class com.vpon.** { *; }
-keep class vpon.** { *; }
-keep class com.vpadn.** { *; }
-keep class vpadn.** { *; }

<!-- ----------- require since 4.8.0 --------- -->
-dontnote retrofit2.Platform
-dontwarn retrofit2.Platform$Java8
-dontwarn okhttp3.internal.platform.*
-keepattributes Exceptions
-keepattributes Signature
-dontwarn okio.**
-dontwarn javax.annotation.**
```
 




# Tips
---
關於更多廣告形式的呈現，請參考：

* [橫幅廣告][1]
* [插頁廣告][2]
* [原生廣告][3]
* [中介服務][4]


[註冊帳號]: {{ site.baseurl }}/zh-tw/android/registration/
[1]:{{ site.baseurl }}/zh-tw/android/banner/
[2]:{{ site.baseurl }}/zh-tw/android/interstitial/
[3]:{{ site.baseurl }}/zh-tw/android/native/
[4]:{{ site.baseurl }}/zh-tw/android/mediation/