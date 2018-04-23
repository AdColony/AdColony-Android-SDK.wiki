### Overview ###
This documentation is provided for compliance with GDPR. If you are collecting consent from your users, you can make use of APIs discussed below to inform AdColony and all downstream consumers of this information. Please see our [GDPR FAQ](https://www.adcolony.com/gdpr/) for more information.

---
### Passing Consent via AdColonyAppOptions ###
#### Versions 3.3.3 and Below ####
If you are using an SDK version lower than Android v3.3.4, you must use our setOption() methods to pass this information with specific keys:<br>
* "forget_device" : boolean - Setting to inform AdColony and all downstream consumers to remove all sensitive personal data for this device.
* "disable_processing" : boolean - Setting to disable processing of sensitive personal data within AdColony and all downstream consumers of that data.
* "disable_storage" : boolean - Setting to disable storage of sensitive personal data within AdColony and all downstream consumers of that data.

##### Example Code #####
```java
AdColonyAppOptions options = new AdColonyAppOptions()
    .setOption("forget_device", false)
    .setOption("disable_processing", true)
    .setOption("disable_storage", false);

// Pass options object to AdColony in your configure call
AdColony.configure(activity, options, APP_ID, ZONE_ID);
```
---
#### Versions 3.3.4 and Above ####
In Android v3.3.4, we've added explicit methods to our AdColonyAppOptions API to pass this information without having to specify exact keys to send through the arbitrary setOption() method.

##### Example Code ####
```java
AdColonyAppOptions options = new AdColonyAppOptions()
    .setForgetDevice(false)
    .setDisableProcessingPersonalInformation(true)
    .setDisableStoringPersonalInformation(false);

// Pass options object to AdColony in your configure call
AdColony.configure(activity, options, APP_ID, ZONE_ID);
```