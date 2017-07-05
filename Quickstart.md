This document describes the process of adding the Tapdaq ANE to your Adobe AIR project, initialising it and then goes on to display an interstitial.

# Prerequisites

Adobe AIR SDK **23.0** or greater is required

# Add Tapdaq ANE to your Adobe AIR project

Add `Tapdaq.ane` to your project dependencies

Inside your application descriptor specify the ANE:

```xml
<extensions>
        <extensionID>com.tapdaq.ane.Tapdaq</extensionID>
</extensions>
```

Inside your application descriptor, add this to android manifest additions:

```groovy
<manifest android:installLocation="auto">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

    <application>
        ...

        <!-- Debug Views -->
        <activity android:name="com.tapdaq.sdk.TMTestActivity" />
        <activity android:name="com.tapdaq.sdk.TMTestNativeActivity"/>
        <activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" android:theme="@android:style/Theme.Translucent"/>
                
        <!-- Cross Promo -->
        <activity android:name="com.tapdaq.sdk.TMInterstitialActivity" />

        <!-- Unity Ads Adapter -->
        <activity android:name="com.unity3d.ads.adunit.AdUnitActivity"/>
        <activity android:name="com.unity3d.ads.adunit.AdUnitSoftwareActivity"/>

        <!-- Vungle Adapter -->
        <activity android:name="com.vungle.sdk.VungleAdvert"
            android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
            android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>

        <!-- Facebook -->
        <activity
             android:name="com.facebook.ads.InterstitialAdActivity"
             android:configChanges="keyboardHidden|orientation|screenSize" />

    </application>
</manifest>
```

Inside your application descriptor, add this to iOS plist:

```groovy
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>fb</string>
    <string>instagram</string>
    <string>tumblr</string>
    <string>twitter</string>
</array>
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
    <key>NSExceptionDomains</key>
    <dict>
        <key>localhost</key>
        <dict>
            <key>NSIncludesSubdomains</key>
            <true/>
            <key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
        <key>test-ads.tapdaq.com</key>
        <dict>
            <key>NSIncludesSubdomains</key>
            <true/>
            <key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
            <true/>
            <key>NSTemporaryExceptionMinimumTLSVersion</key>
            <string>TLSv1.1</string>
        </dict>
    </dict>
</dict>
```

You are now ready to use Tapdaq ANE in your project.

# Initialise Tapdaq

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

// add event listeners
_tapdaq.addEventListener(TapdaqEvent.DID_INITIALISE, onTapdaqInitialised);
_tapdaq.addEventListener(TapdaqAdEvent.AD_LOADED, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.WILL_DISPLAY, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_DISPLAY, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_CLICK, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_CLOSE, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_FAIL_TO_LOAD, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_COMPLETE, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_ENGAGEMENT, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_REACH_LIMIT, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_FAIL, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.ON_USER_DECLINED, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.DID_VERIFY, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.NOT_AVAILABLE, onAdEvent);
_tapdaq.addEventListener(TapdaqAdEvent.ON_REJECTED, onAdEvent);

_tapdaq.addEventListener(TapdaqNativeAdDataEvent.AD_DATA, onNativeAdData);	
```

After the event `onTapdaqInitialised` is received you can load and display ads.

# Load interstitial

Before display, it is required to load the interstitial:

```actionscript
_tapdaq.loadInterstitial(TapdaqAdType.STATIC_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
```
In this example we are loading  the static interstitial with the `TDPTagMainMenu` placement tag.

You can use any of the default placement tags in the `TapdaqPlacementTag` or create custom ones using:
`TapdaqPlacementTag.fromValue("custom_tag");`

After `TapdaqAdEvent.AD_LOADED` event, the interstitial can be displayed


# Display interstitial

After the interstitial is loaded, you can display the interstitial with the same placement tag:

```actionscript
_tapdaq.showInterstitial(TapdaqAdType.STATIC_INTERSTITIAL, TapdaqPlacementTag.TDPTagMainMenu);
```
