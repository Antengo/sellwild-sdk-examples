# Sellwild SDK Examples

Runnable sample apps for the [Sellwild SDK](https://sdk.sellwild.com) across all
supported platforms. Each example shows the three integration patterns that
ship with the SDK as of **1.3.0**: native banner ads, the marketplace widget,
and native listing cards via the listings API.

## Platforms

| Platform | File | Install |
|----------|------|---------|
| **iOS (Swift)** | [`ios/SampleApp.swift`](ios/SampleApp.swift) | `pod 'SellwildSDK', '~> 1.3'` (Xcode 16+) |
| **Android (Kotlin)** | [`android/SampleActivity.kt`](android/SampleActivity.kt) | `implementation("com.sellwild:sdk:1.3.0")` (minSdk 23) |
| **React Native** | [`react-native/App.tsx`](react-native/App.tsx) | `npm install @sellwild/react-native-sdk@^1.3.0` |
| **Flutter** | [`flutter/main.dart`](flutter/main.dart) | `sellwild_sdk: ^1.3.0` |

## Getting Started

1. Pick your platform above and follow the "How to run" instructions at the top
   of each file.
2. Call `SellwildSDK.configure(partnerCode:slug:)` with the partner code and
   slug provided by Sellwild. Two strings = a fully built `SellwildConfig`,
   pulled live from the Sellwild CDN.
3. Add a Google Mobile Ads `APPLICATION_ID` to your app:
   - iOS: `GADApplicationIdentifier` in `Info.plist`
   - Android: `com.google.android.gms.ads.APPLICATION_ID` `<meta-data>` in
     `AndroidManifest.xml`
4. Run the app.

## Integration patterns

Each example demonstrates three surfaces:

- **Native banner ads** — `SellwildAdView` (iOS/Android), `SellwildBanner`
  (RN/Flutter). Runs a native Prebid Mobile auction and renders the winner
  into a native `AdManagerBannerView` / `AdManagerAdView`. **No WebView in
  the ad path.**
- **Marketplace widget** — `SellwildWidget`. Full marketplace listings + ads
  surface. This one still uses a WebView; that is intentional.
- **Native listings** — Fetch listings via `SellwildAPIClient` and render them
  with your own native UI (UIKit / SwiftUI / Compose / RecyclerView /
  Flutter widgets).

## Configuration

The first-class path is **remote config**. Two strings — partner code and
slug — and the SDK fetches a CDN-hosted JSON document at startup containing
identity controls, ad zones, refresh policy, and Prebid Server config:

```swift
let config = await SellwildSDK.configure(
  partnerCode: "weatherbug",
  slug: "weatherbug-weatherbug"
)
```

Static `SellwildConfig` is still supported as a fallback for environments
that can't make a network call before rendering ads. See the
[Configuration Reference](https://sdk.sellwild.com/guide/configuration) for
the full field list.

## Documentation

- [Quick Start](https://sdk.sellwild.com/guide/quick-start)
- [iOS Guide](https://sdk.sellwild.com/guide/ios)
- [Android Guide](https://sdk.sellwild.com/guide/android)
- [React Native Guide](https://sdk.sellwild.com/guide/react-native)
- [Flutter Guide](https://sdk.sellwild.com/guide/flutter)
- [Architecture](https://sdk.sellwild.com/guide/architecture)
- [Configuration Reference](https://sdk.sellwild.com/guide/configuration)
- [Prebid Server Setup](https://sdk.sellwild.com/guide/prebid-server)

## License

MIT
