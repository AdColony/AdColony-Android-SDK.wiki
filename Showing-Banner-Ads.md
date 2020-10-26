* [[Project Setup]]
* [[Showing Interstitial Ads]]
* [[Showing Rewarded Interstitial Ads]]
* Showing Banner Ads
* [[Privacy Laws]]
* [[SDK API Details]]
* [[Publisher Reporting API]]

---

Once you've performed the required project setup, you can display an AdColony banner ad in your app in a few easy steps:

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
Replace APP_ID and ZONE_IDS with your app and zone ids gathered from the [AdColony Dashboard](http://clients.adcolony.com) (please refer to "[Publisher Apps & Zones Setup](https://support.adcolony.com/helpdesk/web-dashboard-publisher-apps-zones-setup)" for help).<br>

## Step 2: Request and Display a Banner Ad ##
Next, create an AdColonyAdViewListener, choose an ad size and request an ad.
```java
AdColonyAdViewListener listener = new AdColonyAdViewListener() {
    @Override
    public void onRequestFilled(AdColonyAdView ad) {
        /** Add this ad object to whatever layout you have set up for this placement */
    }
};

AdColony.requestAdView(ZONE_ID, listener, AdColonyAdSize.BANNER);
```

## Step 3: Destroy the Banner Ad ##
Lastly, when you have removed the view from your layout and are no longer planning on making use of it, call destroy() so that we can destroy the view and clean up any internal references.
```java
ad.destroy();
```