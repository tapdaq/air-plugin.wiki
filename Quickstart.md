# Installation of the AIR SDK

#### Contents

- [1. Requirements](#1-requirements)
- [2. Preparing Air SDK](#2-preparing-air-sdk)
- [3. Installation](#3-intallation)
- [3a. Android Specific Steps](#3b-android-specific-steps)
- [3b. iOS Specific Steps](32c-ios-specific-steps)
- [4. Initialise Tapdaq](#4-initialise-tapdaq)
- [5. Display an advert](#5-display-an-advert)
- [6. Test project](#6-test-project)

## 1. Requirements

Adobe Air SDK **23.0** or greater is required for Android applications
and **27.0** for iOS applications.
New version of Tapdaq Air SDK has new shared frameworks included into providing ANEs,
so we require an Adobe Air SDK **27.0** to build projects.

## 2. Preparing Air SDK

To compile your application with Tapdaq Air SDK you need to update your local Air SDK with the following frameworks:
- FileProvider.framework
- FileProviderUI.framework
- ISSurface.framework

Just copy them from your iOS SDK and put under AIR_SDK_HOME/lib/aot/stub.

XCode 9.0 has all SDK installed on this path:
/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk/System/Library/Frameworks/

## 3. Installation

Add required ANEs to your project.

![How to add ANEs to your project](images/image1.png)

Please note,  `TapdaqGoogle` is Android only ANE! It has all Google Play Services libraries and resources.
We externalised them into standalone ANE to avoid conflicts with other ANEs in your project.
Add this ANE by default but later you could remove it when add new ANEs with inbuilt Google Play Services.

For *iOS* version you need to add required Frameworks and Resources. Frameworks should be added to `Frameworks` folder
and resourced should be placed at root folder.
We could recommend to create the following folders structure in your project and add resources folder

resources --- Frameworks

                  Framework1.framework

                  Framework2.Framework

              Framework2.bundle


![How to add frameworks and resources to your project](images/image2.png)

`Tapjoy` network requires both - framework and resources bundle.


Inside your application descriptor specify ANEs your added to the project

```xml
<extensions>
    <extensionID>com.tapdaq.airsdk</extensionID>
    <extensionID>com.tapdaq.airsdk.google</extensionID>
    <extensionID>com.tapdaq.airsdk.admob</extensionID>
    <extensionID>com.tapdaq.airsdk.chartboost</extensionID>
    <extensionID>com.tapdaq.airsdk.applovin</extensionID>
    <extensionID>com.tapdaq.airsdk.adcolony</extensionID>
    <extensionID>com.tapdaq.airsdk.hyprmx</extensionID>
    <extensionID>com.tapdaq.airsdk.inmobi</extensionID>
    <extensionID>com.tapdaq.airsdk.ironsource</extensionID>
    <extensionID>com.tapdaq.airsdk.unity</extensionID>
    <extensionID>com.tapdaq.airsdk.vungle</extensionID>
    <extensionID>com.tapdaq.airsdk.tapjoy</extensionID>
    <extensionID>com.tapdaq.airsdk.fan</extensionID>
</extensions>
```

Don't forget to enable mediation services in Tapdaq dashboard after adding them to the project and the application descriptor.

`com.tapdaq.airsdk` - is the Core ANE which enables Tapdaq platform.

`com.tapdaq.airsdk.google` - Google Play Services dependencies in one ANE. Use them by default and remove when you have duplicating
ANEs.

Other ANEs are related to each own Ad Network.

## 3a. Android Specific Steps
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

        <!-- More Apps -->
        <activity android:name="com.tapdaq.sdk.TMMoreAppsActivity"/>
        
	<!-- AdColony -->
        <activity android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:hardwareAccelerated="true"/>

        <activity android:name="com.adcolony.sdk.AdColonyAdViewActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:hardwareAccelerated="true"/>

	<!-- Applovin -->
	<activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
	<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />

	<!-- Chartboost -->
	<activity
	    android:name="com.chartboost.sdk.CBImpressionActivity"
	    android:configChanges="keyboardHidden|orientation|screenSize"
	    android:excludeFromRecents="true"
	    android:hardwareAccelerated="true"
	    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />

	<!-- Tapjoy -->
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

        <!-- Unity Ads -->
        <activity android:name="com.unity3d.ads.adunit.AdUnitActivity"/>
        <activity android:name="com.unity3d.ads.adunit.AdUnitSoftwareActivity"/>

        <!-- Vungle -->
        <activity android:name="com.vungle.sdk.VungleAdvert"
            android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
            android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>
    </application>

    <!-- IronSource -->
               <activity
                   android:name="com.ironsource.sdk.controller.ControllerActivity"
                   android:configChanges="orientation|screenSize"
                   android:hardwareAccelerated="true" />
               <activity
                   android:name="com.ironsource.sdk.controller.InterstitialActivity"
                   android:configChanges="orientation|screenSize"
                   android:hardwareAccelerated="true"
                   android:theme="@android:style/Theme.Translucent" />
               <activity
                   android:name="com.ironsource.sdk.controller.OpenUrlActivity"
                   android:configChanges="orientation|screenSize"
                   android:hardwareAccelerated="true"
                   android:theme="@android:style/Theme.Translucent" />

     <!-- HyprMX -->
    <activity android:name="com.tapdaq.adapters.TMHyprMXActivity"/>
    <activity
        android:name="com.hyprmx.android.sdk.activity.HyprMXOfferViewerActivity"
        android:hardwareAccelerated="true"
        android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
        android:label="HyprMX SDK"
        android:launchMode="singleTop"
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>
    <activity
        android:name="com.hyprmx.android.sdk.activity.HyprMXRequiredInformationActivity"
        android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>
    <activity
        android:name="com.hyprmx.android.sdk.activity.HyprMXNoOffersActivity"
        android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>
    <activity
        android:name="com.hyprmx.android.sdk.videoplayer.HyprMXVideoPlayerActivity"
        android:hardwareAccelerated="true"
        android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
        android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>

        <!-- InMobi -->
    <activity
        android:name="com.inmobi.rendering.InMobiAdActivity"
        android:configChanges="keyboardHidden|orientation|keyboard|smallestScreenSize|screenSize|screenLayout"
        android:hardwareAccelerated="true"
        android:resizeableActivity="false"
        android:theme="@android:style/Theme.NoTitleBar"
         />

    <receiver
        android:name="com.inmobi.commons.core.utilities.uid.ImIdShareBroadCastReceiver"
        android:enabled="true"
        android:exported="true"
        >
        <intent-filter>
            <action android:name="com.inmobi.share.id"/>
        </intent-filter>
     </receiver>
</manifest>
```

## 3b. iOS Specific Steps
Inside your application descriptor, add this to iPhone additions part:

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

## 4. Initialise Tapdaq

```actionscript
// create a config
var config:TapdaqConfig = new TapdaqConfig(APPLICATION_ID, CLIENT_KEY);

// Setup the placements with ad types your app will use
var placements:Array = [
	new Placement([TapdaqCreativeType.STATIC_INTERSTITIAL],PlacementTag.MAIN_MENU)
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

## 5. Display an advert

To display an advert, please click on one of the following guides.

- [[Interstitial]]
- [[Video]]
- [[Rewarded Video]]
- [[Banner]]
- [[Native Ads]]
- [[Offerwall]]

You can test that each ad network has been integrated correctly by visiting the [[Debugging]] page.

## Need help?

If you are having any problems integrating, feel free to contact us on [support@tapdaq.com](mailto:support@tapdaq.com) and we will be more than happy to help.
