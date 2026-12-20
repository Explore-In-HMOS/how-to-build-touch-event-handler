# How To Build Touch Event Handler

HarmonyOS smart watch codelab built as a touch calibration sandbox on one scrollable page: a circular playground with a crosshair and a blue target that moves to a random position after every tap, a HUD with the last touch event and an accuracy percentage, touch and success counters, and four switches that turn click, touch, hover (simulated from touch down/up) and press-feedback handling on or off. Target positions come from the Crypto Architecture Kit random generator. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/Index`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`onTouch`, `TouchType`, `hitTestBehavior`), Crypto Architecture Kit (`cryptoFramework.createRandom`) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Tested on | Huawei Watch 4 and Watch 5 series (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Page state, playground, HUD, metrics, feature switches, `handleTargetClick`, `generateNextTarget` |
| `entry/src/main/ets/components/CalibrationTarget.ets` | Target circle: `onTouch` Down/Move/Up/Cancel, press and hover visuals, calls `onTargetClick` on Up |
| `entry/src/main/ets/components/MetricsCard.ets` | Counter card |
| `entry/src/main/ets/common/utils/PrecisionUtils.ets` | Distance and accuracy (0 at 140 vp or more) |
| `entry/src/main/ets/common/utils/RandomUtils.ets` | Async and sync random ints/bytes via `cryptoFramework`, with fallback |
| `entry/src/main/ets/components/EventStatusPanel.ets`, `common/models/`, `common/constants/AppConstants.ets` | Present but not imported anywhere |

## How it works

- The click is not an `onClick`: `CalibrationTarget` fires `onTargetClick(x, y)` from `TouchType.Up`, so the click switch only gates that callback.
- A tap counts as successful when accuracy is above 70%. Positions stay inside `SAFE_PADDING` (36) of the 220 vp playground; the target is 48 vp.
- Accuracy compares the target's `position` (top-left, local to the playground) with the touch's `windowX`/`windowY` (window coordinates), so the score is not a true offset from the target center. Fix both to the same space before relying on it.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (API 21 SDK); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
