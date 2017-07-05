Interstitials are full-screen visuals that appear inside your application. They can be graphical or playable ads. Consumers of your app will either tap the creative or tap the close button.

There are 3 types of interstitials you can display:

- `TapdaqAdType.STATIC_INTERSTITIAL`
- `TapdaqAdType.VIDEO_INTERSTITIAL`
- `TapdaqAdType.REWARD_INTERSTITIAL`

# Load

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

# Display 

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