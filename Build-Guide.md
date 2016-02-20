Currently, we only officially support building for Android platforms. It's very possible that you can build a version of the application for iOS, Windows Phone, or any other platform supported by Cordova, but we have not extensively tested anything aside from Android. As such, this guide focuses on the build process for Android.

## IMPORTANT NOTE
Make sure you completely uninstall the previous version from your device before installing the new version. Otherwise, persistent data from the previous version may affect the app in unexpected ways.

## Prerequisites
* [Java Development Kit 1.7](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Android SDK](http://developer.android.com/sdk/index.html)
* [NodeJS / Node Package Manager](https://nodejs.org/en/download/)
* Cordova (_available through npm_)

Within the Android SDK Manager, make sure you have the Android SDK Build Tools for API 22 and API 24, as well as the Android Support Library.  
Follow [this](http://developer.android.com/sdk/installing/adding-packages.html) tutorial for installing the AndroidSDK.  
In addition make sure to install the support repositories by checking  
`Android Support Repository`  
from the extras section

##Build Setup
Once you have all the required frameworks:  
1. Get source code:  
`git clone https://github.com/ischaaf/BuddingBudget.git`  
`cd PROJECT_DIRECTORY/client`  
2. Ensure you have Cordova and PhoneGap installed, if not run:  
`npm install -g phonegap`  
`npm install -g cordova`  
3. Install all other dependencies:  
`npm install`  
4. Add the android platform  
`cordova platform add android`

##Building the Application
To build the app run:  
`cordova build android`  
This will output the .apk file in:  
`PROJECT_DIRECTORY/client/platforms/android/build/outputs/apk`  
If you wish to run the build directly on a device, first enable USB Debugging on the device, connect it to the computer via USB, then run  
`cordova run --device`

##Notes
There is nothing special about our build process compared to what you would use for any application built with Cordova. As such, you can find more general, but potentially more detailed documentation [on their website](https://cordova.apache.org/docs/en/latest/guide/cli/index.html).