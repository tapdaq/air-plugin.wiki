# Installation of the Android SDK

#### Contents

- [1. Display Debugger](#1-display-debugger)
- [2. Adding test devices](#2-adding-test-devices)

## 1. Display Debugger

To start the Tapdaq debugger:

```actionscript
_tapdaq.startDebugger();
```
*NOTE: This is currently only available on Android*

## 2. Adding test devices

Google Ad Mob and Facebook Audience Network ad services both allow developers to specify test devices, these will serve test ads before you have your account fully set up.

To add test devices simply specify the network and the device IDs:

```actionscript
config.addTestDevices(TapdaqAdapter.AD_MOB, ["0000000000000000000000000000"]);
config.addTestDevices(TapdaqAdapter.FACEBOOK, ["0000000000000000000000000000"]);
```

### Retrieving Test Device IDs
Devices ID's can be found in your logs when loading an ad from AdMob and Facebook, they look like this:
```
// Android AdMob
I/Ads: Use AdRequest.Builder.addTestDevice("4D32C4G30407EPC0EBB847E0E2694ACE") to get test ads on this device.

// Android Facebook
D/AdSettings: Test mode device hash: 441g39532c1fy296e2840753c9c217b0

// iOS AdMob
<Google> To get test ads on this device, call: request.testDevices = @[ @"d3fsh152gbac80cbcf774dd4520a4696" ];

// iOS Facebook
[FBAudienceNetworkLog/FBAdSettings:133 thread:1] Test mode device hash: 0aaea61262f466eedc5efacf191bd33a321e676c
```

## Need help?

If you are having any problems integrating, feel free to contact us on [support@tapdaq.com](mailto:support@tapdaq.com) and we will be more than happy to help.

## What's next?

Now that you have successfully tested the ad networks that you wish to mediate, what would you like to do next?

- [[Integrate an interstitial ad|Interstitial]]
- [[Integrate an banner ad|Banner]]
- [[Integrate a native ad|Native Ads]]
- [[View the full list of callbacks|Advanced#callbacks]]
