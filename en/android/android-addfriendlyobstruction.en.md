---
layout:         "android"
title:          "Android - addFriendlyObstruction"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       android/addfriendlyobstruction/
lang:           "en"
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

* Available in `Vpon SDK v5.1.7` and above

When the ad can't send impression successfully after displayed since that the adview is cover by other view(s), you might see the log as below. This log will tell you the view(s) info which covered the adview.

```
W/VPON: [::AbsExposureListener::] 8a80854b6a90b5bc016ad81c2a136532: Visible ratio (0.00%) is not reach. Because:
{
OnScreen(100.00%) - Overlap(100.00%, androidx.appcompat.widget.AppCompatImageView{e98b07c V.ED..... ........ -833,138-1917,2888 #7f080113 app:id/obstruction} = 0.00%
}
```

Please check the log above to see if the cover view(s) can be adjusted. If not, please make sure that the adview won't be covered by the view visually (the attribute of the cover view should be alpha = 0, Hidden) and follow the instruction below to set the view as Friendly Obstruction when you create VpadnRequest.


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

Please help to check if below log printed after you implement addFriendlyObstruction and the ad display on the screen:

```
I/VPON: [::Impression::]  response.code : 200
```


## Integrate Vpon SDK Via AdMob {#admob}
---

* Available in `Vpon SDK v5.1.7` and above
* Available in `Vpon AdMob Adapter v2.0.2` ~ `v2.2.x`, and `v2.3.4` and above
* `Vpon AdMob Adapter v2.3.x` before `v2.3.4` (e.g. `v2.3.1`, `v2.3.2`) do not provide `VpadnAdapter.getVponObstruction()`, so friendly obstructions cannot be registered through AdMob with these versions. Please update to `v2.3.4` or above.

When the ad can't send impression successfully after displayed since that the adview is cover by other view(s), you might see the log as below. This log will tell you the view(s) info which covered the adview.

```
W/VPON: [::AbsExposureListener::] 8a80854b6a90b5bc016ad81c2a136532: Visible ratio (0.00%) is not reach. Because:
{
OnScreen(100.00%) - Overlap(100.00%, androidx.appcompat.widget.AppCompatImageView{e98b07c V.ED..... ........ -833,138-1917,2888 #7f080113 app:id/obstruction} = 0.00%
}
```

Please check the log above to see if the cover view(s) can be adjusted. If not, please make sure that the adview won't be covered by the view visually (the attribute of the cover view should be alpha = 0, Hidden) and follow the instruction below to register the view as Friendly Obstruction before loading the AdMob ad.

Java:

```java
import com.vpadn.mediation.VpadnAdapter;
import com.vpon.ads.VponAdRequest;
import com.vpon.pojo.VponObstructView;

public class MainActivity extends AppCompatActivity {

    // Vpon License Key of this ad position (the one you set in AdMob Mediation)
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
        // !!! Must be called before loading the AdMob ad !!!
        // description: limit at 50 characters and characters contain only `A-z`,`0-9` or a space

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

Kotlin:

```kotlin
import com.vpadn.mediation.VpadnAdapter
import com.vpon.ads.VponAdRequest
import com.vpon.pojo.VponObstructView

VpadnAdapter.getVponObstruction().addViews(
    VPON_LICENSE_KEY,
    listOf(VponObstructView(obstructionView, VponAdRequest.FriendlyObstructionPurpose.OTHER, "for demo"))
)
adView.loadAd(AdRequest.Builder().build())

// When the page is destroyed
VpadnAdapter.getVponObstruction().removeViews(VPON_LICENSE_KEY)
```

>**Note:**
>* You `MUST` call `addViews()` before loading the AdMob ad. The views are added to every Vpon ad request made with the same Vpon License Key.
>* Replace "VponLicenseKey" with the Vpon License Key you set in AdMob Mediation. It is not the AdMob ad unit ID.
>* Calling `addViews()` again with the same Vpon License Key replaces the views registered before; it does not append to them.
>* Since `v2.3.4`, the adapter holds the registered views through weak references, so a registration does not keep your Activity alive. We still recommend calling `removeViews()` when the page is destroyed.

Please help to check if below log printed after you implement addFriendlyObstruction and the ad display on the screen:

```
I/VPON: [::Impression::]  response.code : 200
```



---
[Integrate Vpon SDK Directly]: {{ site.baseurl }}/android/addfriendlyobstruction/#vponsdk
[Integrate Vpon Native Ad via AdMob]: {{ site.baseurl }}/android/mediation/admob/#customevent
[Integrate Vpon SDK Via AdMob]: {{ site.baseurl }}/android/addfriendlyobstruction/#admob