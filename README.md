# Tempo: customizable interval timer for Android

A ready-built APK is in `dist/Tempo.apk`.

## Technology

- **Language:** Kotlin 2.0.21.
- **UI:** Android platform Views built in code. No AndroidX and no third-party libraries; only the Kotlin runtime ships in the app. Chosen for a small APK and because it builds with the bare SDK tools.
- **Architecture:** `core/` is pure Kotlin (preset model and a state machine with no Android types, unit tested). `TimerController` is the single owner of the running timer; screens, notification, widget, alarm and boot all go through it. State is saved as JSON in SharedPreferences.
- **Versions:** minimum Android 8.0 (API 26). Compiles and targets API 34 (Android 14); runs on newer versions.
- **Timing:** deadlines use the monotonic clock and chain from step to step, so there is no accumulated drift. An exact alarm ends each step. A foreground service keeps the notification and controls alive. After a reboot the deadline is rebuilt from the wall clock.

## Structure

```
tempo/
├── build.sh                      build with SDK tools only
├── settings.gradle.kts, build.gradle.kts, gradle.properties, gradlew, gradle/
├── signing/debug.keystore        local test key (keep it to install updates)
├── dist/Tempo.apk
└── app/
    ├── build.gradle.kts
    └── src/
        ├── main/AndroidManifest.xml
        ├── main/java/app/tempo/timer/
        │   ├── core/    Model.kt, Engine.kt
        │   ├── data/    Store.kt
        │   ├── system/  TimerController, TimerService, Notifications, Receivers, TimerWidget
        │   └── ui/      BaseActivity, Views, Main, Timer, Display, Editor, Settings
        ├── main/res/    layout, drawable, values, values-night, xml, mipmap
        └── test/java/app/tempo/timer/EngineTest.kt
```

## Build the APK

### Android Studio or Gradle (not yet verified, see below)
1. Install a current Android Studio and, in SDK Manager, **Android SDK Platform 34**.
2. Open the `tempo` folder and let it sync (needs internet the first time). Use JDK 17 or 21.
3. Run `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`).
4. Output: `app/build/outputs/apk/debug/app-debug.apk`
5. Tests: `./gradlew testDebugUnitTest`

### build.sh (how the included APK was made; Linux or macOS)
Set `ANDROID_JAR` and `KOTLIN_HOME`, put `aapt2`, `zipalign`, `apksigner` and `d8` (or `dalvik-exchange`) on PATH, then run `./build.sh`. Output: `dist/Tempo.apk`.

## Install
Copy the APK to the phone, open it, and allow installs from that app when asked. Or: `adb install -r dist/Tempo.apk`.

This is a debug-signed build for your own use. For distribution, create your own release key and keep it safe.

## Permissions

| Permission | Why | Asked at runtime? |
|---|---|---|
| POST_NOTIFICATIONS | Countdown, controls and alerts | Yes, on first start (Android 13+) |
| FOREGROUND_SERVICE, FOREGROUND_SERVICE_SPECIAL_USE | Keep an active timer running in the background | No |
| USE_EXACT_ALARM (13+), SCHEDULE_EXACT_ALARM (12) | End each step on time, also in Doze | No; on Android 12 you can switch it off in system settings |
| RECEIVE_BOOT_COMPLETED | Restore a timer after reboot | No |
| POST_PROMOTED_NOTIFICATIONS | Request Android 16 Live Update treatment | No; can be switched off in settings |

No internet, storage, overlay or wake lock permission. If you publish on Google Play, its policies on exact alarms and special-use services need review, and Play requires a newer target API.

## Lock screen and always-on display limits

- The lock screen view is the timer notification. The phone's maker and your settings decide its layout, and whether buttons show before unlocking.
- **No app can draw on the system always-on display.** Android 16 may show a Live Update more prominently, including on the AOD of some devices. This has not been tested on Realme UI; do not rely on it.
- **Timer display mode** is an ordinary dim screen inside the app that stays on while the timer runs. It uses more battery than real AOD. It shifts its content to reduce burn-in risk. It can appear over the lock screen when lock screen details are enabled.
- Realme and similar phones may stop background apps. If alerts are late or missing, allow background activity and auto-launch in the app's settings.
- A force stop cancels alarms and the service until you open the app again. Android does this by design.
- After a reboot the timer is restored once you have unlocked the phone. Time spent off counts, and a finish long past is reported quietly.
- With the screen off, steps shorter than about 5 seconds may alert late.
- Lock screen widgets exist only on some Android versions and devices; the widget is designed for the home screen.
- The timer uses the alarm volume when finished. Do Not Disturb settings can still silence it.
- While an exact alarm is set, the status bar may show an alarm icon.

## Test status

Verified: compile, APK signature, manifest, and 12 engine unit tests.
**Not verified:** anything on a device or emulator, and the Gradle build (its downloads were unreachable where this was made).

### 5-minute phone check
1. Start HIIT, lock the phone: countdown and buttons appear; step changes alert.
2. Pause, resume and skip from the lock screen.
3. Swipe the app from recents; the timer keeps going.
4. Start a 5-minute timer, reboot, unlock: it returns with the correct time.
5. Add the widget; try its three buttons.
6. Open Timer display mode, turn the screen off and on.
7. Rotate on each screen; try large font size and both themes.
