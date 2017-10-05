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

### The e-mission logo shows up and then I get a white screen ###

This is the White Screen Of Death (WSOD) and typically indicates that you have a syntax error preventing the scripts from loading. This not an e-mission specific issue - you can search for WSOD and techniques to resolve it. One issue to note is that, if you are running in XCode, the WSOD errors are not necessarily visible in the xcode error logs.

![](https://files.gitter.im/e-mission/e-mission-phone/vNhn/thumb/Screen-Shot-2017-10-04-at-9.14.43-PM.png)

In order to see the syntax errors, you simply need to connect a debugger to the emulator. For iOS, the debugger is built in to Safari (https://www.lifewire.com/how-to-enable-safari-develop-menu-2260894), for android, the debugger is built in to chrome (http://geeklearning.io/apache-cordova-and-remote-debugging-on-android/).

One issue is that if there is a syntax error, it might have occurred during startup, which means that you can only connect the debugger after the error is past. This is why I have judiciously sprinkled the startup code with alerts like the one below.

```
in www/js/app.js

.run(function($ionicPlatform, $rootScope, $http, Logger,
    CustomURLScheme, ReferralHandler, UpdateCheck) {
  console.log("Starting run");
  // alert("Starting run");
```

If you restore one of the alerts removing the comments - e.g.

```
  // alert("Starting run");  ------>   alert("Starting run");
```

the app will pause execution at that point. This gives you time to connect the debugger, and when you dismiss the alert, see the error.