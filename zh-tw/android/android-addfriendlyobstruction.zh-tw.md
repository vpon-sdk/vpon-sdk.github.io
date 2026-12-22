---
layout:         "android"
title:          "Android - addFriendlyObstruction"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       /zh-tw/android/addfriendlyobstruction/
lang:            "zh-tw"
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

* 本介面適用於 `Vpon SDK v5.1.7` 及以上版本

當 adview 因為被其它 view(s) 覆蓋住而造成無法成功送出 Impression 時，您會看到類似以下的 Log 提示您覆蓋住廣告的 view(s)：

```
W/VPON: [::AbsExposureListener::] 8a80854b6a90b5bc016ad81c2a136532: Visible ratio (0.00%) is not reach. Because:
{
OnScreen(100.00%) - Overlap(100.00%, androidx.appcompat.widget.AppCompatImageView{e98b07c V.ED..... ........ -833,138-1917,2888 #7f080113 app:id/obstruction} = 0.00%
}
```

請先根據以上 Log，確認覆蓋住廣告的 view(s) 是否可以進行調整，如果確實無法修改，請確認該 view 在視覺上不會影響廣告展示 (alpha = 0, Hidden)，再參考以下範例，在建立 VpadnRequest 物件時，將該 view 設為 Friendly Obstruction：


```java
import com.vpon.ads.*;

public class MainActivity extends AppCompatActivity {
        
        private RelativeLayout mainLayout;
        private VponBanner vponBanner;
        private String bannerId = "License Key" ;
        // bannerId: Vpon License Key to get ad, please replace with your own one

        @Override
  	    protected void onCreate(Bundle savedInstanceState) {
            setContentView(R.layout.activity_main);
            mainLayout = findViewById(R.id.main_layout);

            VponBanner vponBanner = new VponBanner(context);
            vponBanner.setLicenseKey(bannerId);
            vponBanner.setAdSize(adSize);
            View obstructionView = findViewById(R.id.obstruction_view);

            VponAdRequest.Builder builder = new VponAdRequest.Builder();
            builder.addFriendlyObstruction(obstructionView, VponAdRequest.FriendlyObstructionPurpose.OTHER, "for demo");
            // obstructionView: insert the obstruction view that will be set as Friendly Obstruction
            // description: limit at 50 characters and characters contain only `A-z`,`0-9` or a space

            vponBanner.loadAd(builder.build());
            // Set ad request and load ad

            mainLayout.addView(vponBanner);
  	}
}
```

設置完成後，請確認當廣告露出在頁面上並達到曝光標準後，有印出以下的 Log 代表廣告有成功曝光：

```
I/VPON: [::Impression::]  response.code : 200
```

## 透過 AdMob Mediation 的設定方式 {#admob}
---

* 本介面適用於 `Vpon SDK v5.1.7` 及以上版本
* 本介面適用於 `Vpon AdMob Adapter v2.0.2` ～ `v2.2.x`，以及 `v2.3.4` 及以上版本
* `v2.3.4` 之前的 `Vpon AdMob Adapter v2.3.x`（例如 `v2.3.1`、`v2.3.2`）沒有提供 `VpadnAdapter.getVponObstruction()`，無法透過 AdMob 設定 Friendly Obstruction，請更新到 `v2.3.4` 以上

當 adview 因為被其它 view(s) 覆蓋住而造成無法成功送出 Impression 時，您會看到類似以下的 Log 提示您覆蓋住廣告的 view(s)：

```
W/VPON: [::AbsExposureListener::] 8a80854b6a90b5bc016ad81c2a136532: Visible ratio (0.00%) is not reach. Because:
{
OnScreen(100.00%) - Overlap(100.00%, androidx.appcompat.widget.AppCompatImageView{e98b07c V.ED..... ........ -833,138-1917,2888 #7f080113 app:id/obstruction} = 0.00%
}
```

請先根據以上 Log，確認覆蓋住廣告的 view(s) 是否可以進行調整，如果確實無法修改，請確認該 view 在視覺上不會影響廣告展示 (alpha = 0, Hidden)，再參考以下範例，在請求 AdMob 廣告前將該 view 設為 Friendly Obstruction：

Java：

```java
import com.vpadn.mediation.VpadnAdapter;
import com.vpon.ads.VponAdRequest;
import com.vpon.pojo.VponObstructView;

public class MainActivity extends AppCompatActivity {

    // 該版位的 Vpon License Key（與 AdMob Mediation 中的設定一致）
    private static final String VPON_LICENSE_KEY = "VponLicenseKey";
    private AdView adView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        View obstructionView = findViewById(R.id.obstruction_view);

        List<VponObstructView> vponObstructViews = new ArrayList<>();
        vponObstructViews.add(new VponObstructView(
                obstructionView, VponAdRequest.FriendlyObstructionPurpose.OTHER, "for demo"));
        VpadnAdapter.getVponObstruction().addViews(VPON_LICENSE_KEY, vponObstructViews);
        // !!! 請務必在請求 AdMob 廣告前呼叫 !!!
        // description: 最多 50 個字元，只能包含 `A-z`、`0-9` 或空白

        adView = findViewById(R.id.adView);
        adView.loadAd(new AdRequest.Builder().build());
    }

    @Override
    protected void onDestroy() {
        VpadnAdapter.getVponObstruction().removeViews(VPON_LICENSE_KEY);
        if (adView != null) {
            adView.destroy();
        }
        super.onDestroy();
    }
}
```

Kotlin：

```kotlin
import com.vpadn.mediation.VpadnAdapter
import com.vpon.ads.VponAdRequest
import com.vpon.pojo.VponObstructView

VpadnAdapter.getVponObstruction().addViews(
    VPON_LICENSE_KEY,
    listOf(VponObstructView(obstructionView, VponAdRequest.FriendlyObstructionPurpose.OTHER, "for demo"))
)
adView.loadAd(AdRequest.Builder().build())

// 頁面結束時
VpadnAdapter.getVponObstruction().removeViews(VPON_LICENSE_KEY)
```

>**Note:**
>* 請務必在請求 AdMob 廣告前呼叫 `addViews()`。之後同一個 Vpon License Key 的每一次 Vpon 廣告請求都會帶入這些 view。
>* 請將 VponLicenseKey 換成該版位在 AdMob Mediation 設定的 Vpon License Key，不是 AdMob 的廣告單元 ID。
>* 對同一個 Vpon License Key 再次呼叫 `addViews()`，會取代之前登記的 view，不會累加。
>* 從 `v2.3.4` 起，adapter 以弱參照（weak reference）保存登記的 view，不會因此留住 Activity；仍建議在頁面結束時呼叫 `removeViews()`。

設置完成後，請確認當廣告露出在頁面上並達到曝光標準後，有印出以下的 Log 代表廣告有成功曝光：

```
I/VPON: [::Impression::]  response.code : 200
```



---
[直接串接 Vpon SDK 的設定方式]: {{ site.baseurl }}/zh-tw/android/addfriendlyobstruction/#vponsdk
[透過 AdMob Mediation 的設定方式]: {{ site.baseurl }}/zh-tw/android/addfriendlyobstruction/#admob
[透過 AdMob 串接 Vpon Native Ad]: {{ site.baseurl }}/zh-tw/android/mediation/admob/#customevent