Steps to complete Doc Scanner + Uploader

1. Auth0 prototype - "Auth0SignIn"
2. Get #1 deployed and working on both iOS and Android
3. Document Scanner App prorotype "DocScanner"
4. Iterate on #3 with results from 1+2.

Android URI: auth0signin://d2financial.us.auth0.com/android/com.hummingbirddev.auth0signin/callback
iOS URI: com.hummingbirddev.auth0signin://d2financial.us.auth0.com/ios/com.hummingbirddev.auth0signin/callback


Auth0 Sign In App Notes
- If I have the JWT, I can use Auth0 to get User info and put it into a Custom Data Type, thus reintegrating with FlutterFlow systems. CDT docs: https://docs.flutterflow.io/data-and-backend/custom-data-types/custom-data-type-with-api
- To get the JWT, the user just needs to hit 'Login' and be redirected properly to the Auth0 Universal Log In Page. 
- Only issue is I will have to handle Logged in / Not logged in page behavior myself
- The more pressing issue is mobile apps will have to be hand-modified with one final addition before they can be deployed anytime a new version is released (huge L) and testing will be difficult for any  large project

For android, steps to create Auth0 app after completing work in FF:
-2. Set Kotlin version to highest version in FlutterFlow
-1. Push to GitHub and pull to machine
0. Open project in Android Studio
1. Modify build.gradle per Auth0 instructions:
	- add "manifestPlaceholders += [auth0Domain: "d2financial.us.auth0.com", auth0Scheme: "auth0signin"]" to android.defaultConfig in the MODULE build.gradle (second level, not top level)
2. Copy in local.properties to inform where flutterSdk is
2. Run $>flutter pub get in Android Studio terminal
3. Build APK