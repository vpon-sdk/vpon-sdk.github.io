---
layout:         "android"
title:          "Android - 中介服務"
lead:           ""
description:    ""
keywords:       "Keywords for this page, in the meta data"
permalink:       /zh-tw/android/mediation/
lang:           "zh-tw"
---

# 概要
---
透過中介服務，您的應用程式就能放送眾多來源 (包括 AdMob 聯播網、第三方廣告聯播網和內部廣告活動等來源) 的廣告。

# 完成串接準備
---
在開始串接廣告之前，請確認您已經將 Vpon SDK 導入您的專案中。若您尚未完成，請先參考[串接說明]完成相關設定，並由以下連結下載 Vpon Adapter，將其加入 App Project 中：


| Mediation Platform | Adapter | Compatible SDK Version|
|:------------------:|:-------:|:---:|
| AdMob <br> Google Ad Manager <br> (v2.3.4) | [download] | Vpon SDK 5.8.x <br> GMA SDK (`play-services-ads`) / GMA Next-Gen (`ads-mobile-sdk`) |



# 支援的中介平台
---

| AdMob         | Ad Manager |
| :-----------: | :---------:|
| [![admob]][1] | [![dfp]][2]|







[串接說明]: {{site.baseurl}}/zh-tw/android/integration-guide/

[admob]: {{site.imgurl}}/admob-logo2.png
[dfp]:   {{site.imgurl}}/GoogleAdManagerLogo.png

[1]: admob
[2]: dfp
[5]: {{site.baseurl}}/zh-tw/android/mediation/#admob
[download]: https://github.com/vpon-sdk/AdMobMediationAdapterVpadn-Android/releases