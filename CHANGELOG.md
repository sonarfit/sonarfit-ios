# Changelog

All notable changes to the SonarFit iOS SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.0] - 2026-12-29

- Stability improvements.

## [3.0.0] - 2026-12-24

### Added
- **Rep data.** On Apple Watch, every set is described rep by rep: how long the lowering and the lifting took, how far and how fast, and the pauses between. Each set has a summary, and each rep is compared across the sets of the workout. Plain JSON, ready to hand to a coach, human or AI.
  - Pre-built UI: `WorkoutResult.exerciseData`, and `SonarFit.observeRepData` as each set finishes.
  - Headless: `onSetData` on `startRepDetection`; `.setData` and `.workoutData` on `observeHeadlessDetection`.
  - React Native: `result.exerciseData`. Flutter: `WorkoutResult.exerciseData`, and `setData` / `workoutData` on `headlessEvents`.
- **Counting past the target.** Reps the lifter does beyond the target are counted and are in the result and the rep data.

## [2.9.0] - 2026-11-18

### Added
- **Lateral Raise** rep detection on Apple Watch — `WorkoutType.lateralRaise` (`"lateral_raise"`).
- **Front Raise** rep detection on Apple Watch — `WorkoutType.frontRaise` (`"front_raise"`).
- **Chest Fly** rep detection on Apple Watch — `WorkoutType.chestFly` (`"chest_fly"`).

All three are available everywhere the other watch exercises are: `startWorkout`, `startRepDetection`, React Native (`'lateral_raise'`, `'front_raise'`, `'chest_fly'`) and Flutter (`WorkoutType.lateralRaise`, `.frontRaise`, `.chestFly`).

## [2.8.0] - 2026-10-16

### Added
- **Bent-Over Row** rep detection on Apple Watch — `WorkoutType.row` (`"bent_over_row"`), available everywhere the other watch exercises are: `startWorkout`, `startRepDetection`, React Native (`'bent_over_row'`) and Flutter (`WorkoutType.bentOverRow`).

## [2.7.2] - 2026-10-09

- Stability improvements.

## [2.7.0] - 2026-10-02

### Added
- **A confidence for every rep.** `onRepEvent` on `startRepDetection` — each rep arrives with how sure SonarFit is, and a rep can be withdrawn as the set builds. The running count never goes down.
- **The set ends by itself.** `onSetEnded` — when the lifter has finished, SonarFit reports the confirmed count, every rep's confidence and the time of the last rep.
- **Setup isn't counted.** Start detection when your set screen appears; walking to the weights and lifting them into position aren't counted as reps.
- **`WorkoutType(name:)`** accepts any reasonable spelling.

## [2.6.0] - 2026-09-17

### Added
- **Headless rep detection on Apple Watch.** Keep your own watch screen and receive SonarFit as a rep stream: set started, live count, set ended.
- **Runs in your workout session or its own.** SonarFit can count inside your app's existing `HKWorkoutSession`, so heart rate, energy and the Fitness save stay yours, or it can manage the session itself.
- **Live set events on the phone.** `observeHeadlessDetection` on iOS and `headlessEvents` in the Flutter plugin mirror the watch's set on the phone.
- **Rep goals.** Start a set with a fixed target, a range, or open-ended — counting carries on until your app ends the set.
- **On-wrist count.** The watch shows and buzzes each rep the moment it completes.

## [2.5.2] - 2026-08-03

- Stability improvements.

## [2.5.1] - 2026-07-28

- Brings the React Native and Flutter packages in line with the 2.5.0 iOS release.

## [2.5.0] - 2026-07-28

### Added
- **Offline-first licensing.** The SDK initialises and runs fully offline — no network call at startup. Your API key carries a signed licence that's verified on-device, so a first launch with no connection (a gym, airplane mode) still works. It renews silently when a connection is available.

## [2.4.2] - 2026-07-19

- Improvements to rep counting on Apple Watch and AirPods.

## [2.4.0] - 2026-06-28

- Stability improvements.

## [2.3.0] - 2026-06-26

### Added
- Apple Watch rep detection for shoulder press, bicep curl, and deadlift.
- `WorkoutType` metadata: muscle groups, supported devices, and exercise-category filtering.
- On-watch set-review sheet (confirm, adjust reps, or discard a set) with an auto-skip timer.
- End-set-early during a workout, from the watch or the phone.
- Per-rep verdict callbacks (`onUserVerdictResolved`, `onAnyVerdictResolved`).
- After a workout the watch returns to the clock face, and wakes to the ready screen when the user comes back to the app.

## [2.2.0] - 2026-05-06

- Improvements to rep counting on AirPods and Apple Watch.

## [2.1.3] - 2026-03-22

- Packaging improvements.

## [2.1.2] - 2026-03-22

### Breaking Changes
- Rename SDK module from `SonarFit` to `SonarFitKit` — update all import statements.
- Rename rep and set properties on workout models for clarity — update any references to affected fields.
- Update logging API to support granular log levels — replace previous log configuration calls with the new `LogLevel` API.

### Added
- `WatchStatusManager` to monitor and respond to Apple Watch app state changes.
- `resendWatchConfig` method to re-push configuration to the Watch when connectivity is lost.
- Communicating-state UI indicator when the SDK is syncing with the Watch.
- Watch handshake to verify connection before workout operations.
- Device availability checks when starting or resuming a workout.
- Headphone status delegate to receive AirPods connectivity updates.
- `skipRestWithCountdown` method as a timed variant of `skipRest`.

## [2.1.1] - 2026-03-22

### Breaking Changes
- Rename SDK module from `SonarFit` to `SonarFitKit` — update all import statements.
- Rename rep and set properties on workout models for clarity — update any property references at call sites.
- Replace logging API with new granular log level system — update any custom logging configuration.

