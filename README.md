# TwinSpace VIRTUAL - No Work Profile Needed

This is the SECOND version. Use this one if Work Profile is blocked on your phone (Xiaomi, Vivo, Oppo, etc.)

## How it works - Virtual Container
- TwinSpace runs a virtual container INSIDE itself using VirtualApp (open source engine, same idea as Parallel Space MultiDroid)
- When you clone WhatsApp, it installs WhatsApp APK inside the container as Virtual User 0, 1, 2, 3
- Each Virtual User has separate data, separate login
- Launch via VirtualCore.launchApp(userId, packageName)
- NO Work Profile. NO root. NO Device Admin. NO second user.

## Build
1. Open TwinSpace-Virtual folder in Android Studio
2. Gradle sync (needs internet for JitPack VirtualApp)
3. Connect real phone, Android 7+ (minSdk 24)
4. Run. Grant All Files / Storage permission if asked.
5. Tap + CLONE AN APP -> WhatsApp -> Create -> OPEN
6. Second WhatsApp opens INSIDE TwinSpace, login with 2nd number.

## Why this version is different from v1
- v1 = Work Profile: official, best for banking, but blocked on many phones
- v2 (this) = Virtual Container: works everywhere, best for social + games, but banking apps may detect virtualization and refuse. That's normal for ALL cloners including Parallel Space.

## Files
- TwinSpaceApp.kt - starts VirtualCore in attachBaseContext
- VirtualEngineManager.kt - install / launch / pause / uninstall in Virtual Space
- MainActivity.kt / AddAppActivity.kt - UI
- build.gradle.kts - includes com.github.asLody:VirtualApp:2.0.0

## Important notes for Android 13/14
- VirtualApp is old (last update ~2019). It works best on Android 10-13.
- On Android 14, you may need to allow "Allow restricted settings" for TwinSpace in App Info > 3 dots.
- If an app crashes in Virtual Space, try 32-bit version or update VirtualApp to a newer fork like BlackBox (io.github.benjaminman...). The code structure stays the same, only the engine class changes.

TwinSpace Virtual v2.0.0
