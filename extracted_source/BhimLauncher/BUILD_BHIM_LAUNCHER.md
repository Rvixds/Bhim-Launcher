# Building Bhim Launcher APK

## Prerequisites

1. **Android Studio** (Arctic Fox or newer) with NDK support
2. **NDK version**: `28.2.13676358` (install via SDK Manager → SDK Tools → NDK)
3. **Java 8 SDK**
4. **Internet connection** (downloads Java runtimes during build)

## Build Steps

### 1. Open in Android Studio
Open the `BhimLauncher` folder as an Android project.

### 2. Install NDK
In Android Studio: `Tools → SDK Manager → SDK Tools → NDK (Side by side)`
Install version **28.2.13676358**.

### 3. Build Release APK

#### Option A: Using Android Studio
- `Build → Generate Signed Bundle / APK → APK`
- Use debug key for testing, or your own keystore for release
- Select `fullRelease` build variant

#### Option B: Command Line
```bash
./gradlew assemblefullRelease
```

### 4. Find the APK
After a successful build, the APK is at:
```
app_pojavlauncher/build/outputs/apk/full/release/app_pojavlauncher-full-release.apk
```

Rename it to `BhimLauncher.apk`.

### 5. Debug Build (for testing without signing)
```bash
./gradlew assemblefullDebug
```
APK location: `app_pojavlauncher/build/outputs/apk/full/debug/`

## What Was Changed

- App name: `Bhim Launcher` (was MojoLauncher)
- Package ID: `com.bhim.launcher` (was git.artdeell.mojo)
- Discord: `https://discord.gg/83kDS4kPvM`
- Theme: Enhanced black/dark gray UI
- All 49 language string files updated
- About text updated with Bhim Launcher branding
- Launcher icon: Dark background with blue "B" design

## Troubleshooting

- If NDK build fails, check that NDK 28.2.13676358 is installed exactly
- If download tasks fail, check your internet connection (JRE downloads are required)
- Run `./gradlew --stacktrace assemblefullDebug` for detailed error info
