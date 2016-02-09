Currently, we only officially support building for Android platforms. It's very possible that you can build a version of the application for iOS, Windows Phone, or any other platform supported by Cordova, but we have not extensively tested anything aside from Android. As such, this guide focuses on the build process for Android.

## Prerequisites
* Java Development Kit 1.7
* Android SDK
* NodeJS / Node Package Manager
* Cordova

Within the Android SDK Manager, make sure you have the Android SDK Build Tools for API 22 and API 24, as well as the Android Support Library.

##Build Setup
From the root directory of the application's source code (the directory containing the 'www' folder), run the command "cordova platform add android".

##Building the Application
From that same directory, call "cordova build android" to build the .apk file for the app. If you want to run it directly on an android device, enable USB Debugging on the device, connect it to the computer via USB, and run "cordova run --device" instead.

##Notes
There is nothing special about our build process compared to what you would use for any application built with Cordova. As such, you can find more general, but potentially more detailed documentation [on their website](https://cordova.apache.org/docs/en/latest/guide/cli/index.html).