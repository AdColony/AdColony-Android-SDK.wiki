There are a few quick steps that must be taken prior to integrating AdColony ads into your application:
####Step 1: Download Library####
Todo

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

Next, copy and paste the following activity definitions within your application tag:
```xml
<activity android:name="com.adcolony.ads.AdColonyInterstitialActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />

<activity android:name="com.adcolony.ads.AdColonyAdViewActivity"
android:configChanges="keyboardHidden|orientation|screenSize"
android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
```

===
####Step 3: Integrate Google Play Services####
In order to comply with [Google's developer program policies](https://play.google.com/about/developer-content-policy.html), we need to have access to advertising classes within the [Google Play Services SDK](https://developers.google.com/android/guides/setup) for advertising ID retrieval.

===
####Step 4: ProGuard Configuration####
Add the following flags to your ProGuard configuration:<br><br>
1. -dontwarn com.immersion.** <br>
2. -dontnote com.immersion.** <br>

If you are using Eclipse, please make note of [this setup page](https://developers.google.com/android/guides/setup#Proguard) for Google Play Services ProGuard information.

===
####Step 5: Gather Information From Your AdColony Account####
Log in to the AdColony [Dashboard](http://clients.adcolony.com) and create an app and desired zones on the website by following the instructions provided there (please refer to "[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" for help). Then retrieve your app ID and your corresponding zone IDs for integration (see [[Showing Interstitial Ads]]).