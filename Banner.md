# Banner

#### Contents

- [1. Load the banner](#1-load-the-banner)
- [2. Display the banner](#2-display-the-banner)
- [3. Refresh Banner Event](#3-refresh-banner-event)
- [4. Destroy the banner](#4-destroy-the-banner)

Banner ads are added as a subview inside your application. Consumers of your app can tap the banner ad to interact with it.

### Banner Sizes
| Banner Size  | Google Ad Mob  | Facebook Audience Network |
| -------------|:-------------:| :-----:|
| STANDARD     | 320x50        | 320x50 |
| LARGE        | 320x100       | 320x90 |
| MEDIUM_RECT  | 300x250       | 300x250|
| FULL         | 468x60        |    N/A |
| LEADERBOARD  | 728x90        |    N/A |
| SMART        | various       |    N/A |

**NOTE: Not all banner sizes are available for all networks, if an ad size is unavailable for the registered Adapters, no ad will be shown.**

## 1. Load the banner

Make sure you have a event listener before loading the banner

```actionscript
_tapdaq.addEventListener(TapdaqAdEvent.AD_LOADED, onAdEvent);
```

Before displaying we have to load the banner:

```actionscript
_tapdaq.loadBanner(TapdaqBannerAdSize.STANDARD);
```

## 2. Display the banner

You can customise the appearence of the banner using `TapdaqBannerLayout`
and these properties:

```actionscript
TapdaqBannerLayout.hAlign;
TapdaqBannerLayout.vAlign;
TapdaqBannerLayout.marginTop;
TapdaqBannerLayout.marginLeft;
TapdaqBannerLayout.marginBottom;
TapdaqBannerLayout.marginRight;
```

After banner is loaded we can display it:

```actionscript
var bannerLayout:TapdaqBannerLayout = new TapdaqBannerLayout();
bannerLayout.marginBottom = 50;
_tapdaq.showBanner(bannerLayout);
```

## 3. Refresh Banner Event

After the Banner is shown you can lister for `refresh` event. This event is generated every 30 seconds on each banner refresh.

```actionscript
_tapdaq.addEventListener(TapdaqAdEvent.DID_REFRESH, onAdEvent);

private function onAdEvent(event:TapdaqAdEvent):void {
  trace("Banner is refreshed!");
}
```

## 4. Destroy the banner

To hide the banner we can destroy it:

```actionscript
_tapdaq.destroyBanner();
```

## Need help?

If you are having any problems integrating, feel free to contact us on [support@tapdaq.com](mailto:support@tapdaq.com) and we will be more than happy to help.

## What's next?

Now that you have successfully integrated a banner into your app, what would you like to do next?

- [[Integrate a interstitial ad|Interstitial]]
- [[Integrate a video ad|Video]]
- [[Integrate a rewarded video ad|Rewarded Video]]
- [[Integrate a native ad|Native Ads]]
- [[View the full list of delegate methods|Advanced]]
- [[Test your setup in the mediation debugger|Debugging]]
