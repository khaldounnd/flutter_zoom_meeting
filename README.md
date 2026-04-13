# Flutter Zoom Meeting SDK

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

#### This is a fork of [Flutter_Zoom](https://github.com/zoualfkar15/flutter_zoom_meeting_sdk) with some needed changes.

## Zoom Meeting SDK version

This plugin is built against **Zoom Meeting SDK `6.7.5.37500`** on Android.

## Android setup

### 1. Drop the `mobilertc.aar` in place

The `mobilertc.aar` (~315 MB) is too large to commit and is therefore listed in
`android/.gitignore`. You must obtain it yourself from the Zoom Marketplace and
place it at:

```
android/libs/mobilertc.aar
```

Download the matching SDK bundle (`zoom-sdk-android-6.7.5.37500`) from the
[Zoom Marketplace](https://marketplace.zoom.us/) → *Build App* → *Meeting SDK*
→ *Android*, then copy `mobilertc-android-studio/mobilertc/mobilertc.aar` into
the `android/libs/` directory of this plugin.

The host app picks the `.aar` up automatically — `android/build.gradle` in the
host resolves the plugin's location from `.flutter-plugins-dependencies` and
adds `<plugin>/android/libs/` as a `flatDir` repository.

### 2. Minimum requirements

The Zoom Meeting SDK 6.7.5 requires:

| Setting              | Minimum         |
|----------------------|-----------------|
| `minSdkVersion`      | **28** (Android 9) |
| `compileSdkVersion`  | 35              |
| Android Gradle Plugin| 8.9.1+          |
| Gradle               | 8.11.1+         |
| JDK / Java target    | 17              |
| Kotlin               | 2.1.0+          |

Set `minSdkVersion 28` in your app's `android/app/build.gradle`.