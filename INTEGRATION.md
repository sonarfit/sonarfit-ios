# SonarFit SDK Integration Guide

Complete guide to integrating the SonarFit SDK into your iOS and watchOS applications.

## On-device & offline

Rep detection runs **entirely on-device** — motion sensing and counting happen locally on
the watch/phone, and detection works **offline**: your API key carries a signed licence the
SDK verifies locally, so there's no activation call and a first launch with no connection
still initialises and counts reps.

For billing, the SDK sends a summary of each finished workout with no identifier of any kind
(no device ID, no user ID). See the [README](README.md#usage-summary-for-billing) for the breakdown.

## How long does it take?

**A basic iOS integration typically takes 30–60 minutes:** add the Swift package,
enable the required capabilities (motion permission, HealthKit, Background Modes — see
the checklist below), initialize the SDK with your API key, and drop in one workout view.
Add roughly **30 minutes** for an Apple Watch companion.

Budget extra time for **on-device testing**: motion tracking needs a physical device with
AirPods Pro/Max or an Apple Watch — it can't run in the Simulator. Requesting an API key
(at [sonarfit.com](https://sonarfit.com)) is a separate, one-time step and isn't counted
in the times above. The key works immediately, including offline — there's nothing to
activate over the network.

## Table of Contents
- [Installation](#installation)
- [Quick Start](#quick-start)
- [iOS Integration](#ios-integration)
- [watchOS Integration](#watchos-integration)
- [Configuration](#configuration)
- [Examples](#examples)

## Installation

### Swift Package Manager (Recommended)

**One-step installation:**

1. In Xcode, select **File → Add Package Dependencies...**
2. Enter the repository URL:
   ```
   https://github.com/sonarfit/sonarfit-ios
   ```
3. Select **Version** → **Up to Next Major** → **2.5.0**
4. Click **Add Package**
5. Select **SonarFitKit** from the product list
6. Click **Add Package**

**That's it!** The SDK and all its dependencies are automatically configured. No manual framework embedding required.

### Requirements

- **iOS 17.0+** / **watchOS 10.0+**
- **Xcode 16.0+**
- **Swift 5.9+**
- **AirPods Pro/Max** or **Apple Watch** (for motion tracking)
- **HealthKit capability** (required for workout session management)
- **Background Modes** (required for continuous tracking)

### Quick Setup Checklist

**iOS App:**
- ✅ Add NSMotionUsageDescription to Info.plist
- ✅ Enable HealthKit capability (with Background Delivery)
- ✅ Add Background Modes: fetch, processing
- ✅ Import SonarFitKit in your code

**watchOS App (if applicable):**
- ✅ Enable HealthKit capability (with Background Delivery)
- ✅ Add WKBackgroundModes: self-care, workout-processing
- ✅ Import SonarFitKit in your code

## Quick Start

### 1. Initialize the SDK

In your app's main file (e.g., `YourApp.swift`):

```swift
import SwiftUI
import SonarFitKit

@main
struct YourApp: App {

    init() {
        // The API key carries a signed offline licence — this verifies
        // locally, so init succeeds with no network, even on a first launch
        // in airplane mode. When online, the licence renews silently.
        SonarFitSDK.initialize(apiKey: "your_api_key_here") { success, error in
            if success {
                print("SonarFit SDK initialized")
            } else {
                print("Failed: \(error?.localizedDescription ?? "Unknown error")")
            }
        }

        let theme = SonarFitTheme(colors: SonarFitTheme.Colors(
            background: UIColor.systemBackground,
            primary: UIColor.systemBlue,
            textOnBackground: UIColor.label,
            subtextOnBackground: UIColor.secondaryLabel,
            textOnPrimary: UIColor.white,
            timerWarning: UIColor.systemOrange
        ))
        SonarFitSDK.configure(theme: theme, debugMode: true)
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

### 2. Configure iOS App Requirements

**A. Add Privacy Usage Description**

Add to your **Info.plist** or target settings:

```xml
<key>NSMotionUsageDescription</key>
<string>This app uses motion sensors to track your workout reps and provide real-time feedback</string>
```

**B. Enable HealthKit Capability**

1. Select your iOS app target
2. Go to **Signing & Capabilities**
3. Click **+ Capability**
4. Add **HealthKit**
5. Enable **Background Delivery** under HealthKit

**C. Add Background Modes**

In your **Info.plist**:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>fetch</string>
    <string>processing</string>
</array>
```

**D. Entitlements**

Your app should have these entitlements (automatically added when you enable HealthKit):

```xml
<key>com.apple.developer.healthkit</key>
<true/>
<key>com.apple.developer.healthkit.background-delivery</key>
<true/>
```

### 3. Configure watchOS App Requirements (If Using Watch)

**A. Enable HealthKit Capability**

1. Select your Watch app target
2. Go to **Signing & Capabilities**
3. Click **+ Capability**
4. Add **HealthKit**
5. Enable **Background Delivery** under HealthKit

**B. Add Watch Background Modes**

In your **Watch App Info.plist**:

```xml
<key>WKBackgroundModes</key>
<array>
    <string>self-care</string>
    <string>workout-processing</string>
</array>
```

**C. Watch Entitlements**

Your Watch app should have these entitlements (automatically added when you enable HealthKit):

```xml
<key>com.apple.developer.healthkit</key>
<true/>
<key>com.apple.developer.healthkit.background-delivery</key>
<true/>
```

**Note:** watchOS apps do NOT need NSMotionUsageDescription

## iOS Integration

### SwiftUI

Use the `.sonarFitWorkout()` modifier:

```swift
import SwiftUI
import SonarFitKit

struct WorkoutView: View {
    @State private var showWorkout = false

    var body: some View {
        VStack {
            Text("Ready to workout?")

            Button("Start Squats") {
                showWorkout = true
            }
            .buttonStyle(.borderedProminent)
        }
        .sonarFitWorkout(
            config: WorkoutConfig(
                workoutType: .squat,
                sets: 3,
                reps: 10,
                restTime: 60,
                deviceType: .airpods
            ),
            isPresented: $showWorkout,
            onCompletion: { result in
                guard let result = result else { return }
                print("Workout \(result.status)")
                print("Completed \(result.totalRepsCompleted)/\(result.totalTargetReps) reps")
            },
            onPermissionError: { error in
                print("Permission error: \(error.localizedDescription)")
            }
        )
    }
}
```

### UIKit

Use the static `startWorkout()` method:

```swift
import UIKit
import SonarFitKit

class WorkoutViewController: UIViewController {

    @IBAction func startWorkoutTapped(_ sender: UIButton) {
        let config = WorkoutConfig(
            workoutType: .squat,
            sets: 3,
            reps: 10,
            restTime: 60,
            deviceType: .airpods
        )

        SonarFit.startWorkout(
            config: config,
            from: self,
            onCompletion: { result in
                guard let result = result else { return }
                print("Workout completed!")
                print("Total reps: \(result.totalRepsCompleted)")
                print("Duration: \(result.totalDuration)s")
            },
            onPermissionError: { error in
                self.showAlert(title: "Error", message: error.localizedDescription)
            }
        )
    }
}
```

## watchOS Integration

### Simple Watch App

Your Watch app's `ContentView.swift`:

```swift
import SwiftUI
import SonarFitKit

@main
struct YourWatchApp: App {
    var body: some Scene {
        WindowGroup {
            SonarFitWatchMainView()
        }
    }
}

struct ContentView: View {
    var body: some View {
        SonarFitWatchMainView()
    }
}
```

**That's it!** The pre-built Watch UI handles everything:
- Exercise selection
- Set/rep configuration
- Real-time rep counting
- Rest timers
- Workout summary

#### When does the rest timer start?

In the pre-built UI, a set closes and the rest countdown starts **when the rep count reaches the
target you configured** (`reps` in `WorkoutConfig`), or when you call `endSetEarly()`. The timer
runs for `restTime` seconds, pushes a per-second update, and can be paused, resumed or skipped.

The pre-built UI always has a target, and the set closes there. If the lifter carries on, the
watch keeps counting for a few seconds after the set has closed: each extra rep buzzes, and the
set's count in `WorkoutResult` (`sets[i].repsCompleted`, `totalRepsCompleted`) and its rep data
are raised to what the lifter did. The rest timer is not restarted. After the last set of a
workout the result is handed to your app once the watch has closed that set (a few seconds
after the last rep, 12 at most), so it includes any extra reps. For a set with no target, use
headless detection (below) with `goal: .open`.

The SDK does **not** watch for the lifter standing still: there is no idle detection, and nothing
starts a rest period on its own. If you want rest to begin when someone stops lifting rather than
when they hit a number, call `endSetEarly()` from your own logic.

In headless mode there is no rest timer at all — see below.

## Running inside your own HKWorkoutSession (host-session mode)

If your **watch app already owns an `HKWorkoutSession`** (heart rate, active energy, saving to
Apple Fitness), SonarFit can run inside it. watchOS allows one active workout session per
process, so in this mode SonarFit never creates, pauses or ends any session, writes nothing to
HealthKit, and does not use session mirroring. Your session supplies the background wake lock;
SonarFit talks to the phone over WatchConnectivity.

**Watch target** — once at launch, before `enableSonarFitWorkouts()`:

```swift
SonarFit.configureWatchSession(.hostProvided(current: { MyWorkoutManager.shared.session }))
```

That is all. SonarFit listens to your session's state changes itself (since 2.7.2): it sits in
front of your session's delegate and passes every callback to your delegate first and unchanged.
You do not need to forward anything. (`SonarFit.hostWorkoutSession(_:didChangeTo:from:)` still
exists for apps that already call it; it is ignored for a session SonarFit observes.)

**iOS target** — declare the same ownership at init:

```swift
SonarFitSDK.initialize(apiKey: "sk_live_...", watchSessionOwnership: .hostProvided) { ok, error in }
```

Rules in this mode:
- Your session must be **running** when the user starts a SonarFit set. Otherwise Start is
  refused with `SonarFitWatchSessionError.hostSessionNotRunning` (published on the watch as
  `WatchWorkoutSessionManager.shared.lastStartError`, logged on the phone as a watch error).
- Workouts start **on the watch**. `SonarFit.launchWatchApp(config:)` /
  `launchWatchAndStart()` throw `WatchLaunchError.unsupportedInHostSessionMode`.
- Configure **both** targets; the phone logs a warning at the start handshake if they differ.
- Leave the mode at its default (`.sdkOwned`) if SonarFit should manage the session itself.

### Headless rep detection (your Watch UI, SonarFit as a rep stream)

If your Watch app owns the whole workout flow — sets, rest timers, its own screens — use headless
detection instead of `enableSonarFitWorkouts()`. SonarFit shows no UI and keeps no rest state:
there is no rest timer, and your app runs the rest. It counts reps between your start and your
stop — or, if you ask it to, until it sees the set end. It runs inside a workout session: your
own (host-session mode, above) or one SonarFit opens for you (see "If your Watch app does not own
a workout session" below).

Start detection when your set screen appears: the walk to the weights, picking them up and the
lift into the start position are not counted.

```swift
// Watch target, per set
let detection = try SonarFit.startRepDetection(
    exercise: .bicepCurl,          // SonarFit.supportedWatchExercises; others throw .unsupportedExercise
    targetReps: 10,                // required: the set's target from your UI
    onRep: { count in viewModel.reps = count },          // running count, main queue
    onTargetReached: { viewModel.completeSet() }         // optional: end the set at the target (your code calls detection.stop())
)

let result = detection.stop()      // when you decide the set is done
result.reps                        // the set's rep count — a rep in flight at the tap is included,
                                   // nothing after the tap ever is
detection.cancel()                 // or discard the set entirely
```

**Targets: reaching one, going past it, having none.**

| The set has… | What SonarFit does |
|---|---|
| A target (`targetReps: 10`, the same as `goal: .fixed(10)`) | Counts every rep. `onTargetReached` fires once, at 10. |
| …and you end the set there (as in the example above) | `result.reps` is 10. Nothing after your `stop()` is counted. |
| …and you leave the set open | The count carries on: 11, 12, … each through `onRep`. `result.reps` is what the lifter did. The set ends when you call `stop()`, or by itself if you pass `onSetEnded` (below). |
| A range (`goal: .range(lo: 8, hi: 12)`) | `onTargetReached` fires once, at 8. The count carries on, past 12 too if the lifter does. |
| No target (`goal: .open`) | Counts until you call `stop()`, or until the set ends by itself if you pass `onSetEnded`. `onTargetReached` never fires. |

The target is what the lifter is aiming for. It never adds a rep that was not done, and it never
changes which movements are counted.

One detection at a time: starting another before `stop()` or `cancel()` throws
`detectionAlreadyActive`. Supported exercises: squat, deadlift, bench press, shoulder press,
bicep curl, bent-over row, lateral raise, front raise and chest fly
(`SonarFit.supportedWatchExercises` lists them at run time).

**Goals instead of a bare number.** If your programme uses a rep range, or the set has no
target, pass a goal:

```swift
try SonarFit.startRepDetection(exercise: .squat, goal: .range(lo: 8, hi: 12), onRep: { … })
try SonarFit.startRepDetection(exercise: .squat, goal: .open, onRep: { … })   // count until stop()
```

`.fixed(n)` is identical to `targetReps: n`. With a range, `onTargetReached` fires at the low
end and the count keeps climbing. `.open` counts until you stop, or until the set ends by itself
if you pass `onSetEnded` (below). The goal tells SonarFit what the lifter is aiming for; it never
changes which reps are counted, and it is never a ceiling.

**A confidence for every rep, and the set ending by itself.** Two optional closures on the same
call, for apps that count from their own screen:

```swift
let detection = try SonarFit.startRepDetection(
    exercise: .shoulderPress, goal: .open,
    onRep: { count in viewModel.reps = count },
    onRepEvent: { event in
        // event.kind: .counted, .updated, .withdrawn, .restored
        // event.at: the rep's time, seconds after the set started
        // event.confidence: 0–1, how sure SonarFit is this was a rep of this set
        // event.standing: reps counted and not withdrawn
    },
    onSetEnded: { result in
        viewModel.finishSet(reps: result.reps, lastRepAt: result.lastRepAt)
    }
)
```

- `onRepEvent` streams each rep with a confidence. The first rep of a set is provisional — a
  lift into position can look like one — and its confidence rises when the next reps match it or
  falls when they don't; a rep the set no longer believes is withdrawn (and restored if that
  changes). The running count from `onRep` never goes down; this stream tells you which of those
  reps SonarFit still believes, and how strongly. Choose your own threshold.
- `onSetEnded` fires when the lifter has finished: their rhythm has run out, the wrist has left
  the set for good (rack, lap, walking away) or the weights have gone down — typically 5–10 s
  after the last rep. The set is stopped when it fires; `stop()` afterwards returns the same
  result. Without it, a set ends only on `stop()`.

`SonarFitSetResult` carries the confirmed count (`reps` — a final pass over the whole set, which
can differ from the running count), `endReason` (`.stopped`, `.rhythm`, `.posture`,
`.weightsDown`), `lastRepAt` (seconds after `startedAt` — where a rest timer should start) and
`repRecords` (every counted rep with its final confidence).

### Rep data: what the lifter did in each rep and each set

After every set SonarFit describes the set rep by rep: how long the lowering and the lifting of
each rep took, how far the wrist travelled, how fast, where in the movement the top speed came,
and how long the lifter paused at the turn and between reps. At the end of the workout you get
every set of each exercise together, with each rep number compared across the sets. It is plain
JSON (schema `sonarfit.exercise/4`), made to be handed to a coach, human or AI, or read by your
own rules. Every number is a measurement of what the lifter did; SonarFit does not judge it.
Apple Watch only. Requires SonarFit 3.0.0.

**On the Watch (headless).** One more optional closure on `startRepDetection`:

```swift
let detection = try SonarFit.startRepDetection(
    exercise: .squat, goal: .fixed(5),
    onRep: { count in viewModel.reps = count },
    onSetData: { data in
        // data.exercise, data.setIndex (1-based in the workout)
        // data.jsonString / data.json / data.dictionary: this set's block
        coach.send(data.jsonString)
    }
)
```

`stop()` still returns the count straight away. `onSetData` follows about two seconds later (main
queue, once per set): SonarFit keeps listening for a moment after your `stop()` so the last rep
is described to its end. A set that SonarFit ended itself (`onSetEnded`) has its data at once. A
cancelled set has none.

**On the phone.** The same data arrives after each set, with the exercise so far, and once more
when the workout ends:

```swift
SonarFit.observeHeadlessDetection { event in
    switch event {
    case .setData(let set, let exercise):   // this set, and every set of that exercise so far
        coach.send(exercise.jsonString)
    case .workoutData(let exercises):       // one per exercise, in the order first performed
        save(exercises)
    default: break
    }
}
```

With SonarFit's own workout screen, `WorkoutResult.exerciseData` holds every set of the
workout, and `SonarFit.observeRepData { set, exercises in … }` delivers each set as its data is
ready. The result is handed over once the watch has closed the last set, a few seconds after
the last rep (12 at most).

**One set.**

```json
{
  "setNumber": 1,
  "firstPhase": "eccentric",
  "repCount": 5,
  "restBeforeSeconds": null,
  "movingSeconds": 8.9,
  "pausedSeconds": 4.3,
  "summary": {
    "concentric": {
      "durationSeconds": { "firstRepValue": 0.98, "lastRepValue": 0.84, "meanAcrossReps": 0.91 },
      "averageSpeedMps": { "firstRepValue": 0.60, "lastRepValue": 0.75, "meanAcrossReps": 0.67,
                           "fastestRep": { "repNumber": 5, "value": 0.75 },
                           "slowestRep": { "repNumber": 1, "value": 0.60 } }
    }
  },
  "reps": [
    {
      "repNumber": 1,
      "startSecondsIntoSet": 0.0,
      "eccentric":  { "durationSeconds": 1.16, "distanceMetres": 0.62, "averageSpeedMps": 0.53,
                      "peakSpeedMps": 1.13, "peakSpeedTimeFraction": 0.63 },
      "pauseAtTurnSeconds": 0.08,
      "concentric": { "durationSeconds": 0.98, "distanceMetres": 0.59, "averageSpeedMps": 0.60,
                      "peakSpeedMps": 0.93, "peakSpeedTimeFraction": 0.38 },
      "pauseAfterRepSeconds": 1.18
    }
  ]
}
```

(`summary` is shortened here: it carries every measurement of both halves and the two pauses.)

| Field | Meaning |
|---|---|
| `eccentric` / `concentric` | The two halves of a rep: the weight coming back under control, and the lifter working against it. `firstPhase` says which comes first for the exercise (a squat lowers first, a deadlift lifts first). |
| `durationSeconds` | How long the half took. |
| `distanceMetres` | How far the wrist travelled, vertically. |
| `averageSpeedMps`, `peakSpeedMps` | Distance over duration, and the highest speed reached. |
| `peakSpeedTimeFraction` | When the top speed came: 0 is the start of the half, 1 its end. |
| `angularTravelDegrees` | The angle the forearm swept (bicep curl, lateral raise, front raise, chest fly). Chest fly reports the arc only: `averageSpeedDegreesPerSecond` and `peakSpeedDegreesPerSecond` in place of the metre fields. |
| `pauseAtTurnSeconds`, `pauseAfterRepSeconds` | The pause between the two halves, and before the next rep. The last rep of a set has no pause after it. |
| `startSecondsIntoSet` | When the rep began, counted from the start of the set's first rep. |
| `restBeforeSeconds` | From the previous set's last rep to this set's first; `null` for the first set. |
| `cutShort` | `true`, and present only then, on a half the recording did not see finish (the set was stopped while the wrist was still moving). Its numbers are "at least"; it is left out of the set's summary and listed in `cutShortRepNumbers`. |

The exercise block wraps the sets: `{ "schema": "sonarfit.exercise/4", "exercise": "squat",
"sets": [ … ], "repsAcrossSets": [ … ] }`. `repsAcrossSets` lists each rep number once, with every
measurement keyed by set (`"set1": 0.98, "set2": 0.88, …`), so "rep 5 of set 4 against rep 5 of
set 1" is one lookup.

Reps the lifter does past the target are in the data like any other rep.

**If your Watch app does not own a workout session.** Leave the session mode at its default and
bracket your sets with a headless workout. SonarFit starts its own `HKWorkoutSession` (the
background wake lock, heart rate, and the Fitness save) and one bracket is one workout:

```swift
try SonarFit.startHeadlessWorkout()                          // once, when the user begins
let set = try SonarFit.startRepDetection(exercise: .squat, goal: .fixed(10), onRep: { … })
… set.stop() … more sets …
try SonarFit.endHeadlessWorkout(save: true)                  // once, when the user finishes (false = discard)
```

`startRepDetection` throws `headlessWorkoutNotStarted` outside a bracket in this mode, and the
two bracket calls throw `wrongSessionMode` in host-session mode, where your own running session
is the bracket.

Optionally, on iOS, observe the same stream for your phone UI:

```swift
SonarFit.observeHeadlessDetection { event in
    switch event {
    case .setStarted(let exercise, let targetReps, _): …
    case .rep(let count, _):                            …
    case .repEvent(let e):                              … // e.kind, e.at, e.confidence, e.standing
    case .setEnded(let result, _):                      … // result.reps, .endReason, .lastRepAt, .repRecords
    case .setData(let set, let exercise):               … // rep data: see "Rep data" above
    case .workoutData(let exercises):                   …
    default: break
    }
}
```

**If your app already uses WatchConnectivity.** Nothing to do. If your app has set
`WCSession.default.delegate` on either device, SonarFit joins that session rather than taking it
over: your delegate stays yours, every message your app sends or receives arrives exactly as
before, and SonarFit's own traffic never reaches your code. Apps without their own
WatchConnectivity are unaffected.

### Native Watch app with a Flutter (or React Native) phone app

Headless watch detection lives entirely in the native Watch target, which links this Swift
package (`SonarFitKit`, watchOS 10+) and uses either path above. The phone app, whatever it is
written in, only has to initialise the SDK with the same key so licensing and usage metering
work: Flutter `SonarFit.initialize(apiKey)` from the `sonarfit_flutter` plugin (2.6.0+), which
also exposes `SonarFit.headlessEvents` if the phone UI should mirror the sets live.

Checklist for this shape:

**Watch target (Swift)**
1. Add this package to the Watch target and `import SonarFitKit`.
2. `SonarFitSDK.initialize(apiKey:)` at launch, with the same key as the phone.
3. Pick the session mode once: `SonarFit.configureWatchSession(.hostProvided(current: { yourSession }))`
   if your app owns the `HKWorkoutSession`; nothing to configure if SonarFit should own it.
4. Per set: `SonarFit.startHeadlessWorkout()` (SonarFit-owned only), then
   `SonarFit.startRepDetection(exercise:goal:onRep:onTargetReached:onRepEvent:onSetEnded:)`; on
   finish, `stop()` on the returned handle (or let `onSetEnded` end it), then
   `SonarFit.endHeadlessWorkout(save:)` (SonarFit-owned only).
5. The watch shows and buzzes its own count as each rep completes.

**Phone app (Flutter)**
1. `SonarFit.initialize(apiKey)` from `sonarfit_flutter` at launch. That is all the phone must
   do: licensing, usage metering and the upload of each set's recording happen inside the SDK.
2. Optionally listen to `SonarFit.headlessEvents` to mirror set started, live count and set ended.

## Configuration

### Workout Types

```swift
// AirPods Pro/Max or Apple Watch:
WorkoutType.squat
WorkoutType.deadlift

// Apple Watch only:
WorkoutType.benchpress
WorkoutType.shoulderPress
WorkoutType.bicepCurl
WorkoutType.row              // bent-over row
WorkoutType.lateralRaise
WorkoutType.frontRaise
WorkoutType.chestFly
```

### Device Types

```swift
DeviceType.airpods  // AirPods Pro/Max
DeviceType.watch    // Apple Watch
```

### Workout Configuration

```swift
let config = WorkoutConfig(
    workoutType: .squat,         // Exercise type
    sets: 3,                     // Number of sets
    reps: 10,                    // Target reps per set
    restTime: 60,                // Rest between sets (seconds)
    countdownDuration: 3,        // Countdown before each set
    autoReLift: true,            // Auto-start next set
    deviceType: .airpods         // Motion tracking device
)
```

### Theme Customization

```swift
let theme = SonarFitTheme(colors: SonarFitTheme.Colors(
    background: UIColor.systemBackground,
    primary: UIColor.systemIndigo,
    textOnBackground: UIColor.label,
    subtextOnBackground: UIColor.secondaryLabel,
    textOnPrimary: UIColor.white,
    timerWarning: UIColor.systemPink
))

SonarFitSDK.configure(theme: theme, debugMode: false)
```

## Examples

### Example 1: Multiple Workouts

```swift
struct WorkoutListView: View {
    @State private var selectedWorkout: WorkoutType?
    @State private var showWorkout = false

    let workouts: [(WorkoutType, String)] = [
        (.squat, "Squats"),
        (.deadlift, "Deadlifts"),
        // Apple Watch only:
        (.benchpress, "Bench Press"),
        (.shoulderPress, "Shoulder Press"),
        (.bicepCurl, "Bicep Curls"),
        (.row, "Bent-Over Rows")
    ]

    var body: some View {
        List(workouts, id: \.0) { workout in
            Button(action: {
                selectedWorkout = workout.0
                showWorkout = true
            }) {
                Text(workout.1)
            }
        }
        .sonarFitWorkout(
            config: WorkoutConfig(
                workoutType: selectedWorkout ?? .squat,
                sets: 3,
                reps: 10,
                deviceType: .airpods
            ),
            isPresented: $showWorkout,
            onCompletion: { result in
                guard let result = result else { return }
                print("Completed: \(result.totalRepsCompleted) reps")
            }
        )
    }
}
```

### Example 2: Custom Rest Times

```swift
let beginnerConfig = WorkoutConfig(
    workoutType: .squat,
    sets: 3,
    reps: 8,
    restTime: 90,
    deviceType: .airpods
)

let advancedConfig = WorkoutConfig(
    workoutType: .squat,
    sets: 5,
    reps: 12,
    restTime: 45,
    deviceType: .airpods
)
```

### Example 3: Result Handling

```swift
.sonarFitWorkout(
    config: config,
    isPresented: $showWorkout,
    onCompletion: { result in
        guard let result = result else { return }

        switch result.status {
        case .completed:
            print("Perfect! All sets completed")
            print("Total reps: \(result.totalRepsCompleted)")
            print("Duration: \(result.totalDuration)s")

        case .stoppedEarly:
            let percentage = result.completionPercentage * 100
            print("Good effort! \(Int(percentage))% complete")
        }

        for (index, set) in result.sets.enumerated() {
            print("Set \(index + 1): \(set.repsCompleted) reps")
        }
    }
)
```

### Example 4: Apple Watch Workouts

```swift
struct WatchWorkoutView: View {
    @State private var showWorkout = false

    var body: some View {
        Button("Start Watch Workout") {
            showWorkout = true
        }
        .sonarFitWorkout(
            config: WorkoutConfig(
                workoutType: .squat,
                sets: 3,
                reps: 10,
                restTime: 60,
                deviceType: .watch
            ),
            isPresented: $showWorkout,
            onCompletion: { result in
                guard let result = result else { return }
                print("Watch workout completed")
            }
        )
    }
}
```

## Troubleshooting

### "No such module 'SonarFitKit'"

Make sure you've added the package dependency and selected **SonarFitKit** from the product list.

### Motion Tracking Not Working

1. **Verify iOS requirements:**
   - NSMotionUsageDescription added to Info.plist
   - HealthKit capability enabled with Background Delivery
   - Background Modes (fetch, processing) added to Info.plist
2. **Verify watchOS requirements (if using Watch):**
   - HealthKit capability enabled with Background Delivery
   - WKBackgroundModes (self-care, workout-processing) added to Watch App Info.plist
3. Check that AirPods Pro/Max or Apple Watch are connected
4. Verify correct `deviceType` in WorkoutConfig
5. Enable debug mode to see sensor status:
   ```swift
   SonarFitSDK.configure(theme: theme, debugMode: true)
   ```

### Build Errors After Update

1. **Clean build folder**: Product → Clean Build Folder (Cmd+Shift+K)
2. **Reset package cache**: File → Packages → Reset Package Caches
3. **Update packages**: File → Packages → Update to Latest Package Versions

### Package Resolution Issues

If SPM can't resolve the package:

1. Check your internet connection
2. Verify the repository URL is correct
3. Try removing and re-adding the package
4. Check Xcode's account settings for GitHub access

## Migration from v1.0.x

If you're upgrading from v1.0.x:

### What Changed

- **Installation**: Now uses Swift Package Manager for simplified setup
- **Import statement**: Still `import SonarFitKit` (no change for clients!)
- **API**: Fully backward compatible - no code changes needed

### How to Upgrade

1. Update package version to `2.5.0` in Xcode
2. Clean build folder
3. Rebuild project

That's it! Your existing code continues to work without any changes.

## Support

- **Email**: support@sonarfit.com
- **Issues**: [GitHub Issues](https://github.com/sonarfit/sonarfit-ios/issues)
- **API Reference**: [Documentation](https://sonarfit.github.io/sonarfit-ios/)

## What's Next?

- Check out the [Examples](Examples/) folder for complete sample apps
- Read the [CHANGELOG](CHANGELOG.md) for latest updates
- Join our community for tips and support

---

© 2026 SonarFit. All rights reserved.
