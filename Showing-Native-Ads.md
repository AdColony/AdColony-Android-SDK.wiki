### Notes ###
If you are interested in integrating native ads into your app, please contact us at aurora@adcolony.com.

In order to comply with contractual requirements regarding implementation and valid impressions, we require the following from Publishers:<br><br>
1. The ad view must be placed in a viewable area and nothing should be covering it.<br>
2. Ads will automatically start/pause/resume in accordance with contractual requirements. No unauthorized tactics may be used to alter this behavior.

### Instructions ###
Once you've performed the required project setup, you can display an AdColony native ad in your app in 4 easy steps:
#### Step 1: Import and Configure AdColony ####
First, make sure you have imported the AdColony library:
```java
import com.adcolony.sdk.*;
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
Replace APP_ID and ZONE_IDS with your app and zone ids gathered from the [AdColony Dashboard](http://clients.adcolony.com) (please refer to "[Setting up Apps and Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones)" for help). Please ensure that your zones are Instant-Feed enabled.<br>

---
#### Step 2: Request a Native Ad ####
Create an AdColonyNativeAdViewListener and request an ad. This request should take place as early as possible before you plan on displaying the ad view.
```java
AdColonyNativeAdViewListener listener = new AdColonyNativeAdViewListener()
{
    @Override
    public void onRequestFilled( AdColonyNativeAdView ad )
    {
        /** Store this ad view object to be added to your layout when appropriate */
    }
}

AdColony.requestNativeAdView( ZONE_ID, listener, AdColonyAdSize.MEDIUM_RECTANGLE );
````
---
#### Step 3: Construct/Display Your Native Ad Placement ####
Using the ad view object passed back via the AdColonyNativeAdViewListener, construct and display your ad placement:
```java
/**
* Use the native ad object to retrieve and display any metadata that you wish to add to your native placement:
* ad.getAdvertiserName() - required
* ad.getEngagementButton() - required, given that one is available.
* ad.getDescription() - optional 
* ad.getTitle() - optional 
* ad.getIcon() - optional
*/

/** Add the actual ad object which represents the actual ad container */
native_ad_layout.addView( ad, layout_params );
```
Please ensure that your ad placement includes some text (and an optional image) indicating that the content is paid/sponsored by the advertiser.

---
#### Step 4: Destroy Your Native Ad View Object ####
Once removed from your layout, destroy the native ad view object so that we can release all associated resources.
```java
ad.destroy();
```