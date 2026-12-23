---
layout:         "android"
title:          "Android SDK"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       android/integration-guide/
lang:           "en"
---
# Prerequisites
----
Before you start to integrate Vpon SDK, please make sure you already have your own Vpon Publisher Account and get your License Key. [Register as a Vpon Publisher] if you haven't own your Publisher Account.

Once you have your own Publisher Account, follow the instruction below to integrate Vpon Android SDK:

1. Import SDK to your project
2. Import required 3rd-party Library
3. Check the Activity setting in your AndroidManifest.xml (VponAdActivity is declared by the SDK)
4. Add required Permission to your AndroidManifest.xml
5. Initialize SDK in your Application or MainActivity


# Import SDK to your project
---
You can install Vpon SDK throught Gradle.

Add Vpon's Maven repository in `allprojects` section in the project-level `build.gradle` file.

```javascript
allprojects {
    repositories {
        maven{
            url 'https://m.vpon.com/sdk/android/maven'
        }
    }
}
```

Add the dependency with a specified version of Vpon SDK in the app-level `build.gradle` file.

```javascript
dependencies {
    ...
    implementation 'com.vpon:vpadnSDK:latest.release'
}
```


<!-- ## Integrate SDK manually {#manual-sdk}
---
Please follow the instruction below to integrate Vpon SDK to your application manually:

1. [Download latest Vpon SDK here](../download)
2. Import Vpon SDK to your Android Studio project


### Android Studio
---
1. Find `libs` in your Android project (Directory：Project Name -> app -> libs)
![]({{site.imgurl}}/ProjectLibFolder.jpg)

2. Right click on `libs` and choose to `Reveal in Finder`
![]({{site.imgurl}}/DropJarFileToLibFolder.jpg)


3. Move the SDK (.jar / .aar) to `libs` (You can also grab the file into `libs` in IDE)
![]({{site.imgurl}}/MainInterface.jpg)

4. Go back to your Android project and you will see the SDK (.jar / .aar) we just added shows in the [libs] folder. Right click on the SDK (.jar) and choose `Add as library` to link reference.

Open build.gradle in App-level, modify dependencies as below:

```xml
dependencies {
    ...
    implementation fileTree(include: ['*.jar', '*.aar'], dir: 'libs')
}
```

Please check the build.gradle to see if the .jar / .aar file show in the dependencies as the picture below:
![]({{site.imgurl}}/ModifyBuildGradle2.jpg) -->


# 3rd-party Library
---
When integrating Vpon SDK via Gradle and Vpon's Maven repository, Gradle automatically resolves the following dependencies. You do not need to declare them manually:

* `com.squareup.retrofit2:retrofit`
* `org.jetbrains.kotlin:kotlin-stdlib`
* `org.jetbrains.kotlinx:kotlinx-coroutines-android`
* `com.google.android.gms:play-services-appset`

Please add the following two libraries to your app-level `build.gradle` manually:

* `com.google.android.gms:play-services-ads-identifier` 18.1.0: declared as `compileOnly` by Vpon SDK. Add it if your app does not already include it (e.g., via `play-services-ads`).
* `androidx.constraintlayout:constraintlayout` 2.1.4 or above: add it if your project does not already include it.

```groovy
dependencies {
    // Required if your app does not already include Google Play Services Ads Identifier
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
    // Required if your project does not already include ConstraintLayout (2.1.4 or above)
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
}
```


# VponAdActivity
---
Vpon SDK already declares `com.vpon.ads.VponAdActivity` in its own AndroidManifest.xml, and the manifest merger will merge it into your app automatically. You don't need to add it to your AndroidManifest.xml manually.

We recommend that you can add the scripts below to your Activity which contain ads to accelerate hardware performance.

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


# Permission
---
Add permissions below to your AndroidManifest.xml.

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

# SDK Initialization {#initial-sdk}
---

In order to enhance SDK performance, please follow the instruction below to initialize SDK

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
Please add the setting below in your Proguard Config:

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
For more ad types, please refer to:

* [Banner Ad][1]
* [Interstitial Ad][2]
* [Native Ad][3]
* [Mediation][4]


[Register as a Vpon Publisher]: {{ site.baseurl }}/android/registration/
[1]:{{ site.baseurl }}/android/banner/
[2]:{{ site.baseurl }}/android/interstitial/
[3]:{{ site.baseurl }}/android/native/
[4]:{{ site.baseurl }}/android/mediation/