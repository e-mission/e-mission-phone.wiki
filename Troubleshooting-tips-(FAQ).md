Troubleshooting
---

### ios simulator doesn't work ###

Sometimes the IOS emulator doesn't work when called from command line. If so, you can use Xcode to load
the project:

``
      /e-mission-phone/platforms/ios/emission.xcworkspace
``

and then run the project with IOS emulator.
Make sure you use the most recent version of Xcode - older versions may not support some newer functionality.

### android build fails with gradle errors ###

Some versions of Gradle create unnecessary files that may result in errors while building the app. Gradle 2.14.1 has proven to work without any issues.
If errors persist, make sure 
``
	  /e-mission-phone/platforms/android/gradle/wrapper/gradle-wrapper.properties
``
looks like this:
```
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-2.14.1-all.zip
```
### Android platform SDK API levels ###

The Android platform requires API levels 18-21, make sure you have installed them in the SDK manager.

