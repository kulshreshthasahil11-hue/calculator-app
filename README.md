# Calculator

A simple, offline Android calculator with live results, history, memory and copy.

## Download the app

Get the newest APK from the **Releases** page of this repository (look for `Calculator.apk` under the latest release), open it on your Android phone and allow installing from this source when Android asks.

## How it's built

- The app itself is a single web page: `www/index.html`.
- [Capacitor](https://capacitorjs.com) wraps it as a native Android app (`android/`).
- Every push to `main` runs `.github/workflows/build-apk.yml` on GitHub Actions, which builds the APK and publishes it as a new release. You can also run it by hand from the **Actions** tab → **Build APK** → **Run workflow**.

## Change the app

Edit `www/index.html`, commit and push to `main`. A new APK appears under Releases a few minutes later.

To build on your own computer instead: install Node.js and Android Studio, then run

```
npm ci
npx cap sync android
npx cap open android
```

and choose **Build → Build APK** in Android Studio.

## Notes

- The APK is a debug build, signed with a development key. That's fine for installing on your own phones. To publish on the Play Store you'd need a signed release build.
- App ID: `com.sahil.calculator`.
