# Spider Crush

A game by Cj's Family. Created by Ohizu Chibuike Paschal.

The whole game lives in `www/index.html`. This repo packages it as an Android app with Capacitor, and GitHub Actions builds the APK for you.

## Get the APK
1. Push this project to the `main` branch of your repo (the workflow starts by itself).
2. Open the repo's **Actions** tab, then the latest **Build Android APK** run.
3. When it turns green (about 5 minutes), scroll to **Artifacts** and download **SpiderCrush-APK**.
4. Unzip it and send `app-debug.apk` to your phone, then open it and allow "Install unknown apps" if Android asks.

You can also run the build any time from **Actions > Build Android APK > Run workflow**.

## Updating the game
Replace `www/index.html` with the new version and push. A fresh APK is built automatically.

## Play Store
The debug APK is for installing and testing. For the Play Store you need a signed release build (an AAB) with your own keystore. Ask for the release workflow when you are ready.
