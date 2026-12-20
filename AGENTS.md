# How to use light sensor

Smart wearable (HarmonyOS watch) codelab "SmartLux": one page subscribes to the ambient light sensor and shows the current lux value, a message (dark below 50 lux, moderate below 500, daylight above) and a derived brightness percentage. The page background switches between black, gray and white with the light level. A `dataTransfer` continuous background task is started while the page is shown so the sensor keeps reporting when the app is in the background. The app does not change the screen brightness. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.0.1(13), compatible only; no `targetSdkVersion` in `build-profile.json5` |
| Kits | Sensor Service Kit (`sensor.on/off`, `SensorId.AMBIENT_LIGHT`), Background Tasks Kit (`backgroundTaskManager`, `BackgroundMode.DATA_TRANSFER`), Ability Kit (`wantAgent`), Basic Services Kit |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING`, `ohos.permission.RUNNING_LOCK` |
| Background mode | `backgroundModes: ["dataTransfer"]` on `EntryAbility` |
| Bundle name | `com.hmosdemos.wearable.how_to_make_smart_lux` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Puts the `UIAbilityContext` into `AppStorage` under `context` in `onCreate` |
| `entry/src/main/ets/pages/Index.ets` | Reads `context` with `@StorageLink`, starts the background task and the sensor in `aboutToAppear`, stops both in `aboutToDisappear`; theme and message thresholds |

## How it works

- The page depends on `AppStorage` key `context`; without it `aboutToAppear` logs an error and starts nothing.
- The sensor callback writes `data.intensity` to `@State lux`. The subscription interval is `1000000` ns (1 ms); raise it (e.g. `200000000` for 200 ms) to save power.
- Brightness is `round(lux / 1000 * 100)`. The callback clamps it to 10..100 but only logs it; the UI shows the unclamped value, which exceeds 100% above 1000 lux.
- Thresholds (50 and 500 lux) are duplicated in `getThemeColor()`, `getTextMessage()` and the text colors in `build()`; change them together.
- Setting the real screen brightness is not done; `@system.brightness.setValue()` is for system apps only.

## Before it runs

- A physical watch with an ambient light sensor; the emulator has no light sensor data.

## Build and run

1. Open the repository root in DevEco Studio 5.0.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Every `sensor.on` needs a matching `sensor.off`, and every `startBackgroundRunning` a `stopBackgroundRunning`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
