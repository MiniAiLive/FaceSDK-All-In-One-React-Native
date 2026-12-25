# MiniAiLive Face Attributes SDK — Flutter

A cross-platform Flutter application integrating the MiniAiLive Face SDK for facial attribute analysis. It provides a unified Dart interface and native Android SDK integration.

## Features

- Age estimation and gender recognition
- Facial emotion recognition
- Face mask and facial occlusion detection
- Eye openness detection
- Head pose estimation
- 68-point facial landmark detection
- License status and device code settings

## Technology Stack

| Component | Details |
|---|---|
| Framework | Flutter / Dart |
| Android | Kotlin / Android AAR |
| iOS | Flutter, iOS 13+ |
| Android package ID | `com.miniai.face.attributes` |
| SDK bridge | Native platform integration |

## Project Structure

```text
.
├── android/
│   └── app/
│       ├── libs/                       # Android SDK AAR
│       └── src/main/kotlin/com/miniai/recognition/test/
│           ├── FaceBridge.kt           # Native SDK bridge
│           └── BuiltInLicense.kt      # License configuration
├── ios/
│   └── Runner/
│       └── AppDelegate.swift
├── lib/
│   └── product.dart                   # Product features and UI settings
├── assets/
│   ├── images/
│   └── icons/
└── pubspec.yaml
```

## Getting Started

### Prerequisites

- Flutter SDK and Dart
- Android Studio or another Flutter-compatible IDE
- Android SDK for Android builds
- macOS and Xcode for iOS builds
- A valid MiniAiLive SDK license

### Installation

Clone this repository:

```bash
git clone <repository-url>
cd <repository-directory>
```

Install dependencies:

```bash
flutter pub get
```

Connect an Android device or start an emulator, then run:

```bash
flutter run
```

## Android Integration

The Android face engine is provided as an AAR library in:

```text
android/app/libs/
```

The native bridge is implemented in:

```text
android/app/src/main/kotlin/com/miniai/recognition/test/FaceBridge.kt
```

### Build a Release APK

```bash
flutter build apk --release
```

The generated APK is available at:

```text
build/app/outputs/flutter-apk/app-release.apk
```

The existing configuration signs the APK with a local debug key for direct installation. Before distributing a production build, configure your own release signing key.

To generate an Android App Bundle for Google Play:

```bash
flutter build appbundle --release
```

## iOS Support

The `ios/` directory contains a Flutter iOS project configured for iOS 13 and later.

**Important:** The current face engine is an Android AAR and is not available on iOS. The iOS application can run its interface, camera and gallery, but face analysis requires integration of the MiniAiLive iOS SDK into `ios/Runner/AppDelegate.swift`.

To build the iOS application on a Mac:

```bash
flutter build ipa
```

Alternatively:

1. Open `ios/Runner.xcworkspace` in Xcode.
2. Configure your Apple Developer Team under **Signing & Capabilities**.
3. Connect an iPhone or configure a distribution target.
4. Select **Product → Archive**.

The existing iOS bundle identifier is `com.miniai.recognition.test`.

## License Configuration

The Android license is configured in:

```text
android/app/src/main/kotlin/com/miniai/recognition/test/BuiltInLicense.kt
```

The MAI1 license key must be issued for the application's package ID:

```text
com.miniai.face.attributes
```

If your license is registered for a different application ID, request a matching key or update `applicationId` in:

```text
android/app/build.gradle.kts
```

**Security recommendation:** Avoid committing production license keys to a public repository. Use an appropriate secure configuration and distribution process.

## Customization and Branding

| Element | File | Specifications |
|---|---|---|
| Header logo | `assets/images/logo.png` | 512 × 512, transparent |
| Hero image | `assets/images/hero.png` | 1080 × 624 |
| Card icons | `assets/icons/*.png` | 96 × 96, transparent |
| App icon | `android/app/src/main/res/mipmap-*` | Android launcher icons |
| Colors, text and sizes | `lib/product.dart` | Flutter UI configuration |

Available card icons include:

- `people.png`
- `identify.png`
- `liveness.png`
- `attribute.png`
- `settings.png`
- `scan.png`

## Production Checklist

- [ ] Configure a valid SDK license for the application ID.
- [ ] Configure production Android release signing.
- [ ] Replace branding assets with your own.
- [ ] Verify facial attribute detection on supported Android devices.
- [ ] Integrate the native iOS SDK before enabling iOS face analysis.
- [ ] Review license-key handling before publishing the source code.
- [ ] Validate privacy disclosures and permissions before store distribution.

## License

This repository integrates the MiniAiLive SDK. SDK licensing and application source-code licensing should be reviewed separately before redistribution.

