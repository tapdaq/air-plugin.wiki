# Installation of the AIR SDK

#### Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Add Tapdaq ANE to your Adobe AIR project](#2-add-tapdaq-ane-to-your-adobe-air-project)
- [2a. Adapters](#2a-adapters)
- [2b. Android Specific Steps](#2b-android-specific-steps)
- [2c. iOS Specific Steps](#2c-ios-specific-steps)
- [3. Initialise Tapdaq](#3-initialise-tapdaq)
- [4. Display an advert](#4-display-an-advert)

## 1. Prerequisites

Adobe AIR SDK **23.0** or greater is required

## 2. Add Tapdaq ANE to your Adobe AIR project

Add `Tapdaq.ane` to your project dependencies

Inside your application descriptor specify the ANE:

```xml
<extensions>
        <extensionID>com.tapdaq.ane.Tapdaq</extensionID>
</extensions>
```

# 2a. Adapters

To use the adapters, after enabling mediation services in Tapdaq dashboard add the appropriate adapter ANEs to your project by adding them to the project dependencies and adding appropriate extension IDs to your descriptor file:

```xml
 <extensions>
 	<extensionID>com.tapdaq.ane.TapdaqAdColony</extensionID>
        <extensionID>com.tapdaq.ane.TapdaqAdMob</extensionID>
	<extensionID>com.tapdaq.ane.TapdaqAppLovin</extensionID>
	<extensionID>com.tapdaq.ane.TapdaqChartboost</extensionID>
	<extensionID>com.tapdaq.ane.TapdaqFacebook</extensionID>
        <extensionID>com.tapdaq.ane.TapdaqTapjoy</extensionID>
	<extensionID>com.tapdaq.ane.TapdaqUnityAds</extensionID>
        <extensionID>com.tapdaq.ane.TapdaqVungle</extensionID>
    </extensions>
```

## 2b. Android Specific Steps
Inside your application descriptor, add this to android manifest additions:

```xml
<manifest android:installLocation="auto">
    
    <!-- Required by Tapdaq -->
    <uses-permission android:name="android.permission.INTERNET" />
    
    <!-- Optional for Tapdaq -->
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
    <application>
        ...

        <!-- Debug Views -->
        <activity android:name="com.tapdaq.sdk.TMTestActivity" />
        <activity android:name="com.tapdaq.sdk.TMTestNativeActivity"/>
        <activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" android:theme="@android:style/Theme.Translucent"/>
                
        <!-- Cross Promo -->
        <activity android:name="com.tapdaq.sdk.TMInterstitialActivity" />
		
	<!-- AdColony Adapter -->
        <activity android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:hardwareAccelerated="true"/>

        <activity android:name="com.adcolony.sdk.AdColonyAdViewActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:hardwareAccelerated="true"/>
	    
	<!-- Applovin Adapter -->
	<activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
	<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />

	<!-- Chartboost Adapter -->
	<activity
	    android:name="com.chartboost.sdk.CBImpressionActivity"
	    android:configChanges="keyboardHidden|orientation|screenSize"
	    android:excludeFromRecents="true"
	    android:hardwareAccelerated="true"
	    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />

	<!-- Tapjoy Adapter -->
	<activity
	    android:name="com.tapjoy.TJAdUnitActivity"
	    android:configChanges="orientation|keyboardHidden|screenSize"
	    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"
	    android:hardwareAccelerated="true" />
	<activity
	    android:name="com.tapjoy.mraid.view.ActionHandler"
	    android:configChanges="orientation|keyboardHidden|screenSize" />
	<activity
	    android:name="com.tapjoy.mraid.view.Browser"
	    android:configChanges="orientation|keyboardHidden|screenSize" />
	<activity
	    android:name="com.tapjoy.TJContentActivity"
	    android:configChanges="orientation|keyboardHidden|screenSize"
	    android:theme="@android:style/Theme.Translucent.NoTitleBar" />
	    
        <!-- Unity Ads Adapter -->
        <activity android:name="com.unity3d.ads.adunit.AdUnitActivity"/>
        <activity android:name="com.unity3d.ads.adunit.AdUnitSoftwareActivity"/>

        <!-- Vungle Adapter -->
        <activity android:name="com.vungle.sdk.VungleAdvert"
            android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
            android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>
    </application>
</manifest>
```

## 2c. iOS Specific Steps
Inside your application descriptor, add this to iOS plist:

```xml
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

## 3. Initialise Tapdaq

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
_tapdaq.addEventListener(TapdaqEvent.DID_INITIALIZE, onTapdaqInitialized);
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

After the event `onTapdaqInitialized` is received you can load and display ads.

## 4. Display an advert

To display an advert, please click on one of the following guides.

- [[Interstitial]]
- [[Video]]
- [[Rewarded Video]]
- [[Banner]]
- [[Native Ads]]

You can test that each ad network has been integrated correctly by visiting the [[Debugging]] page.

## Need help?

If you are having any problems integrating, feel free to contact us on [support@tapdaq.com](mailto:support@tapdaq.com) and we will be more than happy to help.
