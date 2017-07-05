# Rewarded Video

#### Contents

- [1. Register a placement tag](#1-register-a-placement-tag)
- [2. Load the interstitial](#2-load-the-interstitial)
- [3. Display the interstitial](#3-display-the-interstitial)
- [4. Reward the user](#4-reward-the-user)

Interstitials are full-screen visuals that appear inside your application.

## 1. Register a placement tag
To begin preparations for displaying an interstitial, go back to your initialisation code where you had setup the Tapdaq SDK, and add modify it to look like this:

```actionscript
// create a config
var config:TapdaqConfig = new TapdaqConfig(APPLICATION_ID, CLIENT_KEY);

// Setup the placements with ad types your app will use
var placements:Array = [
	new TapdaqPlacement([TapdaqCreativeType.REWARDED_VIDEO_INTERSTITIAL],TapdaqPlacementTag.TDPTagMainMenu)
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

For the full list of event listeners please see the [[Advanced]] page.

Load the appropriate interstitial:

```actionscript
_tapdaq.loadInterstitial(TapdaqAdType.REWARDED_VIDEO_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
```

After `TapdaqAdEvent.AD_LOADED` event, the interstitial can be displayed.

## 3. Display the interstitial

After the interstitial is loaded, you can display the interstitial with the same placement tag:

```actionscript
_tapdaq.showInterstitial(TapdaqAdType.REWARDED_VIDEO_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
```

In case an interstitial was not ready to display then not available event will be received:
```actionscript
TapdaqAdEvent.NOT_AVAILABLE
```

## 4. Reward the user
Listen for the *DID_VERIFY* event to ensure the user has earned the reward.
```actionscript
private function setupListener() {
  _tapdaq.addEventListener(TapdaqAdEvent.DID_VERIFY, onDidVerifyEvent);
}
private function onDidVerifyEvent(event:TapdaqVerifyAdEvent):void {
	var rewardCurrency = event.rewardName;
	var rewardAmmount = event.rewardAmount;
}
```

## Need help?

If you are having any problems integrating, feel free to contact us on [support@tapdaq.com](mailto:support@tapdaq.com) and we will be more than happy to help.

## What's next?

Now that you have successfully integrated an interstitial into your app, what would you like to do next?

- [[Integrate a interstitial ad|Interstitial]
- [[Integrate a video ad|Video]
- [[Integrate a banner ad|Banner]]
- [[Integrate a native ad|Native Ads]]
- [[View the full list of callbacks|Advanced]]
- [[Test your setup in the mediation debugger|Debugging]]
