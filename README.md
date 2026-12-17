# amvi

Android MVI components by KODE: a `ViewModel` that turns view intents into a view state through a
[unicorn](https://github.com/appKODE/unicorn) state machine, and a Compose `MviComponent` that attaches a view to it.

## Modules

- `amvi-viewmodel`: `ViewModel<VS, VI>`, `ViewIntents`, and the intent factories `UiIntentFactory0` / `UiIntentFactory1`.
  Kotlin Multiplatform: `jvm`, `android`, `iosArm64`, `iosSimulatorArm64`, `iosX64`.
- `amvi-component-compose`: the `MviComponent` composable and `rememberViewIntents`. It depends on `amvi-viewmodel` and on
  the Compose runtime only.

## Installation

Published to Maven Central, group `ru.kode`.

```kotlin
dependencies {
  implementation("ru.kode:amvi-viewmodel:0.10.0")
  implementation("ru.kode:amvi-component-compose:0.10.0") // optional, for Compose
}
```

`amvi-viewmodel` exposes `ru.kode:unicorn2` as an `api` dependency, so `Machine` and `machine { }` are available without
adding it. Minimum JVM version is 11, Android `minSdk` is 21.

## Usage

Declare the intents the view can send, extending `ViewIntents`:

```kotlin
class CounterIntents : ViewIntents() {
  val add = intent<Int>(name = "add") // UiIntentFactory1<Int>
  val reset = intent(name = "reset") // UiIntentFactory0
}
```

Describe state transitions in a `ViewModel`. `intent(...)` turns an intent factory into a `Flow` of its payloads:

```kotlin
class CounterViewModel : ViewModel<Int, CounterIntents>() {
  override fun buildMachine(): Machine<Int> = machine {
    initial = 0 to { /* no initial action */ }

    onEach(intent(CounterIntents::add)) {
      transitionTo { state, payload -> state + payload }
    }
    onEach(intent(CounterIntents::reset)) {
      transitionTo { _, _ -> 0 }
    }
  }
}
```

Render the state with `MviComponent`. It calls `attach(intents)` when it enters the composition and `detach()` when it
leaves; the intents are plain functions the UI calls:

```kotlin
@Composable
fun CounterScreen(viewModel: CounterViewModel) {
  val intents = rememberViewIntents { CounterIntents() }
  MviComponent(viewModel, intents) { state, intents ->
    Column {
      Text("Count: $state")
      Button(onClick = { intents.add(1) }) { Text("+1") }
      Button(onClick = intents.reset) { Text("Reset") }
    }
  }
}
```

The lifecycle of a view model is `attach` / `detach` (view comes and goes) and `destroy` (cancels `viewModelScope`).
`preAttach`, `postAttach`, `preDetach`, `postDetach`, `preDestroy` and `postDestroy` can be overridden as hooks. The
first `attach` starts the machine; later attaches only rebind intents.

On JVM and Android there is also a reified `rememberViewIntents<CounterIntents>()` that creates the intents through a
no-arg constructor.

## Releasing

The change list is in [CHANGELOG.md](CHANGELOG.md). The general release procedure for KODE libraries is in the shared
guide: [releasing.md](https://git.appkode.ru/mobile-android/infra/android-infra/-/blob/main/docs/releasing.md).

amvi specifics:

1. Bump `versionName` in `gradle.properties` and add a `## X.Y.Z - YYYY-MM-DD` section to `CHANGELOG.md`.
2. Merge to `master`, then push the tag `vX.Y.Z`.
3. The `Release Libraries` workflow (`.github/workflows/release.yml`) runs on macOS (the iOS targets need it) in the
   `release` environment. It runs `jvmTest` of both modules, checks that the tag matches `versionName`, then runs
   `publishAndReleaseToMavenCentral` for both modules.
4. The `gh-release` job creates the GitHub Release from the CHANGELOG section.

## License

[MIT](LICENSE), Copyright (c) 2022 KODE LLC.
