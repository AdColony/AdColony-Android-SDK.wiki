This SDK integration guide covers all supported platforms. When necessary, there may be platform-specific sections.

###Major Features
[Installation and Initialization](#Installation-and-Initialization) - Initializing and configuring the AdColony SDK
Stats - Instrument application for desired stats (used for both segmentation and automation)
Messaging - Native push notifications & custom in-app messaging (banners & modals)
Deep Links - Launch your application from other applications/ads and receive custom payloads
VIP Ranks - Retrieve VIP rank data about a user to customize their experience
Rewards - Grant digital rewards to users
In-App Purchases - Notify service of In-App purchases (used to incentivize spend & monetization)
User Interface - Provide access to Overlay from your application
Usage Scenarios - Typical integration scenarios
Version Information:

Modified: September 13, 2016
Unity Plugin Version: 2.3.1
iOS SDK Version: 2.7.1
Android SDK Version: 2.5.1

###Installation and Initialization
####Installation
1. Follow the same instructions for AdColony.
2. If using the Push Messaging Service, add the following line to the dependencies block in the app module's build.gradle file:


    ```compile 'com.google.android.gms:play-services-gcm:9.0.0'```

