---
layout: "ios"
title: "iOS - 串接說明"
lead: ""
description:
keywords: 'Keywords for this page, in the meta data'
permalink: /zh-tw/ios/integration-guide/
lang: "zh-tw"
---
# 串接準備
---
在開始串接 SDK 前，請確認您已經擁有 Vpon 開發商帳號，並已經取得您的 License Key。如果您還沒完成註冊，請先[註冊帳號]。

取得 Vpon 開發商帳號後，只要在您的 Xcode 專案中導入 SDK，並在程式碼中加入相關指令即可。

# 導入 SDK
---
Vpon iOS SDK 透過 **Swift Package Manager (SPM)** 發佈與安裝。

### 1. 在 Xcode 加入套件相依

1. 在 Xcode 選單選擇 **File > Add Package Dependencies…**
2. 輸入套件網址：
   ```
   https://github.com/vpon-sdk/VpadnSDK-iOS-SPM
   ```
3. 選擇版本規則（Dependency Rule）：
   * **最低支援 iOS 16.0 以上（建議）**：選擇 **Up to Next Major Version**，填入 `{{site.i_version}}`。
   * **仍需支援 iOS 12.0 – 15.x**：選擇 **Exact Version**，填入 `5.8.0`。
4. 將 **`VpadnSDKAdKit`** 加入您的 App Target。

若使用 `Package.swift`，請加入以下相依設定：

```swift
dependencies: [
    .package(url: "https://github.com/vpon-sdk/VpadnSDK-iOS-SPM.git", from: "{{site.i_version}}"),
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "VpadnSDKAdKit", package: "VpadnSDK-iOS-SPM"),
        ]
    ),
]
```

### 2. 加入 `-ObjC` Linker Flag

使用 Swift Package Manager 導入時，請手動在 App Target 加入 `-ObjC`，避免執行時發生閃退：

1. 在 Xcode 選擇您的 **App Target**。
2. 切換至 **Build Settings**，搜尋 **Other Linker Flags**。
3. 加入 `-ObjC`。

> **Note（CocoaPods 說明）**：`5.8.0` 為 CocoaPods 上的最終版本，後續版本（自 `5.8.2` 起）僅透過 Swift Package Manager 發佈。既有透過 `pod 'VpadnSDK'` 安裝的專案可繼續使用 `5.8.0`；若要升級至 `5.8.2` 以上版本，請先從 `Podfile` 移除 `pod 'VpadnSDK'` 並執行 `pod install`，再改用 Swift Package Manager 安裝。

<!-- ## 手動 (手動下載並串接) {#manual-sdk}
---

在開始進行手動串接前，請先[由此下載最新版本的 Vpon SDK](../download)。

首先，對專案按下右鍵，選擇 `Add Files to your project`
<img src="{{site.imgurl}}/ios_framework_8.png" alt="" class="width-300" />

接著，將 `VpadnSDKAdKit.xframework` 加至專案中
![]({{site.imgurl}}/ios_framework_9.png)

請至專案設定選項中的 `General` 標籤下確認 `Linked Frameworks and Libraries` 內是否已加入此 framework
![]({{site.imgurl}}/ios_framework_10.png)

再切換到專案設定選項中的 `Build Settings` 標籤，在 `Other Linker Flags`輸入`-ObjC`
![]({{site.imgurl}}/ios_framework_6.png)

最後，在專案程式碼中加入 “@import VpadnSDKAdKit” 導入 SDK

```objc
@import VpadnSDKAdKit
```
![]({{site.imgurl}}/ios_framework_5.png) -->


<!-- ### Fundamental SDK

**Note:** Vpon 將從 SDK v5.3.1 後停止支援 Fundamental SDK，如果您仍在使用 Fundamental SDK，我們建議您盡快改為使用 Framework SDK。

解壓縮後的 Fundamental SDK 包含 Objective-C 標頭、一個執行期間程式庫。要在應用程式中加入 Vpon 廣告，您必須完成三個步驟：

1. 在專案中加入 `ios-vpadn-sdk.a` 及 Header 檔
2. 加入相關所需的 framework
3. 修改 Build Settings 中的設定

> **Note**：上述三項缺一不可，請務必完成！

#### 1. 新增 SDK lib
1.1 解壓縮後的 SDK 包含一個 .a 檔、及數個標頭檔。對 Xcode 中的專案按一下滑鼠右鍵，然後選取 [Add Files to your_project...] (在 "your_project" 中新增檔案)。
![IOS-add-file_vpadn.png]
1.2 接著在 SDK 中選取 `libAdOn.a`, `VpadnBanner.h` 與 `VpadnInterstitial.h` 等檔案
<img src="{{site.imgurl}}/IOS-add-lib&header_vpadn.png" alt="" class="width-300"/>

#### 2. 新增 Framework
SDK lib 會參照 iOS 的 framework，因此您必須加入必要的 framework。<br>

`AdSupport`, <br>
`AssetsLibrary`, <br>
`AudioToolbox`, <br>
`AVFoundation`, <br>
`CoreFoundation`, <br>
`CoreGraphics`, <br>
`CoreLocation`, <br>
`CoreMedia`, <br>
`CoreMotion`, <br>
`CoreTelephony`, <br>
`EventKit`, <br>
`Foundation`, <br>
`MediaPlayer`, <br>
`MessageUI`, <br>
`MobileCoreServices`, <br>
`QuartzCore`, <br>
`Security`, <br>
`StoreKit`, <br>
`SystemConfiguration`, <br>
`UIKit`

