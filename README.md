# Kawaii Worlds Android project

This is a Java-only Android WebView wrapper around the Kawaii Worlds multiplayer client.
It is designed to support 32-bit ARM and 64-bit Android devices because it contains no
native ABI-specific libraries. It requires Android 6.0+ (API 23).

## Build an APK
Open this folder in Android Studio and build `app` / `assembleDebug`, or push the project
to a GitHub repository and run the **Build Android APK** workflow under Actions.
The workflow uploads `app-debug.apk` as an artifact.

## Connect to your multiplayer server
The app contains the client, not the public server. Deploy the Node.js server from the
separate `kawaii_multiplayer_online.zip` project to a host that supports WebSockets.
Launch the app, enter the server URL (for example `https://your-host.example`), then
choose a player name and room code. Friends use the same server URL and room code.

Use HTTPS/WSS for public deployment. This is a debug-build starter, not a Play Store
release; release signing, privacy policy, moderation and server hardening are still needed.
