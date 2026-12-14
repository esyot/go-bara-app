# Go Bara rider app

This repository only holds the Android app for Go Bara riders. There's no source code here.

## Install

1. Open the **[latest release](https://github.com/esyot/go-bara-app/releases/latest)** on your Android phone (Android 7.0 or newer).
2. Download the `.apk` file. If your phone warns you about the file, tap **Download anyway**.
3. Open the downloaded file. If your phone asks, allow **Install unknown apps** for your browser, then go back and tap **Install**.
4. Open Go Bara and sign in with the username and temporary password from your approval text.

To update, install the new version over the old one. You stay signed in.

## Check the file

Each release lists the APK's SHA-256 checksum. Compare it with the checksum of the file you downloaded before installing.

## For maintainers

Releases are created from the app's source repository with `npm run build:apk -- --publish`. Only normal releases are offered to riders. Use a pre-release to test a build first.
