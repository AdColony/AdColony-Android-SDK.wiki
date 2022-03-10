* Project Setup
* [[Showing Interstitial Ads]]
* [[Showing Rewarded Interstitial Ads]]
* [[Showing Banner Ads]]
* [[Privacy Laws]]
* [[SDK API Details]]
* [[Publisher Reporting API]]

---

There are a few quick steps that must be taken prior to integrating AdColony ads into your application:

## Step 1: Installation ##

### Option 1: Via Gradle: ###
Note: due to the deprecation and eventual shutdown of Bintray/JCenter, we have moved to Maven Central. Only SDK Versions 4.4.1 and above will be available there.
1. Add Maven Central to your top level build.gradle's 'repositories' block:
```
repositories {
        google()
        mavenCentral()
    }
```
2. Add the following lines to your 'dependencies' configuration within your module's build.gradle:
```
dependencies {
    /** 
     * Any other dependencies your module has are placed in this dependency configuration
     */
    implementation 'com.adcolony:sdk:4.7.0'
    implementation 'com.google.android.gms:play-services-ads-identifier:17.0.0'
}
```
Go to step 5. Steps 2-4 are only required when using manual setup.

### Option 2: Manually: ###

1. Download our SDK distribution from [here](https://github.com/AdColony/AdColony-Android-SDK/tree/master/Library). <br>
2. Place adcolony.jar into your project's "libs" folder.
3. Add the following to your module's build.gradle under 'dependencies':
```
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.google.android.gms:play-services-appset:16.0.0'
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.5.31'
    /** Any other dependencies here */
}
```
## Step 2: Edit Manifest ##
1. Set the following permissions in your project's "AndroidManifest.xml":<br>
* INTERNET<br>
* ACCESS_NETWORK_STATE<br>
* AD_ID
* VIBRATE (optional)<br>
   This permission is used for certain ads that vibrate during play. This is a normal level permission, so 
   this permission just needs to be defined in the manifest to enable this ad feature.
You can do this by pasting the following lines before the \<application...> tag:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```
2. Next, copy and paste the following activity definitions within your application tag:
```xml
<activity android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen"
android:hardwareAccelerated="true"/>
<activity android:name="com.adcolony.sdk.AdColonyAdViewActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen"
android:hardwareAccelerated="true"/>
```
3. Lastly, add the following queries tag at the top level, or add the packages within to your own if it already exists:
```xml
<queries>
    <package android:name="com.android.vending" />
    <package android:name="com.amazon.venezia" />
    <package android:name="com.sec.android.app.samsungapps" />
    <package android:name="com.huawei.appmarket" />
</queries>
```

## Step 3: Add Google Play Services Ads Library ##

In order to comply with [Google's developer program policies](https://play.google.com/about/developer-content-policy.html), we need to have access to advertising classes within the [Google Play Services SDK](https://developers.google.com/android/guides/setup) for advertising ID retrieval.


## Step 4: ProGuard Configuration ##

Add the following to your ProGuard configuration:<br>
```
# For communication with AdColony's WebView
-keepclassmembers class * { 
    @android.webkit.JavascriptInterface <methods>; 
}
```
If you are using Eclipse, please make note of [this setup page](https://developers.google.com/android/guides/setup#Proguard) for Google Play Services ProGuard information.
We make protected use of Activity's Multi-Window APIs at runtime, so if your application targets below API level 24 you'll need to add the following to your configuration:<br>
```
# For removing warnings due to lack of Multi-Window support
-dontwarn android.app.Activity
```

## Step 5: Gather Information From Your AdColony Account ##

Log in to the AdColony [Dashboard](http://clients.adcolony.com) and create an app and desired zones on the website by following the instructions provided there (please refer to "[Publisher Apps & Zones Setup](https://support.adcolony.com/helpdesk/web-dashboard-publisher-apps-zones-setup)" for help). Then retrieve your app ID and your corresponding zone IDs for integration (see [[Showing Interstitial Ads]]).