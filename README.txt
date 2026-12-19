Calculus steps: Android project
===============================

This is a normal Android Studio project (Java). The whole app is one web page
(app/src/main/assets/index.html) shown inside a WebView, so it works offline.

Build and run on your phone
---------------------------
1. Install Android Studio on a computer (free): https://developer.android.com/studio
2. Unzip this folder. In Android Studio choose File > Open and pick the
   "CalculusSteps" folder. Let it finish "Gradle sync" (first time takes a few
   minutes and needs internet). If it offers to update the Android Gradle Plugin, accept.
3. On your phone: Settings > About phone > tap "Build number" 7 times, then
   Settings > Developer options > turn on "USB debugging".
4. Plug the phone into the computer with a USB cable and allow the prompt on the phone.
5. Press the green Run button in Android Studio and pick your phone.
   The app "Calculus steps" is now installed on your phone.

No phone cable? Use the emulator: Tools > Device Manager > Create device, then Run.

Make an APK file to share
-------------------------
Build > Build Bundle(s) / APK(s) > Build APK(s). The file appears in
app/build/outputs/apk/debug/. Copy it to a phone and open it (allow "install unknown apps").

Updating the app later
----------------------
Replace app/src/main/assets/index.html with the newest version and press Run again.

Publishing on Google Play later needs a developer account (one-time fee) and a signed
release build: Build > Generate Signed Bundle / APK.

No Android Studio? Build the APK on GitHub instead
--------------------------------------------------
1. Make a free account at github.com and create a new repository (any name).
2. On the repository page choose "uploading an existing file" and drag in everything
   from inside the unzipped CalculusSteps folder (including the hidden .github folder),
   then press Commit.
3. Open the Actions tab, pick "Build APK", press "Run workflow". Wait about 3 minutes.
4. Open the finished run, download "calculus-steps-apk" at the bottom, unzip it, and send
   the .apk to your phone (WhatsApp, Drive, USB). Open it and allow "install unknown apps".
