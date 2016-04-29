###Instructions###
In general, the process and API for showing a rewarded interstitial ad is the same as for our interstitial ads (see [[Showing Interstitial Ads]]). Below are any additional instructions/options for our rewarded interstitials.

===
####Listen For Reward Events:####
Create and set reward listener for your app to be alerted of reward events:
```java
AdColonyRewardListener listener = new AdColonyRewardListener()
{
    @Override
    public void onReward( AdColonyReward reward )
    {
        /** Query the reward object for information here */
    }
};

/** Set reward listener for your app to be alerted of reward events */
AdColony.setRewardListener( listener );
```
===
####Ensure Your Zone Is V4VC Enabled:####
As shown below, ensure the zone you wish to show rewarded ads from is set to V4VC on the AdColony dashboard:
[[assets/V4VC.png|alt=V4VC Zone]]

===
####Rewarded Ad Options:####
If you would like to use our reward confirmation/results dialogs, you can send in this information via the AdColonyAdOptions object when the ad request is made:
```java
AdColonyAdOptions options = new AdColonyAdOptions()
    .enableConfirmationDialog( true )
    .enableResultsDialog( true );

/** Pass in options object when ad request is made */
AdColony.requestInterstitial( ZONE_ID, listener, options );
```
Where 'ZONE_ID' is your String zone identifier and 'listener' is your AdColonyInterstitialListener object for this request.