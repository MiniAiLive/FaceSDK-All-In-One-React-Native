# MiniAiLive Attributes (Flutter)

Flutter app on the MiniAiLive face SDK. The UI is Dart (`lib/`); the SDK runs on Android through
`android/app/src/main/kotlin/com/miniai/recognition/test/FaceBridge.kt` and the AAR in `android/app/libs/`.

- Application ID: `com.miniai.face.attributes`
- Features (set in `lib/product.dart`):
  - Face Attributes — age, gender, emotion, mask, eye openness, head pose, occlusion and 68 landmarks.
- Settings:
  - License status and device code

## iOS

The `ios/` folder is a full Flutter iOS project (bundle ID `com.miniai.recognition.test`, iOS 13+, UIScene
lifecycle). The UI, camera and gallery run on iPhone. The face engine itself is the Android AAR, so on iOS the
app reports that the engine is not available until the MiniAiLive iOS SDK is added in
`ios/Runner/AppDelegate.swift` (`FaceBridge`).

Build on a Mac with Xcode: `flutter build ipa` (or open `ios/Runner.xcworkspace`, set your Team under
Signing & Capabilities, and Archive).

## Run

```
flutter pub get
flutter run
```

## Release APK

```
flutter build apk --release
```

The APK is `build/app/outputs/flutter-apk/app-release.apk`. It is signed with the local debug key so it
installs directly; use your own release key for Google Play (`flutter build appbundle`).

## License

`android/app/src/main/kotlin/com/miniai/recognition/test/BuiltInLicense.kt` holds the MAI1. key. It must be
issued for this app's application ID (`com.miniai.face.attributes`). If your key was issued for another ID, issue a new key
or change `applicationId` in `android/app/build.gradle.kts`.

## Branding

| What | File |
|---|---|
| Header logo | `assets/images/logo.png` (512 x 512, transparent) |
| Hero image | `assets/images/hero.png` (1080 x 624) |
| Card icons | `assets/icons/people.png`, `identify.png`, `liveness.png`, `attribute.png`, `settings.png`, `scan.png` (96 x 96, transparent) |
| App icon | `android/app/src/main/res/mipmap-*` |
| Colors, text, sizes | `lib/product.dart` |
