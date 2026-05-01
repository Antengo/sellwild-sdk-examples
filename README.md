# Sellwild SDK Examples

Sample apps demonstrating the [Sellwild SDK](https://sdk.sellwild.com) across all supported platforms. Each example shows banner ads, the marketplace widget, and native listing cards with server-side header bidding through Prebid Server.

## Platforms

| Platform | File | Install |
|----------|------|---------|
| **iOS (Swift)** | [`ios/SampleApp.swift`](ios/SampleApp.swift) | `pod 'SellwildSDK', '~> 1.0'` |
| **Android (Kotlin)** | [`android/SampleActivity.kt`](android/SampleActivity.kt) | `implementation("com.sellwild:sdk:1.0.0")` |
| **React Native** | [`react-native/App.tsx`](react-native/App.tsx) | `npm install @sellwild/react-native-sdk` |
| **Flutter** | [`flutter/main.dart`](flutter/main.dart) | `sellwild_sdk: ^1.0.0` |

## Getting Started

1. Pick your platform above and follow the "How to run" instructions at the top of each file.
2. Replace `YOUR_PARTNER_CODE` with the partner code provided by Sellwild.
3. Run the app.

Each example includes three integration patterns:

- **WebView Widget** — Full marketplace widget with ads and listings
- **Banner Ads** — Standalone 320x50 and 300x250 ad units
- **Native Listings** — Fetch listings via API and render with your own UI

## Configuration

All examples default to **Mode A** (Prebid.js client-side in the WebView). To enable server-side header bidding, uncomment the `prebidServer` config block in each file. See the [Prebid Server guide](https://sdk.sellwild.com/guide/prebid-server) for setup details.

## Documentation

- [Quick Start](https://sdk.sellwild.com/guide/quick-start)
- [iOS Guide](https://sdk.sellwild.com/guide/ios)
- [Android Guide](https://sdk.sellwild.com/guide/android)
- [React Native Guide](https://sdk.sellwild.com/guide/react-native)
- [Flutter Guide](https://sdk.sellwild.com/guide/flutter)
- [Architecture](https://sdk.sellwild.com/guide/architecture)
- [Configuration Reference](https://sdk.sellwild.com/guide/configuration)

## License

MIT
