# Spiritual Reading Room — Android

Capacitor 9 wrapper around the live Spiritual Reading Room web app
(https://spiritual-reading-room-gdy9zm.v2.appdeploy.ai/).

- Package: `com.shelleywrites.readerroom`
- Version: 1.1 (versionCode 10001)
- Target SDK: 37

The app loads the live AppDeploy URL because its accounts and readings
live on AppDeploy's hosted backend. The wrapper itself contains no
reader data and no secrets.

## Cloud build

Pushes to `main` run the GitHub Actions workflow in
`.github/workflows/android.yml`, which builds a debug APK and an
unsigned release AAB. The AAB is unsigned on purpose: Play App Signing
is enabled and an upload key is already registered, but the upload key
file is not in this workspace. Do not sign with any other key; the
upload-key reset is handled separately.

## Local notes

Full build notes live in the Muse workspace at
`goals/spiritual-reading-room/android-build/BUILD-NOTES.md`.
