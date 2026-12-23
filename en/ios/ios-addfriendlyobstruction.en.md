---
layout:         "ios"
title:          "iOS - addFriendlyObstruction"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       ios/addfriendlyobstruction/
lang:            "en"

---
# Overview
---

To make sure the ad display successfully and meet the Advertising Viewability Standards created by Interactive Advertising Bureau (IAB) and Media Rating Council (MRC), Vpon SDK would not allow any views in the app cover the adview.

Since that it might be necessary for Publishers to construct their App layout via some transparent or invisible view(s), Vpon SDK release a new interface addFriendlyObstruction that base on OM (Open Measurement) SDK Framework. In some inevitable scenario, you can set up `the view(s) which is necessary for the App but but won't coever the ad visually (the attribute of the cover view should be alpha = 0, Hidden)` as Friendly Obstruction.

Please select the instruction base on the way you integrate Vpon SDK to finish the implementation of addFriendlyObstruction.

* [Integrate Vpon SDK Directly]
* [Integrate Vpon SDK Via AdMob]


## Integrate Vpon SDK Directly {#vponsdk}
---

* Available in `Vpon SDK v5.6.0` and above

When the ad can't send impression successfully after displayed since that the adview is cover by other view(s), you might see the log as below. This log will tell you the view(s) info which covered the adview.

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: Visible ratio (39.999996%) is not reached.  Because: 
{
 OnScreen(100.0%) - Overlap(60.0%, <UIView: 0x102028ca0; frame = (41 100; 300 150); ...> = 60.0%,
}
```

If the ad is not sufficiently exposed on the screen, you will see Log as below instead:

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: OnScreen ratio (9.78%) is not reached.
```

Please check the log above to see if the cover view(s) can be adjusted. If not, please make sure that the adview won't be covered by the view visually (the attribute of the cover view should be alpha = 0, Hidden) and follow the instruction below to set the view as Friendly Obstruction when you create `VponAdRequest`.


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

Please help to check if below log printed after you implement addFriendlyObstruction and the ad display on the screen:

```
<VPON> [NOTE] Send on impression successfully (1/1)
```

> **Note:** For versions prior to Vpon SDK v5.8.0, the Log is `<VPON> [NOTE] Send impression successfully`.


## Integrate Vpon SDK Via AdMob {#admob}
---

* Available in `Vpon SDK v5.8.0` and above
* Available in `Vpon AdMob Adapter v2.2.1` and above (Swift Package Manager)

When the ad can't send impression successfully after displayed since that the adview is cover by other view(s), you might see the log as below. This log will tell you the view(s) info which covered the adview.

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: Visible ratio (39.999996%) is not reached.  Because: 
{
 OnScreen(100.0%) - Overlap(60.0%, <UIView: 0x102028ca0; frame = (41 100; 300 150); ...> = 60.0%,
}
```

If the ad is not sufficiently exposed on the screen, you will see Log as below instead:

```
<VPON> [ERROR] [AD VIEWABILITY]  <License Key>: OnScreen ratio (9.78%) is not reached.
```

Please check the log above to see if the cover view(s) can be adjusted. If not, please make sure that the adview won't be covered by the view visually (the attribute of the cover view should be alpha = 0, Hidden) and follow the instruction below to set the view as Friendly Obstruction. Banner, Interstitial and Native ads all use the same `Extras` (`GADExtras` in Objective-C):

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


Please help to check if below log printed after you implement addFriendlyObstruction and the ad display on the screen:

```
<VPON> [NOTE] Send on impression successfully (1/1)
```

> **Note:** For versions prior to Vpon SDK v5.8.0, the Log is `<VPON> [NOTE] Send impression successfully`.


## Purpose of Friendly Obstruction
---
Please refer to the table below for the type of Friendly Obstruction:

| Constant | Objective-C | Swift (`VponFriendlyObstructionType`) |
|:--------:|:------------|:--------------------------------------|
| 0 | `VponFriendlyObstructionTypeMediaControls` | `.mediaControls` |
| 1 | `VponFriendlyObstructionTypeCloseAd` | `.closeAd` |
| 2 | `VponFriendlyObstructionTypeNotVisible` | `.notVisible` |
| 3 | `VponFriendlyObstructionTypeOther` | `.other` |



---
[Integrate Vpon SDK Directly]: {{ site.baseurl }}/ios/addfriendlyobstruction/#vponsdk
[Integrate Vpon Native Ad via AdMob]: {{ site.baseurl }}/ios/mediation/admob/#customevent
[Integrate Vpon SDK Via AdMob]: {{ site.baseurl }}/ios/addfriendlyobstruction/#admob