### Added
- AirPods rep counting via headphone motion sensors.
- `WatchStatusManager` for observing Apple Watch app status.
- Headphone status delegate for monitoring AirPods availability during workouts.
- Device availability checks before workout start and resume.
- `skipRestWithCountdown` method to skip rest periods with a countdown.
- `resendWatchConfig` method to re-sync configuration with the paired Watch.
- Watch handshake flow to confirm communication before a workout begins.
- Communicating-state UI to surface Watch connectivity status to users.
- New color theme options for SDK UI components.

## [2.1.0] - 2026-03-22

### Breaking Changes
- Rename SDK module from `SonarFit` to `SonarFitKit` — update all imports and references.
- Rename rep and set properties on workout models for clarity — update any code accessing these fields directly.

### Added
- `WatchStatusManager` to expose Apple Watch connection and app status.
- Device availability checks before starting or resuming a workout.
- `skipRestWithCountdown` API for skipping rest periods with a countdown.
- Headphone status delegate for monitoring AirPods connectivity state.
- `resendWatchConfig` method to re-sync configuration with the paired Watch.
- Granular log level system with updated logging API for filtering SDK output.
- Communicating-state indicator in UI during Watch data sync.

## [2.0.1] - 2025-11-23

### Added
- **Custom UI API**: Complete custom UI integration via `SonarFitWorkout` (SwiftUI ObservableObject) and `WorkoutEngine` (UIKit delegate pattern).
- `SonarFit.createWorkout()` and `SonarFit.createEngine()` factory methods for custom UI development.
- `DeviceStatusDelegate` protocol for real-time device status monitoring (AirPods connection/in-ear, Watch paired/installed/reachable).
- Device switching support — seamlessly switch between Watch and AirPods mid-workout.
- Push-based rest timer with automatic second-by-second updates via `didUpdateRestTime` delegate method.
- Device availability validation with specific error codes (1001: no devices available, 1002: Watch unavailable, 1003: AirPods unavailable).
- Auto-reset from completed state — start new workouts immediately after completion without manual reset.
- UIKit device switching pattern with `SonarFit.setupWatchHandlers()` for AirPods workouts.

### Breaking Changes
- Rest timer updates now delivered via `didUpdateRestTime(remaining:)` delegate method instead of polling `session.restTimeRemaining`.
- `WorkoutEngineDelegate` protocol now requires `@MainActor` context (or use default implementation).

### Migration from v1.1.x

#### Rest Timer (Breaking)
```swift
// OLD (v1.1.x) - polling pattern:
Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
    let remaining = engine.session.restTimeRemaining
    updateUI(remaining)
}

// NEW (v2.0.0) - push-based pattern:
func workoutEngine(_ engine: WorkoutEngine, didUpdateRestTime remaining: Int) {
    updateUI(remaining)  // Called automatically every second
}
```

#### Custom UI Development
To build custom UI, use the official Custom UI API:
- SwiftUI: Use `SonarFitWorkout` ObservableObject.
- UIKit: Use `WorkoutEngine` with `WorkoutEngineDelegate`.
- See `CUSTOM_UI_API.md` for the complete migration guide and examples.

## [1.1.1] - 2025-10-20

- Packaging improvements.

## [1.1.0] - 2025-10-20

### Added
- **Simplified installation.** The SDK installs via Swift Package Manager with no manual configuration: add the package dependency and you're done.
- A single `import SonarFitKit` gives access to the whole SDK.
- Surface-scoped theme colours.

### Requirements
- **Platforms**: iOS 17.0+, watchOS 10.0+
- **Xcode**: 16.0+
- **Swift**: 5.9+

### Migration from v1.0.x

#### Theme Changes (Breaking)
If you customize the theme, update your color configuration:

```swift
// OLD (v1.0.x):
SonarFitTheme.Colors(
    background: UIColor.systemBackground,
    primary: UIColor.systemBlue,
    textPrimary: UIColor.label,            // ❌ Removed
    textSecondary: UIColor.secondaryLabel, // ❌ Removed
    accent: UIColor.systemOrange,          // ❌ Renamed
    success: UIColor.systemGreen,          // ❌ Removed (unused)
    error: UIColor.systemRed               // ❌ Removed (unused)
)

// NEW (v1.1.0+):
SonarFitTheme.Colors(
    background: UIColor.systemBackground,
    primary: UIColor.systemBlue,
    textOnBackground: UIColor.label,             // ✅ Paired with background
    subtextOnBackground: UIColor.secondaryLabel, // ✅ Paired with background
    textOnPrimary: UIColor.white,                // ✅ New: text on primary buttons
    timerWarning: UIColor.systemOrange           // ✅ Renamed from 'accent'
)
```

**Default behavior**: if you don't customize themes, no changes are needed — defaults work automatically.

### Breaking Changes
- **Theme API**: color property names changed to a surface-scoped system (see Migration above).
- Removed unused `success` and `error` colors.
- Renamed `accent` to `timerWarning` for clarity.

## [1.0.2] - 2025-10-16

### Added
- Apple Watch targets are supported.

## [1.0.1] - 2025-10-16

- Documentation update.

## [1.0.0] - 2025-10-15

### Added
- Initial release of the SonarFit iOS SDK.
- Real-time workout tracking and rep detection.
- SwiftUI integration with workout UI.
- Support for multiple workout types: bench press, squat, and deadlift.
- Rest timer functionality with pause/resume.
- XCFramework distribution for easy integration.

### Requirements
- **Platform**: iOS 17.0+
- **Swift**: 5.9+
- **Distribution**: XCFramework via Swift Package Manager
