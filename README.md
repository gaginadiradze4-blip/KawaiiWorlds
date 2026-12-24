# KawaiiWorlds Android project

A small standalone kawaii world demo packaged in an Android WebView. The app can open on Android 6+ and includes a field for a WebSocket multiplayer server URL. Multiplayer requires a separately hosted compatible server; this starter demo does not include a hosted server.

## Build
GitHub Actions runs `gradle assembleDebug` with Gradle 8.9 and Java 17. Open Actions and run **Build Android APK**. Download the `KawaiiWorlds-Android-APK` artifact and extract `app-debug.apk`.
