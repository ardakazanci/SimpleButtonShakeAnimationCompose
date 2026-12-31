# Button Click Animations in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/SimpleButtonShakeAnimationCompose?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

Four animations that play when a button is tapped: scale, rotate, fade and shake.

<img src="docs/preview.webp" width="280" alt="Buttons that scale, rotate, fade and shake when tapped">

## How it works

- Each animation is one or more `Animatable.animateTo` calls in a coroutine.
- The shake moves the button through offsets that get smaller, from 25 dp down to 0.
- `AnimationType` picks which animation an `AnimatedButton` plays.

## Usage

```kotlin
AnimatedButton(
    text = "Pay",
    gradientColors = listOf(Color(0xFF6A11CB), Color(0xFF2575FC)),
    animationType = AnimationType.Shake,
)
```

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/example/shakeanimation/MainActivity.kt).

## License

[MIT](LICENSE)
