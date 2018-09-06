* [[Project Setup]]
* [[Showing Interstitial Ads]]
* [[Showing Rewarded Interstitial Ads]]
* GDPR
* [[API Details]]

---

This documentation is provided for compliance with the European Union's General Data Protection Regulation (GDPR). If you are collecting consent from your users, you can make use of APIs discussed below to inform AdColony and all downstream consumers of this information. Please see our [GDPR FAQ](https://www.adcolony.com/gdpr/) for more information.

## Passing Consent via AdColonyAppOptions ##
In the Android SDK v3.3.4, we have added explicit methods to our AdColonyAppOptions API for GDPR compliance. We require the GDPR consent string to have a value of "1" or "0". A value of "1" implies the user has given consent to store and process personal information and a value of "0" means the user has declined consent.

### Code Example ###
```java
// Your user's consent String. In this case, the user has given consent to store
// and process personal information.
String consent = "1";

// The value passed via setGDPRRequired() will determine the GDPR requirement of 
// the user. If it's set to true, the user is subject to the GDPR laws.
AdColonyAppOptions options = new AdColonyAppOptions()
    .setGDPRConsentString(consent)
    .setGDPRRequired(true); 

// Pass options object to AdColony in configure call, or later in the session via
// AdColony.setAppOptions().
AdColony.configure(activity, options, APP_ID, ZONE_ID);
```

**_NOTE:_** Originally this method for passing consent was designed to follow the guidelines provided by the [Interactive Advertisement Bureau](https://iabtechlab.com/standards/gdpr-transparency-and-consent-framework/). At the time of our GDPR compliant 3.3.4 release, these guidelines have not been finalized. A separate announcement will be made in the future when this changes.