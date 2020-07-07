* [[Project Setup]]
* Showing Interstitial Ads
* [[Showing Rewarded Interstitial Ads]]
* [[Showing Banner Ads]]
* [[Privacy Laws]]
* [[SDK API Details]]
* [[Publisher Reporting API]]

---

Once you've performed the required project setup, you can display an AdColony interstitial ad in your app in a few easy steps:

## Step 1: Import and Configure AdColony ##
First, make sure you have imported the AdColony library:
```java
import com.adcolony.sdk.*;
```
Next, in your Activity's onCreate method, call configure like so:
```java
@Override
protected void onCreate(Bundle bundle) {
  super.onCreate(bundle);
  AdColony.configure(this, APP_ID, ZONE_IDS);
  ...
}
```
Replace APP_ID and ZONE_IDS with your app and zone ids gathered from the [AdColony Dashboard](http://clients.adcolony.com) (please refer to "[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" for help).<br>

## Step 2: Request an Interstitial Ad ##
Next, create an AdColonyInterstitialListener and request an ad. This request should take place sometime before you plan on displaying the interstitial.
```java
AdColonyInterstitialListener listener = new AdColonyInterstitialListener() {
    @Override
    public void onRequestFilled(AdColonyInterstitial ad) {
        /** Store and use this ad object to show your ad when appropriate */
    }
};

AdColony.requestInterstitial(ZONE_ID, listener);
```

## Step 3: Show the Interstitial Ad ##
Using the ad object passed back via the AdColonyInterstitialListener, show your ad object when appropriate:
```java
ad.show();
```