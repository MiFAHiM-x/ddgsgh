# Bookmark Browser (Android)

Simple, valid Android WebView browser built around a single-click Bookmarklet workflow.

## Verified Fixes
- `app/build.gradle`: Both `kotlin-bom:1.8.22` and `resolutionStrategy` pin every `kotlin-stdlib*` artifact to `1.8.22` to prevent duplicate class errors.
- `.github/workflows/build.yml`: Uses `set +o pipefail` and explicit `ANDROID_HOME` / `ANDROID_SDK_ROOT` fallback without third-party `setup-android` action.
- All XML files checked for valid syntax.
