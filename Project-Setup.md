There are a few quick steps that must be taken prior to integrating AdColony ads into your application:
####Step 1: Download Library####

#####Via Gradle:#####

Add the following Maven configuration to your build.gradle file that contains your application's or module's 'repositories' configuration block:
```
/** 
 * Make sure you are configuring your project or module's 'repositories' configuration
 * block and not your buildscript's 'repositories' configuration block
 */
repositories {
    /** The default repository for Android Studio projects */
    jcenter() 

    /** The private repository required for the AdColony 3.0 beta */
    maven {
      url  "https://adcolony.bintray.com/adcolony"
      credentials {
          username "adcbeta"
          password "APIKEYGOESHERE"
        }
    }
```

Add the following lines to your 'dependencies' configuration within your module's build.gradle:

```
dependencies {
  /** 
   * Any other dependencies your module has are placed in this dependency configuration
   */

  compile 'com.adcolony:ads:3.0.2.0'
  compile 'com.google.android.gms:play-services-ads:8.4.0'
}
```

#####Or Manually:#####
1. Download our SDK distribution. <br>
2. Place adcolony.jar into your project's "libs" folder.
3. Place the armeabi and x86 folders into your project's "libs" folder.

Add the following to your module's build.gradle under 'dependencies':

```
dependencies {
  compile fileTree(dir: 'libs', include: ['*.jar'])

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
===
####Step 2: Edit Manifest####
Set the following 4 permissions in your project's "AndroidManifest.xml":<br><br>
1. INTERNET<br>
2. ACCESS_NETWORK_STATE<br>
3. WRITE_EXTERNAL_STORAGE (optional)<br>
4. VIBRATE (optional)<br>

You can do this by pasting the following lines before the \<application...> tag:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /> 
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
<uses-permission android:name="android.permission.VIBRATE" />
```

If you wish to provide us location data via AdColonyUserMetadata, you will also need to add the ACCESS_FINE_LOCATION permission.<br>

Next, copy and paste the following activity definitions within your application tag:
```xml
<activity android:name="com.adcolony.ads.AdColonyInterstitialActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:hardwareAccelerated="true"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />

<activity android:name="com.adcolony.ads.AdColonyAdViewActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:hardwareAccelerated="true"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
```

===
####Step 3: Integrate Google Play Services####
In order to comply with [Google's developer program policies](https://play.google.com/about/developer-content-policy.html), we need to have access to advertising classes within the [Google Play Services SDK](https://developers.google.com/android/guides/setup) for advertising ID retrieval.

===
####Step 4: ProGuard Configuration####
Add the following to your ProGuard configuration:<br>
```
# From our immersion dependency
-dontwarn com.immersion.** <br>
-dontnote com.immersion.** <br>

# For communication with AdColony's WebView
-keepclassmembers class * { 
    @android.webkit.JavascriptInterface <methods>; 
}
```
If you are using Eclipse, please make note of [this setup page](https://developers.google.com/android/guides/setup#Proguard) for Google Play Services ProGuard information.

===
####Step 5: Gather Information From Your AdColony Account####
Log in to the AdColony [Dashboard](http://clients.adcolony.com) and create an app and desired zones on the website by following the instructions provided there (please refer to "[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" for help). Then retrieve your app ID and your corresponding zone IDs for integration (see [[Showing Interstitial Ads]]).