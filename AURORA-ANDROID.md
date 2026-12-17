# Aurora for Android

Aurora (Android) is a rebranded fork of **ZalithLauncher** (GPL-3.0), which is built on **PojavLauncher**.
It runs Minecraft: Java Edition on Android phones/tablets. It is NOT the desktop Aurora (Rust/Tauri) -
Games tab / Social / Epic are not in it.
Source must stay public if you distribute the APK (GPL-3.0). Keep LICENSE and this note.

## Easiest: let GitHub build the APK (no Android Studio)
1. Make a free GitHub account, create a **new repository** (public is fine).
2. Unzip this archive, push everything in it to that repo
   (web: "Add file > Upload files", drag the CONTENTS of the folder, including the hidden `.github` folder;
   or `git init && git add . && git commit -m init && git remote add origin <url> && git push -u origin main`).
3. Open the repo > **Actions** tab > "Build Aurora APK" runs on push (or press *Run workflow*). Takes ~10-20 min.
4. Open the finished run > **Artifacts** at the bottom > download `Aurora-arm64` (most phones) or `Aurora-all`.
5. Unzip it on your phone, open the `.apk`, allow "Install unknown apps" when asked, install.
6. Optional: for CurseForge modpack browsing, add a repo secret `CURSEFORGE_API_KEY` (Settings > Secrets > Actions).

## Local build (Android Studio)
- JDK 17, Android SDK 34, NDK **25.2.9519653**, CMake from SDK Manager.
- `./gradlew jre_lwjgl3glfw:build` then `./gradlew ZalithLauncher:assembleDebug -Darch=arm64`
- APK: `ZalithLauncher/build/outputs/apk/debug/`

## On the phone
- Needs Android 8+ (API 26), arm64, ~4 GB RAM minimum; a Snapdragon phone does best.
- In-app: add an account (offline works), pick a version, set renderer (try Holy-GL4ES / Zink), launch.
- Performance and compatibility vary a lot by phone; heavy modpacks will be slow.

## What was changed from upstream
- App name "Aurora", package id `dev.aurora.launcher`, Aurora icon, dark adaptive icon background.
- CI workflow replaced with an ungated debug-APK build (signed with the repo debug keystore).
- Kotlin package names remain `com.movtery.zalithlauncher` on purpose (renaming them breaks the build).
