# Building From Source
 
This page covers building the **PadConnect** Android client from source. For the receiver, see the note at the bottom.
 
## Prerequisites
 
- Android Studio (recent stable version)
- JDK 17+
- Android SDK with the API level matching `compileSdk` in `app/build.gradle.kts`
- A physical Android device or emulator running **Android 10+**
## Clone and Build
 
```bash
git clone https://github.com/PadConnectApp/PadConnect.git
cd PadConnect
```
 
Open the project in Android Studio and let Gradle sync, then build a debug APK:
 
```bash
./gradlew assembleDebug
```
 
Or use the **Run** configuration directly in Android Studio to build and deploy to a connected device/emulator.
 
## Repo Layout Relevant to Building
 
```
PadConnect/
 ├─ app/                 # Main Android application module
 ├─ fastlane/            # Store metadata
 ├─ gradle/              # Version catalogs / wrapper
 ├─ build.gradle.kts
 ├─ settings.gradle.kts
 ├─ gradlew / gradlew.bat
```
 
See [Project Structure](https://github.com/PadConnectApp/PadConnect#project-structure) for more detail.
 
## Testing Your Build
 
To test input streaming end-to-end, you'll need a running instance of **PadConnectReceiver** on your PC, on the same local network. See [Getting Started](https://github.com/PadConnectApp/PadConnect#getting-started) for receiver setup, and [Version Compatibility](Version-Compatibility) if you're mixing a dev build with a released receiver version.
 
## Building PadConnectReceiver
 
PadConnectReceiver is a separate repository built with Rust targeting the desktop, using Slint for its UI. For build instructions specific to that project, see the [PadConnectReceiver repo](https://github.com/PadConnectApp/PadConnectReceiver) directly.
 
## Related Pages
 
- [Project Structure](https://github.com/PadConnectApp/PadConnect#project-structure)
- [Contributing](https://github.com/PadConnectApp/PadConnect/blob/master/CONTRIBUTING.md)