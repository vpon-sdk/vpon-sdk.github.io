---
layout: "ios"
title: "iOS - addFriendlyObstruction"
lead: ""
description:
keywords: 'Keywords for this page, in the meta data'
permalink: /zh-tw/ios/addfriendlyobstruction/
lang: "zh-tw"
---
# 概覽
---

為了確保每次的廣告展示都有讓廣告素材確實露出，且符合 Interactive Advertising Bureau (IAB) 及 Media Rating Council (MRC) 提出的廣告可視率標準，一般而言，Vpon SDK 不允許 App 任何的 view 以任何形式覆蓋在 Vpon adview 之上。

考量到 App layout 設計所需，App 可能必須要透過透明或不可見的 view(s) 完成版面的設置。因此，Vpon 根據 OM (Open Measurement) SDK Framework 推出 addFriendlyObstruction 的新介面，在無法避免的狀況下，您可以透過 addFriendlyObstruction 的介面，將`實作上必須存在且在視覺上不會影響廣告展示的 view (alpha = 0, Hidden)` 設為 Friendly Obstruction。

本文將引導您完成 addFriendlyObstruction 的實作，請依您串接 SDK 的方式選擇對應的說明。

* [直接串接 Vpon SDK 的設定方式]
* [透過 AdMob Mediation 的設定方式]



## 直接串接 Vpon SDK 的設定方式 {#vponsdk}
---

* 本介面適用於 `Vpon SDK v5.6.0` 及以上版本

當 adview 因為被其它 view(s) 覆蓋住而造成無法成功送出 Impression 時，您會看到類似以下的 Log 提示您覆蓋住廣告的 view(s)：

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: Visible ratio (39.999996%) is not reached.  Because: 
{
 OnScreen(100.0%) - Overlap(60.0%, <UIView: 0x102028ca0; frame = (41 100; 300 150); ...> = 60.0%,
}
```

如果是廣告露出在畫面上的範圍不足，則會看到類似以下的 Log：

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: OnScreen ratio (9.78%) is not reached.
```

請先根據以上 Log，確認覆蓋住廣告的 view(s) 是否可以進行調整，如果確實無法修改，請確認該 view 在視覺上不會影響廣告展示 (alpha = 0, Hidden)，再參考以下範例，在建立 `VponAdRequest` 物件時，將該 view 設為 Friendly Obstruction：


### Objective-C

```objc
VponAdRequest *request = [[VponAdRequest alloc] init];
[request addFriendlyObstruction:_obstructView purpose:VponFriendlyObstructionTypeNotVisible description:@"not visible"];

// addFriendlyObstruction: insert the obstruction view that will be set as Friendly Obstruction
// purpose: define the purpose of Friendly Obstruction
// description: limit at 50 characters and characters contain only `A-z`, `0-9` or a space
```

### Swift

```swift
let request = VponAdRequest()
request.addFriendlyObstruction(obstructView, purpose: .notVisible, description: "not visible")

// addFriendlyObstruction: insert the obstruction view that will be set as Friendly Obstruction
// purpose: define the purpose of Friendly Obstruction
// description: limit at 50 characters and characters contain only `A-z`, `0-9` or a space
```


設置完成後，請確認當廣告露出在頁面上並達到曝光標準後，有印出以下的 Log 代表廣告有成功曝光：

```
<VPON> [NOTE] Send on impression successfully (1/1)
```

> **Note:** Vpon SDK v5.8.0 之前的版本，Log 為 `<VPON> [NOTE] Send impression successfully`。


## 透過 AdMob Mediation 的設定方式 {#admob}
---

* 本介面適用於 `Vpon SDK v5.8.0` 及以上版本
* 本介面適用於 `Vpon AdMob Adapter v2.2.1` 及以上版本（Swift Package Manager）

當 adview 因為被其它 view(s) 覆蓋住而造成無法成功送出 Impression 時，您會看到類似以下的 Log 提示您覆蓋住廣告的 view(s)：

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: Visible ratio (39.999996%) is not reached.  Because: 
{
 OnScreen(100.0%) - Overlap(60.0%, <UIView: 0x102028ca0; frame = (41 100; 300 150); ...> = 60.0%,
}
```

如果是廣告露出在畫面上的範圍不足，則會看到類似以下的 Log：

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: OnScreen ratio (9.78%) is not reached.
```

請先根據以上 Log，確認覆蓋住廣告的 view(s) 是否可以進行調整，如果確實無法修改，請確認該 view 在視覺上不會影響廣告展示 (alpha = 0, Hidden)，再參考以下範例，將該 view 設為 Friendly Obstruction。橫幅廣告、插頁廣告與原生廣告都使用同一個 `Extras`（Objective-C 為 `GADExtras`）：

### Objective-C

```objc
GADRequest *request = [GADRequest request];
GADExtras *extra = [[GADExtras alloc] init];
extra.additionalParameters = @{
	@"friendlyObstructions": @[@{ @"view": _obstructView, @"purpose": @(2), @"desc": @"not visible"}]
};
[request registerAdNetworkExtras:extra];

// friendlyObstructions: insert the obstruction view that will be set as Friendly Obstruction
// purpose: define the purpose of Friendly Obstruction
// description: limit at 50 characters and characters contain only `A-z`, `0-9` or a space
```

### Swift

```swift
import GoogleMobileAds

let request = Request()
let extra = Extras()
extra.additionalParameters = [
	"friendlyObstructions": [["view": obstructView, "purpose": 2, "desc": "not visible"]]
]

request.register(extra)

// friendlyObstructions: insert the obstruction view that will be set as Friendly Obstruction
// purpose: define the purpose of Friendly Obstruction
// description: limit at 50 characters and characters contain only `A-z`, `0-9` or a space
```


設置完成後，請確認當廣告露出在頁面上並達到曝光標準後，有印出以下的 Log 代表廣告有成功曝光：

```
<VPON> [NOTE] Send on impression successfully (1/1)
```

> **Note:** Vpon SDK v5.8.0 之前的版本，Log 為 `<VPON> [NOTE] Send impression successfully`。


## Purpose of Friendly Obstruction
---
以下為可以選擇的 Friendly Obstruction 類型：

| Constant | Objective-C | Swift (`VponFriendlyObstructionType`) |
|:--------:|:------------|:--------------------------------------|
| 0 | `VponFriendlyObstructionTypeMediaControls` | `.mediaControls` |
| 1 | `VponFriendlyObstructionTypeCloseAd` | `.closeAd` |
| 2 | `VponFriendlyObstructionTypeNotVisible` | `.notVisible` |
| 3 | `VponFriendlyObstructionTypeOther` | `.other` |



---
[直接串接 Vpon SDK 的設定方式]: {{ site.baseurl }}/zh-tw/ios/addfriendlyobstruction/#vponsdk
[透過 AdMob Mediation 的設定方式]: {{ site.baseurl }}/zh-tw/ios/addfriendlyobstruction/#admob
[透過 AdMob 串接 Vpon Native Ad]: {{ site.baseurl }}/zh-tw/ios/mediation/admob/#customevent