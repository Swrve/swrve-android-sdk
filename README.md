[![CircleCI](https://circleci.com/gh/Swrve/swrve-android-sdk.svg?style=shield)](https://circleci.com/gh/Swrve/swrve-android-sdk)

What is Swrve
-------------
Swrve is a single integrated platform delivering everything you need to drive mobile engagement and create valuable consumer relationships on mobile.  
This native Android SDK will enable your app to use all of these features.

Getting started
---------------
Have a look at the quick integration guide at https://docs.messagegears.com/swrve-android

The guide is also available as Markdown, at https://docs.messagegears.com/swrve-android.md. If you use an AI coding assistant, see [Using an AI coding assistant](https://docs.messagegears.com/swrve-using-an-ai-coding-assistant) to point it at the current guide.

Installation
------------
The SDK is published to Maven Central in three flavors. Add the one matching your push provider to your app's `build.gradle`:

```groovy
// Firebase Cloud Messaging
implementation 'com.swrve.sdk.android:swrve-firebase:12.4.0'

// Huawei Mobile Services
implementation 'com.swrve.sdk.android:swrve-huawei:12.4.0'

// No push support
implementation 'com.swrve.sdk.android:swrve:12.4.0'
```

Use an exact version, not a range such as `12.+`. To check the latest version, see the `<release>` element in the [swrve-firebase metadata on Maven Central](https://repo1.maven.org/maven2/com/swrve/sdk/android/swrve-firebase/maven-metadata.xml). Some Maven search sites show an older version as the latest.

Push notifications
------------------
A push integration can build and run while its notifications never display. Adding the SDK isn't enough on its own. Your app also needs:

- **A default notification channel** in `SwrveNotificationConfig`. The SDK doesn't create one, and without it Swrve push notifications don't display on Android 8.0 and later.
- **A monochrome small icon.** A full-color icon displays as a solid white shape in the status bar.
- **A notification permission request.** On Android 13 and later, notifications don't display until the user grants permission.

For the full steps, see [Push notifications](https://docs.messagegears.com/swrve-android#push-notifications). To confirm your integration is complete, see [Check your push integration](https://docs.messagegears.com/swrve-android#check-your-push-integration).

Requirements
------------
### Android 6.0 (API 23) or later

Samples
-------
Have a look at the samples in the [samples folder](samples/README.md).

Building from source
--------------------
Most integrations should use the Maven Central artifacts above. To build the AAR yourself, run the following from the `SwrveSDK` folder:

`../gradlew clean build assemble`

The AAR is generated in `build/outputs/aar`, one per flavor: `firebase` for FCM push, `huawei` for HMS push, and `core` for no push.

Contributing
------------
We would love to see your contributions! Follow these steps:

1. Fork this repository.
2. Create a branch (`git checkout -b my_awesome_feature`)
3. Commit your changes (`git commit -m "Awesome feature"`)
4. Push to the branch (`git push origin my_awesome_feature`)
5. Open a Pull Request.

License
-------
© Copyright Swrve Mobile Inc or its licensors. Distributed under the [Apache 2.0 License](LICENSE).  
Google Play Services Library Copyright © 2012 The Android Open Source Project. Licensed under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0).  
Gradle Copyright © 2007-2011 the original author or authors. Licensed under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0).
