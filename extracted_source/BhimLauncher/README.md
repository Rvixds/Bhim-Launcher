# Bhim Launcher

[![Android CI](../../actions/workflows/android.yml/badge.svg)](../../actions/workflows/android.yml)
[![Latest Release](../../releases/latest/badge.svg)](../../releases/latest)

**Bhim Launcher** is a free, open-source Minecraft: Java Edition launcher for Android, built on top of [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher).

---

## ⬇️ Download

**[→ Download latest APK from Releases](../../releases/latest)**

| Variant | Description |
|---------|-------------|
| `BhimLauncher-*-full.apk` | **Recommended** — includes bundled Java runtime |
| `BhimLauncher-*-noruntime.apk` | Smaller download — bring your own runtime |

Go to the **[Releases page](../../releases)** to find all versions with direct download buttons.

---

## Features

- Launch Minecraft: Java Edition on Android
- Multiple Java runtime support (Java 8, 11, 17, 21)
- Custom on-screen controls with full customisation
- Mod installer — Forge, Fabric, Quilt, NeoForge, OptiFine
- Modpack installer — CurseForge, Modrinth
- Rendering backends — Vulkan, GL4ES, LTW
- Dark modern UI with 49 language translations

---

## Installation

1. Go to [Releases](../../releases/latest) and download `BhimLauncher-*-full.apk`.
2. On your Android device open **Settings → Security** (or **Privacy**) and enable **Install unknown apps** for your file manager or browser.
3. Open the downloaded APK file and tap **Install**.
4. Launch **Bhim Launcher** and sign in with your Microsoft / Minecraft account.

> **Requirements:** Android 5.0 (API 21) or higher.

---

## Building from Source

### Prerequisites

| Tool | Version |
|------|---------|
| JDK | 17 (Temurin recommended) |
| Android NDK | 28.2.13676358 |
| Gradle | 8.14.3 |
| Android SDK compile target | 36 |

### Quick build (debug APK)

```bash
# Clone the repository
git clone https://github.com/<your-username>/BhimLauncher.git
cd BhimLauncher

# Build full debug APK (includes bundled Java runtime)
./gradlew :app_pojavlauncher:assembleFullDebug

# Output path
# app_pojavlauncher/build/outputs/apk/full/debug/app_pojavlauncher-full-debug.apk
```

```bash
# Build no-runtime debug APK
./gradlew :app_pojavlauncher:assembleNoruntimeDebug
```

### All available build variants

| Gradle task | Output |
|-------------|--------|
| `assembleFullDebug` | Debug APK with bundled runtime |
| `assembleNoruntimeDebug` | Debug APK without runtime |
| `assembleFullPubRelease` | Signed release APK (requires keystore secrets) |
| `bundleFullGplay` | Google Play bundle (requires signing secrets) |

### Install NDK via Android Studio

`Tools → SDK Manager → SDK Tools → NDK (Side by side)` → install version **28.2.13676358**.

---

## GitHub Actions CI/CD

Every push triggers automatic APK builds. Download the latest CI artifacts:

1. Open the **[Actions tab](../../actions/workflows/android.yml)**.
2. Click the most recent successful workflow run.
3. Scroll to **Artifacts** at the bottom of the page.
4. Download **`BhimLauncher-debug-full`** or **`BhimLauncher-debug-noruntime`**.

### Creating a Release

Push a version tag to trigger a full release build that automatically uploads APKs to GitHub Releases:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The [Release workflow](../../actions/workflows/release.yml) will:
- Build both Full and No-runtime APKs
- Build a signed release APK (if `MOJOPUB_KEYSTORE_PASSWORD` secret is set)
- Generate SHA-256 and MD5 checksums
- Create a GitHub Release with all APKs attached as direct downloads

---

## Community

Join our Discord: [discord.gg/83kDS4kPvM](https://discord.gg/83kDS4kPvM)

---

## License

GNU GPLv3 — see [LICENSE](LICENSE)

---

## Credits

Based on [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) by the PojavLauncher Team.
