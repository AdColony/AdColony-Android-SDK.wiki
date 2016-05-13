###Instructions###
Once you've performed the required project setup, you can display an AdColony interstitial ad in your app in 3 easy steps:
####Step 1: Import and Configure AdColony####
First, make sure you have imported the AdColony library:
```java
import com.adcolony.ads.*;
```
Next, in your Activity's onCreate method, call configure like so:
```java
@Override
protected void onCreate( Bundle bundle )
{
  super.onCreate( bundle );
  AdColony.configure( this, APP_ID, ZONE_IDS );
  ...
}
```
Replace APP_ID and ZONE_IDS with your app and zone ids gathered from the [AdColony Dashboard](http://clients.adcolony.com) (please refer to "[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" for help).<br>

===
####Step 2: Request an Interstitial Ad####
After calling configure, create an AdColonyInterstitialListener:
```java
AdColonyInterstitialListener listener = new AdColonyInterstitialListener() 
{
    @Override
    public void onRequestFilled( AdColonyInterstitial ad )
    {
        /** Store and use this ad object to show your ad when appropriate */
    }
};
```
Next, request an ad. This request should take place sometime before you plan on displaying the interstitial. This logic will vary from app to app, but a good starting point may be to check if you have an ad in your Activity's onResume() callback (and requesting one if not):
```java
@Override
protected void onResume()
{
  super.onResume();

  /** Request an ad if appropriate */
  if (ad == null || ad.isExpired())
  {
    AdColony.requestInterstitial( ZONE_ID, listener );
  }
  ...
}
```

===
####Step 3: Show the Interstitial Ad####
Using the ad object passed back via the AdColonyInterstitialListener, show your ad object when appropriate:
```java
ad.show();
```
