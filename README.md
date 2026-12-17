# Notally+

Android release builds are published on the [Releases page](https://github.com/mmtsexyboy/Notally-/releases/latest). APKs target Android 5.0 (API 21) and newer and are built for `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`, plus a universal APK.

## Publishing a release

The Android release workflow builds and signs the APKs when a `v*` tag is pushed. Before publishing, configure these repository Actions secrets with a stable signing key:

- `ANDROID_SIGNING_KEYSTORE_BASE64`: base64-encoded Java keystore
- `ANDROID_SIGNING_KEYSTORE_PASSWORD`: keystore password
- `ANDROID_SIGNING_KEY_ALIAS`: signing key alias
- `ANDROID_SIGNING_KEY_PASSWORD`: signing key password

Keep the same signing key for future versions so existing installations can be updated.
