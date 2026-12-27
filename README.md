<div align="center">
  <img src="docs/readme-icon.png" alt="FitBook app icon" width="112" />

# FitBook (Fork)

Track your calories — completely offline!

<a href="https://github.com/Pranav-Kumar-Singh-038/FitBook-peritia/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Pranav-Kumar-Singh-038/FitBook-peritia?style=for-the-badge&logoColor=a0cafd&labelColor=a0cafd&color=111418"></a>
<a href="https://github.com/Pranav-Kumar-Singh-038/FitBook-peritia/releases"><img alt="Release downloads" src="https://img.shields.io/github/downloads/Pranav-Kumar-Singh-038/FitBook-peritia/total.svg?style=for-the-badge&logoColor=a0cafd&labelColor=a0cafd&color=111418"></a>
</div>

Personal Android fork of [FitBook](https://github.com/brandonp2412/FitBook) by Brandon Dick.

## Releases

Every push to `main` builds a debug APK and publishes it to the
[Releases](https://github.com/Pranav-Kumar-Singh-038/FitBook-peritia/releases) page.
Download the latest `app-debug.apk` from the latest release and install it on an Android device.

## Build & Install

Requirements: Git, JDK 17, Android SDK (platform tools + build tools), and `adb` for device installation.

```bash
git clone --recursive https://github.com/Pranav-Kumar-Singh-038/FitBook-peritia.git
cd FitBook-peritia

flutter/bin/flutter pub get --enforce-lockfile
flutter/bin/flutter build apk --debug

# Install on a connected phone
adb install -r build/app/outputs/flutter-apk/app-debug.apk
adb shell am start -n com.presley.fit_book/.MainActivity
```

Run the CI checks locally:

```bash
flutter/bin/flutter analyze --no-fatal-infos
flutter/bin/flutter test
```

The Android pipeline is defined in [`.github/workflows/android.yml`](.github/workflows/android.yml).

## License

This project is licensed under the MIT License — see [LICENSE.md](LICENSE.md) for details.
