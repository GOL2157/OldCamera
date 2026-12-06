# RawCam Android app (APK)

Your camera UI wrapped as an Android app (Capacitor). The live view uses the phone's real camera,
one tap on the view takes a photo, and photos are saved to Documents/RawCam on the phone.

## Build the APK without installing anything (GitHub)
1. Create a new GitHub repository and upload everything in this folder (keep `.github`).
2. Open the repository > Actions > "Build APK" > wait for the green tick (about 5 minutes).
3. Open the finished run > Artifacts > download **RawCam-apk**, unzip it, copy `app-debug.apk` to your phone.
4. Open the APK on the phone and allow "install unknown apps" when asked. Allow Camera on first launch.

## Or build on your computer (Android Studio + Node 20 + Java 17)
    npm install
    npx cap add android
    (add the CAMERA permission to android/app/src/main/AndroidManifest.xml, see the workflow file)
    npx cap sync android
    cd android && ./gradlew assembleDebug
The APK is in android/app/build/outputs/apk/debug/app-debug.apk
