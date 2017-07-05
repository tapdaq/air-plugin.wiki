Banners are small visual ads that appear inside your application covering a small portion of the screen. The ad is not closed by the user, but is instead dismissed programmatically.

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

# Load

Make sure you have a event listener before loading the banner

```actionscript
_tapdaq.addEventListener(TapdaqAdEvent.AD_LOADED, onAdEvent);
```

Before displaying we have to load the banner:

```actionscript
_tapdaq.loadBanner(TapdaqBannerAdSize.STANDARD);
```

# Display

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

# Destroy

To hide the banner we can destroy it:

```actionscript
_tapdaq.destroyBanner();
```
