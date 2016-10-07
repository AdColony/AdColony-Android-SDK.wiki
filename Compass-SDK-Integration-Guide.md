This SDK integration guide covers all supported platforms. When necessary, there may be platform-specific sections.

###Major Features
* [Installation and Initialization](#Installation-and-Initialization) - Initializing and configuring the AdColony SDK
* [Stats](#Stats) - Instrument application for desired stats (used for both segmentation and automation)
* [Messaging](#Messaging) - Native push notifications & custom in-app messaging (banners & modals)
* [Deep Links](#Deep-Links) - Launch your application from other applications/ads and receive custom payloads
* [VIPRanks](Compass-SDK-Integration-Guide#VIP-Ranks) - Retrieve VIP rank data about a user to customize their experience
* [Rewards](./Compass-SDK-Integration-Guide#Rewards) - Grant digital rewards to users
* [In App Purchases](#In-App-Purchases) - Notify service of In-App purchases (used to incentivize spend & monetization)
* [User Interface](#User Interface) - Provide access to Overlay from your application
* [Usage Scenarios](#Usage Scenarios) - Typical integration scenarios

###Version Information:

Modified: September 13, 2016
Unity Plugin Version: 2.3.1
iOS SDK Version: 2.7.1
Android SDK Version: 2.5.1

###Installation and Initialization
####Installation
1. Follow the same instructions for AdColony.
2. If using the Push Messaging Service, add the following line to the dependencies block in the app module's build.gradle file:

    ```compile 'com.google.android.gms:play-services-gcm:9.0.0'```

####Initialization
All notifications and callbacks are handled from the single AdColonyPubServicesCallbacks class. We also recommend that there is a single implemented AdColonyPubServicesCallbacks class that receives all the notifications from the SDK. For example, the AdColonyPubServicesCallbacks class could be created in the project’s application ```onCreate()``` method, to make sure there is a single instance.

In order to ensure that you receive all callbacks, the following code should be called before configure.
    ```AdColonyPubServices.addListener(callbacks);```

The SDK requires an Activity reference, so we recommend that the SDK configuration occurs in the ```onCreate()``` method in your Main Launcher Activity. Also, ```AdColony.configure()``` must be called before ```AdColonyPubServices.configure()```. See the example in an activity below:
   ```java
   public class MyActivity extends Activity{
      private static final String APP_ID = "app-id-from-AdColony-dev-portal";
      @Override
      protected void onCreate(Bundle savedInstanceState) {
         super.onCreate(savedInstanceState);
         // Configure AdColony for Ads (must be first)
         AdColony.configure(this, null, APP_ID, null);

         // Configure AdColony for Publisher Services
         AdColonyPubServices.configure(this, null);
      }
   }
```
In the example above, the second parameter in ```AdColonyPubServices.configure()``` is a map of initialization parameters. For most situations, an app just needs to pass null as this parameter, as it is handled internally during the configuration process. This parameter is only used in special situations. Also, in this example, the value of ```APP_ID``` can be obtained from the AdColony developer console.

###Stats

###Messaging

###Deep Links

###VIP Ranks

###Rewards

###In App Purchases

###User Interface

###Usage Scenarios