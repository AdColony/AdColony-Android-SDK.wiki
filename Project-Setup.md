* Project Setup
* [[Showing Interstitial Ads]]
* [[Showing Rewarded Interstitial Ads]]
* [[GDPR]]
* [[API Details]]

---

There are a few quick steps that must be taken prior to integrating AdColony ads into your application:

## Step 1: Installation ##

### Option 1: Via Gradle: ###

Add the following Maven configuration to your build.gradle file that contains your application's or module's 'repositories' configuration block:
```
/** 
 * Make sure you are configuring your project or module's 'repositories' configuration
 * block and not your buildscript's 'repositories' configuration block
 */
repositories {
    google()
    /** The default repository for Android Studio projects */
    jcenter() 
    /** The repository required for AdColony 3.0 and above */
    maven {
      url  "https://adcolony.bintray.com/AdColony"      
    }
}
```
Add the following lines to your 'dependencies' configuration within your module's build.gradle:
```
dependencies {
    /** 
     * Any other dependencies your module has are placed in this dependency configuration
     */
    implementation 'androidx.appcompat:appcompat:1.0.0'
    implementation 'com.adcolony:sdk:3.3.5'
    // 16.0.0 is the latest version of the ads API supported by AdColony.
    // Attempting to use version 17.0.0 leads to a crash
    // because we cannot set the AdMob App ID in the AndroidManifest.xml:
    // https://developers.google.com/admob/android/quick-start#update_your_androidmanifestxml
    implementation 'com.google.android.gms:play-services-ads:16.0.0'
}
```

### Option 2: Manually: ###

1. Download our SDK distribution from [here](https://github.com/AdColony/AdColony-Android-SDK-3/tree/master/Library). <br>
2. Place adcolony.jar into your project's "libs" folder.
3. Place the armeabi, armeabi-v7a, arm64-v8a, x86_64, and x86 folders into your project's "libs" folder as necessary.
Add the following to your module's build.gradle under 'dependencies':
```
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    /** Any other dependencies here */
}
```
And the following in your module's build.gradle under 'android':
```
android {
    /** Any other configurations here */
    sourceSets {
        main {
            jniLibs.srcDirs = ['libs']
        }
    }
}
```

## Step 2: Edit Manifest ##

Set the following 4 permissions in your project's "AndroidManifest.xml":<br><br>
1. INTERNET<br>
2. ACCESS_NETWORK_STATE<br>
3. WRITE_EXTERNAL_STORAGE (optional)<br>
   This permission is used for certain ads that allow the user to save a screenshot to their phone. 
   Note that with this permission on devices running Android 6.0 (API 23) or higher, this permission must 
   be requested from the user. See [Requesting Permissions](https://developer.android.com/guide/topics/permissions/requesting.html) for more details. <br>
4. VIBRATE (optional)<br>
   This permission is used for certain ads that vibrate during play. This is a normal level permission, so 
   this permission just needs to be defined in the manifest to enable this ad feature.

You can do this by pasting the following lines before the \<application...> tag:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /> 
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
<uses-permission android:name="android.permission.VIBRATE" />
```
Next, copy and paste the following activity definitions within your application tag:
```xml
<activity android:name="com.adcolony.sdk.AdColonyInterstitialActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:hardwareAccelerated="true"/>
<activity android:name="com.adcolony.sdk.AdColonyAdViewActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:hardwareAccelerated="true"/>
```
**_NOTE:_** In order to take full advantage of our ad inventory on Android Pie devices with the targetSdkVersion set to 28 or higher in your build.gradle, you should set the usesCleartextTraffic attribute in your application tag to true. This is to ensure those devices continue receiving ads with http asset URLs ([Opt out of cleartext traffic](https://developer.android.com/training/articles/security-config#CleartextTrafficPermitted) mentions that cleartext support is disabled by default starting with Android Pie):
```xml
<application
    ...
    android:usesCleartextTraffic="true">
    ...
</application>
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

# Keep ADCNative class members unobfuscated
-keepclassmembers class com.adcolony.sdk.ADCNative** {
    *;
 }
```
If you are using Eclipse, please make note of [this setup page](https://developers.google.com/android/guides/setup#Proguard) for Google Play Services ProGuard information.
We make protected use of Activity's Multi-Window APIs at runtime, so if your application targets below API level 24 you'll need to add the following to your configuration:<br>
```
# For removing warnings due to lack of Multi-Window support
-dontwarn android.app.Activity
```

## Step 5: Gather Information From Your AdColony Account ##

Log in to the AdColony [Dashboard](http://clients.adcolony.com) and create an app and desired zones on the website by following the instructions provided there (please refer to "[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" for help). Then retrieve your app ID and your corresponding zone IDs for integration (see [[Showing Interstitial Ads]]).