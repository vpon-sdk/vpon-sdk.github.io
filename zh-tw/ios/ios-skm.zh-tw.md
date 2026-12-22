---
layout: "ios"
title: "iOS - Vpon SDK Integration Guideline"
lead: ""
description:
keywords: 'Keywords for this page, in the meta data'
permalink: /zh-tw/ios/guideline
lang: "zh-tw"
---

# Vpon SDK Integration
---

## Import Vpon SDK
---

Vpon iOS SDK 透過 **Swift Package Manager（SPM）** 發佈：

1. 在 Xcode 選單選擇 **File > Add Package Dependencies…**
2. 輸入套件網址：
   ```
   https://github.com/vpon-sdk/VpadnSDK-iOS-SPM
   ```
3. 依 App 的最低支援版本選擇版本規則：
   * **iOS 16.0 以上**：選擇 **Up to Next Major Version**，輸入 `{{site.i_version}}`。
   * **仍需支援 iOS 12.0 – 15.x**：選擇 **Exact Version**，輸入 `5.8.0`。
4. 將 **`VpadnSDKAdKit`** 加入 App Target。
5. 切換到 App Target 的 `Build Settings` 標籤，在 `Other Linker Flags` 輸入 `-ObjC`（使用 SPM 時 Xcode 不會自動加入，缺少會在執行時閃退）。
![]({{site.imgurl}}/ios_framework_6.png)

詳細步驟請參考[串接說明]({{ site.baseurl }}/zh-tw/ios/integration-guide/)。


# 初始化 SDK 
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

    VponAdRequestConfiguration *reqConfig = VponAdRequestConfiguration.shared;
    reqConfig.networkId = VponNetworkIdSKM;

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

        let reqConfig = VponAdRequestConfiguration.shared
        reqConfig.networkId = .SKM

        return true
    }
```

>**Note:**
>
>* 為配合第三方追蹤要求，Vpon SDK 會在初始化時，將 App 的 Audio Session Category 設為 `AVAudioSessionCategoryPlayBack / OptionsWithMixWithOthers` (當有音樂要播放時，App 將以混音形式播放音樂，且不會受實體音量鍵的影響)。您可以在初始化後，重新指定及啟用 Audio Session Category。如果您不希望 Vpon SDK 更動 Audio Session Category，請參考[進階設定]進行對應調整。


## Usage Description
---

Vpon SDK 支援多種廣告表現形式。依您的 App 所支援的互動廣告功能而定，以下為 `Info.plist` 中可能相關的選填權限：

```xml
<key>NSCalendarsWriteOnlyAccessUsageDescription</key>
<string>App 中的行銷內容會將特定的行銷活動進行時間記錄在您的行事曆上</string>
<key>NSCalendarsUsageDescription</key>
<string>App 中的行銷內容會將特定的行銷活動進行時間記錄在您的行事曆上</string>
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>在您已授權定位權限的前提下，App 將針對您所在的位置提供更精準的行銷廣告</string>
<key>NSLocationUsageDescription</key>
<string>在您已授權定位權限的前提下，App 將針對您所在的位置提供更精準的行銷廣告</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>在您已授權定位權限的前提下，App 將針對您所在的位置提供更精準的行銷廣告</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>App 中的行銷內容需要將廣告圖片儲存至您的相簿</string>
```

當您完成 Vpon SDK 的串接後，可以參考以下說明決定是否於專案中新增 Usage Description：

| 權限 | 說明與參考描述 |
|:-----|:----|
| Calendars | 選填（`NSCalendarsWriteOnlyAccessUsageDescription` / `NSCalendarsUsageDescription`）。App 中的行銷內容會將特定的行銷活動進行時間記錄在您的行事曆上 |
| Location | Vpon SDK 不會自行要求定位權限，僅在 App 已取得定位授權時使用。參考描述：App 將針對您所在的位置提供更精準的行銷廣告 |
| PhotoLibrary | 選填（僅支援 `storePicture` 存圖時需要，SDK 僅寫入不讀取也不上傳照片）。參考描述：App 中的行銷內容需要將廣告圖片儲存至您的相簿 |

>**Note**: 以上權限皆為選填，僅在部分客製化廣告需將活動加入行事曆或儲存廣告圖片至相簿時才會用到；SDK 不使用相機，亦不會自行請求定位權限或上傳使用者相片。

# 取得 VponID
---

請使用以下方式取得 VponID:

```Swift
let vponId = VponAdConfiguration.shared.getVponID()
```

使用以上 API 取得的 VponID 格式將如下：

```
v1_89177a51-1708-46ad-a38a-03a4c37e6f2d.1722917052121
```

[進階設定]:{{ site.baseurl }}/zh-tw/ios/custom-request-params/#audio