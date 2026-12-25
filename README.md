# MiniAiLive Face SDK — React Native

A cross-platform React Native application integrating the MiniAiLive Face SDK through React Native's New Architecture and Turbo Native Modules.

The application provides an integrated interface for face enrollment, recognition, liveness detection and facial attribute analysis, with native Android SDK support and an iOS-ready application.

## Quick start

- [ ] Download the [Latest Full Code SDK (recommended)](https://drive.google.com/file/d/1FpK2SqAYVtR1jB853rHr_GwKARtYnpId/view?usp=sharing).
- [ ] Download the [Latest APK (recommended)](https://drive.google.com/file/d/1HxHGURBHaBuZTRYOYpdBfQOzyESkokZd/view?usp=drive_link).

## Overview

| Component | Details |
|---|---|
| Framework | React Native 0.89 |
| Architecture | React Native New Architecture |
| Native integration | Turbo Native Module |
| Android package ID | `com.miniai.recognition.test` |
| iOS bundle ID | `com.miniai.recognition.test` |
| Node.js | 22.11 or newer |
| Face engine | Android native SDK (AAR) |

## Features

### Face Enrollment

- Enroll people using the in-app camera or image gallery.
- Remove individual enrolled people or clear the enrollment list.

### Face Recognition

- Capture an image or select one from the gallery.
- Detect and compare faces against enrolled people.

### Liveness Detection

- Perform live-camera liveness checks.
- Average consecutive frames before comparing against the configured liveness score.

### Face Attributes

- Age estimation and gender recognition
- Facial emotion recognition
- Face mask detection
- Eye openness detection
- Head pose estimation
- Facial occlusion detection
- 68-point facial landmark detection

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Main UI" src="https://github.com/user-attachments/assets/94dbfaeb-f645-4fa4-a44e-fbf7bdf6f030" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Screenshot 2" src="https://github.com/user-attachments/assets/0ada23d1-9cb7-48a3-b05d-f5abf24bd4d2" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Screenshot 3" src="https://github.com/user-attachments/assets/c00e9ab5-9d99-473f-9ca8-c42a804b7e0b" />
      </td>
    </tr>
    <tr>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Screenshot 4" src="https://github.com/user-attachments/assets/9cefebfa-ea57-4fb3-8240-bd4d1e1f6169" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="Liveness Check with Live Person Result" src="https://github.com/user-attachments/assets/1bcc9182-439e-468f-8fa5-24fee7f4a5e1" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Settings" src="https://github.com/user-attachments/assets/c6be007c-bbb7-42ac-8123-3e7c2a64fe58" />
      </td>
    </tr>
  </table>
</div>

## Configuration

The default recognition and liveness settings are:

| Setting | Default value |
|---|---:|
| Face match score | 0.7643 |
| Liveness score | 0.70 |
| Frames per liveness check | 10 |

These values are configurable in the application settings. Feature configuration is defined in:

```text
src/product.ts
```

## Getting Started

### Prerequisites

- Node.js 22.11 or newer
- npm
- Android Studio and Android SDK for Android development
- A physical Android device or emulator
- macOS, Xcode and CocoaPods for iOS development
- A valid MiniAiLive SDK license

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/MiniAiLive/FaceSDK-All-In-One-React-Native.git
cd FaceSDK-All-In-One-React-Native
npm install
```

## Android

### Run the Application

Connect an Android device or start an emulator, then run:

```bash
npm run android
```

### Build a Release APK

**Windows:**

```powershell
cd android
gradlew.bat assembleRelease
```

**macOS / Linux:**

```bash
cd android
./gradlew assembleRelease
```

The generated APK is located at:

```text
android/app/build/outputs/apk/release/app-release.apk
```

The current release configuration uses the debug signing key for direct installation. Configure your own production signing key before publishing to Google Play.

## Native SDK Integration

The Android SDK is connected to React Native through the `NativeMiniAiLive` Turbo Native Module.

| Component | File |
|---|---|
| TypeScript specification | `specs/NativeMiniAiLive.ts` |
| Android native implementation | `android/app/src/main/java/com/miniai/recognition/test/MiniAiLiveModule.kt` |
| Android license configuration | `android/app/src/main/java/com/miniai/recognition/test/BuiltInLicense.kt` |

## iOS

### Installation and Run

On macOS, install the native dependencies:

```bash
cd ios
bundle install
bundle exec pod install
cd ..
npm run ios
```

### Current SDK Support

The iOS application supports the user interface, camera and gallery. However, the face engine currently uses an Android AAR and cannot run on iOS.

To enable face recognition, liveness detection and attribute analysis on iOS, integrate the MiniAiLive iOS SDK and implement the corresponding `NativeMiniAiLive` native module.

**Current status:** Android native face-engine integration; iOS interface and platform integration ready for the native face SDK.

## License Configuration

The Android SDK license is configured in:

```text
android/app/src/main/java/com/miniai/recognition/test/BuiltInLicense.kt
```

The MAI1 key must be issued for the Android application ID:

```text
com.miniai.recognition.test
```

If your license was issued for a different package ID, request a new key or update the application ID in:

```text
android/app/build.gradle
```

**Security recommendation:** Do not commit production SDK license keys to a public repository. Review your key management and distribution process before publishing.

## Branding and Customization

| Element | File | Specifications |
|---|---|---|
| Header logo | `assets/images/logo.png` | 512 × 512, transparent |
| Hero image | `assets/images/hero.png` | 1080 × 624 |
| Card icons | `assets/icons/*.png` | 96 × 96 |
| Android app icon | `android/app/src/main/res/mipmap-*` | Launcher icons |
| iOS app icon | `ios/MiniAiLiveFace/Images.xcassets/AppIcon.appiconset` | iOS app icon set |
| Colors, text and sizes | `src/product.ts` | UI configuration |

Available card icons:

- `people.png`
- `identify.png`
- `liveness.png`
- `attribute.png`
- `settings.png`
- `scan.png`

## Production Checklist

- [ ] Configure a valid SDK license for the Android application ID.
- [ ] Configure production Android signing.
- [ ] Verify recognition and liveness settings against your requirements.
- [ ] Test camera and gallery permissions on supported devices.
- [ ] Integrate the native iOS SDK before enabling iOS face analysis.
- [ ] Replace default branding assets if required.
- [ ] Review license-key handling and biometric data privacy before distribution.

## Licensing

The application integrates the MiniAiLive SDK. Review the applicable SDK license and application source-code license before redistributing or publishing this project.

