# Context Aware Coach Demo

Smart wearable (HarmonyOS watch) health coach that combines several sensors (heart rate, ambient temperature, barometer, accelerometer, pedometer) on one dashboard, classifies motion as Resting, Light or Active from the accelerometer magnitude, and shows rule-based advice. Critical values (heart rate 150+ while active, a jump of 25 bpm, temperature 38 °C+) publish a notification and vibrate. A reports screen shows heart rate min/max/average, temperature range, steps and active/rest time for the session. **`MOCK_MODE` is `true` in `pages/Index.ets`, so out of the box the app shows random values every 600 ms and never subscribes to the sensors.** Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page that swaps three child views with `@State` flags |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor.on`/`off` for `ACCELEROMETER`, `HEART_RATE`, `PEDOMETER`, `BAROMETER`, `AMBIENT_TEMPERATURE`), Notification Kit (`notificationManager.publish`), Ability Kit (`abilityAccessCtrl`), `@ohos.vibrator`, `@ohos.security.cryptoFramework` (random mock values) |
| Permissions | None declared in `module.json5`. The code requests `ohos.permission.ACCELEROMETER`, `ohos.permission.ACTIVITY_MOTION`, `ohos.permission.READ_HEALTH_DATA` at runtime and calls the vibrator |
| Bundle | `com.hmosdemos.wearable.context_aware_demo` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | All logic: mock timer, permission request, sensor subscriptions (`SENSOR_INTERVAL` 200 ms), advice rules, alerts, report aggregation |
| `entry/src/main/ets/pages/StartView.ets` | Welcome screen with Enable/Stop and See Reports |
| `entry/src/main/ets/pages/DashboardView.ets` | Live metrics grid, motion level, suggestion text |
| `entry/src/main/ets/pages/ReportsView.ets` | Session summary |
| `entry/src/main/ets/common/PermissionHelper.ets` | Singleton wrapper around `requestPermissionsFromUser`; needs `setUIContext` from `EntryAbility` |
| `entry/src/main/ets/common/SecureRandom.ets` | `secureRandomInt` for mock values |
| `entry/src/test/`, `entry/src/ohosTest/` | DevEco template tests only |

## Before it runs

- Real sensor data: set `MOCK_MODE = false` in `pages/Index.ets`, and declare the three runtime permissions plus `ohos.permission.VIBRATE` under `requestPermissions` in `entry/src/main/module.json5`; without the declarations the permission request fails.
- Sensors need a physical watch; the emulator and Previewer have no heart rate or barometer data.
- Notifications need notification permission for the app on the watch; the code does not call `requestEnableNotification`.

## How the advice works

- `updateAdvice` runs on every sensor callback. Normal advice changes at most once per `ADVICE_INTERVAL_MS` (60 s) unless the state is critical; a sudden heart rate jump bypasses the throttle.
- `updateDailyReports` counts `activeMinutes`/`restMinutes` once per second of callbacks, so the values are seconds, not minutes.
- Unsubscribe every sensor in `aboutToDisappear` and `stopSensors`; keep both lists in sync when adding a sensor.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (API 20).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable). Mock mode also runs on the emulator.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Declare in `module.json5` every permission the code requests, and only those.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
