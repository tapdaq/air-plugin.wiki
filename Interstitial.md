# Interstitial

#### Contents

- [1. Register a placement tag](#1-register-a-placement-tag)
- [2. Load the interstitial](#2-load-the-interstitial)
- [3. Display the interstitial](#3-display-the-interstitial)
- [4. Load another interstitial on close](#4-load-another-interstitial-on-close)

Interstitials are full-screen visuals that appear inside your application.

## 1. Register a placement tag
To begin preparations for displaying an interstitial, go back to your initialisation code where you had setup the Tapdaq SDK, and add modify it to look like this:

```actionscript
// create a config
var config:TapdaqConfig = new TapdaqConfig(APPLICATION_ID, CLIENT_KEY);

// Setup the placements with ad types your app will use
var placements:Array = [
	new TapdaqPlacement([TapdaqCreativeType.STATIC_INTERSTITIAL],TapdaqPlacementTag.TDPTagMainMenu)
];

// register placements in config
config.withPlacementTagSupport(placements);

// init Tapdaq ANE
_tapdaq = Tapdaq.init(config);
```

## 2. Load the interstitial

Ads must be loaded before they can be shown, call the load method to do so. Provide placement tags to help select which network you want to use.

You can use any of the default placement tags in the `TapdaqPlacementTag` or create custom ones using:
`TapdaqPlacementTag.fromValue("custom_tag");`

Make sure to add event listeners before loading:
```actionscript
_tapdaq.addEventListener(TapdaqAdEvent.AD_LOADED, onAdEvent);
```

For the full list of event listeners please see the [Events](https://github.com/tapdaq/air-extension/wiki/Events) page.

Load the appropriate interstitial:

```actionscript
// for static interstitial
_tapdaq.loadInterstitial(TapdaqAdType.STATIC_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
// for video interstitial
_tapdaq.loadInterstitial(TapdaqAdType.VIDEO_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
// for rewarded video interstitial
_tapdaq.loadInterstitial(TapdaqAdType.REWARD_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
```

After `TapdaqAdEvent.AD_LOADED` event, the interstitial can be displayed.

## 3. Display the interstitial

After the interstitial is loaded, you can display the interstitial with the same placement tag:

```actionscript
// for static interstitial
_tapdaq.showInterstitial(TapdaqAdType.STATIC_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
// for video interstitial
_tapdaq.showInterstitial(TapdaqAdType.VIDEO_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
// for rewarded video interstitial
_tapdaq.showInterstitial(TapdaqAdType.REWARD_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
```

In case an interstitial was not ready to display then not available event will be received:
```actionscript
TapdaqAdEvent.NOT_AVAILABLE
```

## Need help?

If you are having any problems integrating, feel free to contact us on [support@tapdaq.com](mailto:support@tapdaq.com) and we will be more than happy to help.

## What's next?

Now that you have successfully integrated an interstitial into your app, what would you like to do next?

- [[Integrate a banner ad|Banner]]
- [[Integrate a video ad|Video]]
- [[Integrate a rewarded video ad|Rewarded Video]]
- [[Integrate a native ad|Native Ads]]
- [[View the full list of listeners|Advanced#interstitial-listeners]]
- [[Test your setup in the mediation debugger|Debugging]]
