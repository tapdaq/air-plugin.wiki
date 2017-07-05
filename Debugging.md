# Adding test devices

Google Ad Mob and Facebook Audience Network ad services both allow developers to specify test devices, these will serve test ads before you have your account fully set up.

To add test devices simply specify the network and the device IDs:

```actionscript
config.addTestDevices(TapdaqAdapter.AD_MOB, ["0000000000000000000000000000"]);
config.addTestDevices(TapdaqAdapter.FACEBOOK, ["0000000000000000000000000000"]);
```

# Debugger

To start the Tapdaq debugger :

```actionscript
_tapdaq.startDebugger();
```