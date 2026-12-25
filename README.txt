STADIUM X — Android project

This is an Android Studio project wrapping the supplied HTML game in an Android WebView.
It is a project source package, NOT a compiled APK.

To build the APK:
1. Install Android Studio on a computer.
2. Open this folder (STADIUMX-Android) in Android Studio.
3. Allow Gradle sync/downloads to finish.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the APK location; use its generated app-debug.apk.

Notes:
- The game uses Three.js from a CDN and Google Fonts, so an internet connection is needed for those external resources.
- The match mode's 3D rendering depends on WebGL support in the phone's WebView.