欲加入這些 Framework，請先點擊您的專案，開啟 `Build Phases` 標籤下的 `Link Binary With Libraries` 選單，點 `+` 加入 iOS SDK 中的架構。
![IOS-add-frameworks_vpadn]

#### 3. 修改 Building Settings 中的設定

在 `Build Settings` 內 `Other Linker Flags` 填入 `-all_load` 與 `-ObjC`，並把 `Summary` 下的 `AdSupport` 設為 `Optional` -->


# 初始化 SDK {#initial-sdk}
---
請務必參考以下指示初始化 SDK。

### Objective-C

若您是使用 Objective-C，請在您的 AppDelegate.m 中，加入以下程式碼：

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    // Vpon SDK initialization
    VponAdConfiguration *config = VponAdConfiguration.shared;
    config.logLevel = VponLogLevelDefault;
    [config initializeSdk];

    return YES;
}
```

### Swift

若您是使用 Swift，請在您的 AppDelegate.swift 中，加入以下程式碼：

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions:
    [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

    // Vpon SDK initialization
    let config = VponAdConfiguration.shared
    config.logLevel = .default
    config.initializeSdk()

    return true
}
```

>**Note:**
>
>* 為配合第三方追蹤要求，Vpon SDK 會在初始化時，將 App 的 Audio Session Category 設為 `AVAudioSessionCategoryPlayBack / OptionsWithMixWithOthers` (當有音樂要播放時，App 將以混音形式播放音樂，且不會受實體音量鍵的影響)。您可以在初始化後，重新指定及啟用 Audio Session Category。如果您不希望 Vpon SDK 更動 Audio Session Category，請參考[進階設定]進行對應調整。


# Usage Description
---

Vpon SDK 支援多種廣告表現形式。依您的 App 所支援的互動廣告功能而定，以下為 `Info.plist` 中可能相關的選填權限：

```xml
<key>NSCalendarsWriteOnlyAccessUsageDescription</key>
<string>用於在互動廣告獲得您的操作確認後，將活動資訊加入行事曆。</string>
<key>NSCalendarsUsageDescription</key>
<string>用於在互動廣告獲得您的操作確認後，將活動資訊加入行事曆。</string>
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>在您已授權定位權限的前提下，用於提供更貼近所在位置的廣告內容。</string>
<key>NSLocationUsageDescription</key>
<string>在您已授權定位權限的前提下，用於提供更貼近所在位置的廣告內容。</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>在您已授權定位權限的前提下，用於提供更貼近所在位置的廣告內容。</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>用於在互動廣告需要儲存活動圖片時，將廣告圖片寫入相簿。</string>
```

>**Note:**
>
>* **定位（Location）：** Vpon SDK 不會自行向使用者彈出定位權限請求，僅在您的 App 本身已取得使用者定位授權時才會讀取裝置位置（亦可透過 `VponAdConfiguration.shared.locationManager.isEnable = false` 停用）。
>* **相簿（Photo Library）：** `NSPhotoLibraryUsageDescription` 為選填，僅在需支援 MRAID `storePicture` 將廣告圖片存至相簿時才需要（僅寫入相簿，SDK 不會讀取或上傳使用者照片）。
>* **行事曆（Calendar）：** `NSCalendarsWriteOnlyAccessUsageDescription`（iOS 17+）與 `NSCalendarsUsageDescription`（相容 iOS 16）為選填，僅在特定互動廣告需新增行事曆事件時使用。




<!-- # App Transport Security
---
iOS9 更新了安全條款 App Transport Security (ATS)，請參考 [iOS9 ATS] 來修改部份設定 -->

# Tips
---
關於更多廣告形式的呈現，請參考：

* [橫幅廣告][1]
* [插頁廣告][2]
* [原生廣告][3]
* [中介服務][4]


[IOS-add-file_vpadn.png]: {{site.imgurl}}/IOS-add-file_vpadn.png
[IOS-add-frameworks_vpadn]: {{site.imgurl}}/IOS-add-frameworks_vpadn.png
[iOS9 ATS]: {{site.baseurl}}/zh-tw/ios/latest-news/ios9ats/
[Adapter or Custom Events]: {{site.baseurl}}/zh-tw/ios/download/#adapter-download
[Sample Codes]: {{site.baseurl}}/zh-tw/ios/download/#sample-code-download

[註冊帳號]: {{ site.baseurl }}/zh-tw/ios/registration/
[1]:{{ site.baseurl }}/zh-tw/ios/banner/
[2]:{{ site.baseurl }}/zh-tw/ios/interstitial/
[3]:{{ site.baseurl }}/zh-tw/ios/native/
[4]:{{ site.baseurl }}/zh-tw/ios/mediation/
[進階設定]:{{ site.baseurl }}/zh-tw/ios/custom-request-params/#audio

<!--
1. 串接**橫幅廣告**時會進行`遮蔽偵測`，若部分廣告被遮蔽而使廣告無法通過遮蔽偵測，會無法顯示`didImpression`，請注意！看到 `didImpression`的log才是正確的串接完成。
-->