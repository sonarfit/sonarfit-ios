# SonarFit iOS SDK

Automatic rep counting from motion sensors — for iOS and Apple Watch apps. **On-device. Works offline. Your UI or ours.**

## What it does

Add automatic rep counting to any iOS or watchOS app. SonarFit detects and counts exercise reps from Apple Watch or AirPods Pro/Max motion sensors, in real time. Drop in our workout UI, or run it headless and feed the live rep count into your own screens.

- **Apple Watch** — squats, deadlifts, bench press, shoulder press, bicep curls, bent-over rows, lateral raises, front raises, chest flies
- **AirPods Pro/Max** — squats, deadlifts

## Rep data

On Apple Watch, every set comes back described rep by rep: how long the lowering and the lifting of each rep took, how far and how fast the wrist travelled, and how long the lifter paused. At the end of the workout you get every set of each exercise together, with each rep compared across the sets. It is plain JSON, made to be handed to a coach, human or AI, or read by your own rules.

```swift
// Pre-built UI or headless workout: after the workout
for exercise in result.exerciseData { coach.send(exercise.jsonString) }

// Headless on the Watch: after each set
try SonarFit.startRepDetection(exercise: .squat, goal: .fixed(5),
                               onRep: { count in … },
                               onSetData: { data in coach.send(data.jsonString) })
```

The format and every field are in the [integration guide](INTEGRATION.md#rep-data-what-the-lifter-did-in-each-rep-and-each-set). Requires SonarFit 3.0.0.

## On-device & offline

**Detection is 100% on-device.** Motion sensing and rep counting run locally on the watch/phone, and detection has **no network dependency** — it works in a basement gym with no signal.

**It works offline from the very first launch.** Your API key contains a signed licence the SDK verifies locally — there's no activation call to make. A brand-new install in airplane mode initialises and counts reps. When the device is next online, the licence renews silently in the background (valid 90 days between renewals, so an offline stretch never interrupts anyone).

### Usage summary for billing

For billing, the SDK sends a small usage summary after each workout: the exercise, its sets and reps, and the SDK version. It carries **no identifier of any kind** — no device ID, no user ID, no names, no accounts, no health data.

## Quick start — your own UI (headless)

No SonarFit UI. Create a workout, observe the live rep count, read the result.

```swift
import SonarFitKit

// Once, at launch — the key carries the offline licence.
SonarFitSDK.initialize(apiKey: "sk_live_…") { success, error in }

// Per exercise: your UI, our counting.
let workout = try SonarFit.createWorkout(
    config: WorkoutConfig(workoutType: .squat, sets: 1, reps: 10, deviceType: .watch)
)
workout.start()

// SwiftUI: observe the published rep count as it increments.
Text("\(workout.currentSetRepsCompleted) / \(workout.config.reps)")

// Or UIKit / any framework: conform to the delegate for rep + set-complete callbacks.
```

Pass a target `reps` and the SDK stops counting once it's hit — no post-set over-reporting. You drive everything else in your own flow.

On the watch, `SonarFit.startRepDetection` gives you the same counting as a rep stream inside your own Watch app — with a confidence for every rep, and the set ending by itself when the lifter is done (`onSetEnded`). See the [Integration Guide](INTEGRATION.md#headless-rep-detection-your-watch-ui-sonarfit-as-a-rep-stream).

## Quick start — pre-built UI

Prefer a ready-made workout screen? One modifier:

```swift
Button("Start Workout") { showWorkout = true }
.sonarFitWorkout(
    config: WorkoutConfig(workoutType: .squat, sets: 3, reps: 10, deviceType: .airpods),
    isPresented: $showWorkout
) { result in
    print("Workout completed!")
}
```

## Installation

Swift Package Manager:

1. Xcode → **File → Add Package Dependencies…**
2. URL: `https://github.com/sonarfit/sonarfit-ios`
3. **Up to Next Major** → **2.5.0**
4. Add **SonarFitKit**.

```swift
import SonarFitKit   // single import, all modules included
```

## Requirements

- **iOS 17.0+** / **watchOS 10.0+**, **Xcode 16.0+**, **Swift 5.9+**
- **Apple Watch or AirPods Pro/Max** for motion tracking (a physical device — motion isn't available in the Simulator)
- HealthKit + Background Modes capabilities ([checklist in the Integration Guide](INTEGRATION.md))

## Get started

- 👉 **[Integration Guide](INTEGRATION.md)** — full setup, headless + pre-built, watchOS companion
- 👉 **[Examples](Examples/)** — copy-paste SwiftUI and UIKit
- 📚 **[API Reference](https://sonarfit.github.io/sonarfit-ios/)**

## Support

- 📧 support@sonarfit.com
- 🐛 [GitHub Issues](https://github.com/sonarfit/sonarfit-ios/issues)

## License

© 2026 SonarFit. All rights reserved. Commercial SDK — [get a key](https://sonarfit.com).
