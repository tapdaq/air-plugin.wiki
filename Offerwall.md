# Native Ads

#### Contents

- [1. Register a placement tag](#1-register-a-placement-tag)
- [2. Register a listener](#2-register-a-listener)
- [3. Load The Offerwall](#3-load-the-offerwall)
- [4. Check The Offerwall Availability](#4-check-the-offerwall-availability)
- [5. Show The Offerwall](#5-show-the-offerwall)
- [6. Rewards](#6-rewards)

The Offerwall is a full-screen visual that appears inside your application. IronSource is the only network that supports this ad unit.

## 1. Register a placement tag

We require to set a placement tag for The Offerwall before loading. It is requiring only for iOS platform at the moment.
To begin preparations for displaying The Offerwall, go back to your initialisation code where you had setup the Tapdaq SDK, and add modify it to look like this:

```actionscript
// create a config
var config:TapdaqConfig = new TapdaqConfig(APPLICATION_ID, CLIENT_KEY);

// Setup the placements with ad types your app will use
var placements:Array = [
	//only for iOS platform at the moment
	placements.push(new Placement([TapdaqCreativeType.OFFERWALL]));
];

// register placements in config
config.withPlacementTagSupport(placements);

// init Tapdaq ANE
_tapdaq = Tapdaq.init(config);
```

## 2. Register a listener

We need to register an Offerwall listener to get events when you work with Offerwall.

```actionscript
Offerwall.getInstance().addEventListener(TapdaqEvent.DID_LOAD,onTapdaqEvent);
Offerwall.getInstance().addEventListener(TapdaqEvent.DID_SHOW,onTapdaqEvent);
Offerwall.getInstance().addEventListener(TapdaqEvent.DID_CLOSE,onTapdaqEvent);
Offerwall.getInstance().addEventListener(TapdaqEvent.DID_REWARD,onTapdaqEvent);
```

## 3. Load The Offerwall

First we have to load the Offerwall:

```actionscript
Offerwall.getInstance().load();
```
We should receive the `TapdaqEvent.DID_LOAD` event when it is loaded or check Offerwall availability.

## 4. Check The Offerwall Availability

After we loaded Offerwall we could check if it is available.

```actionscript
Offerwall.getInstance().isAvailable();
```

## 5. Show The Offerwall

Now we could show Offerwall to user:

```actionscript
Offerwall.getInstance().show();
```

## 6. Rewards

Offerwalls may provide users with rewards, in this case you will receive 'TapdaqEvent.DID_REWARD' event and
`Reward` object as a data will be passed to the event.

```actionscript
private function onTapdaqEvent(event:TapdaqEvent) : void {
	switch (event.type){
		case TapdaqEvent.DID_REWARD:
			var reward : Reward = event.data;
			var message = "Rewarded with " + reward.amount + " " + reward.name;
			break;
		}

		logInConsole(message);
	}
}
```

## Need help?

If you are having any problems integrating, feel free to contact us on [support@tapdaq.com](mailto:support@tapdaq.com) and we will be more than happy to help.

## What's next?

Now that you have successfully integrated a native ad into your app, what would you like to do next?

- [[Integrate an interstitial ad|Interstitial]]
- [[Integrate a video ad|Video]]
- [[Integrate a rewarded video ad|Rewarded Video]]
- [[Integrate a banner ad|Banner]]
- [[View the full list of callbacks|Advanced]]
- [[Test your setup in the mediation debugger|Debugging]]
