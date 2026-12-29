# ဟင်းချက်စရိတ်တွက်စက် (Myanmar Restaurant Recipe Cost & Pricing Calculator)

An offline-first Myanmar restaurant recipe costing and menu pricing calculator packaged as both a **Capacitor Android project** (`com.restaurant.recipecost`) and a **standalone PWA** (`www/manifest.json` + `www/sw.js`).

- **100% Offline:** `Noto Sans Myanmar` Regular & Bold `.ttf` fonts are bundled inside `www/fonts/`. `android/app/src/main/AndroidManifest.xml` explicitly removes `android.permission.INTERNET`.
- **Pre-loaded Sample:** `ဝက်သားအချိုချက်` — Pork at `32,000 MMK / ပိဿာ`, `15 ကျပ်သား` used = `4,800 MMK`.

## Project Structure

- `www/index.html` — Single-file mobile-first Burmese app (Calculator, Market Price Book, Saved Recipes)
- `www/fonts/` — Bundled `NotoSansMyanmar-Regular.ttf` & `NotoSansMyanmar-Bold.ttf`
- `www/manifest.json` & `www/sw.js` — Standalone offline PWA files
- `android/` — Capacitor 6 Android project (`com.restaurant.recipecost`, app name `ဟင်းချက်စရိတ်တွက်စက်`)
- `.github/workflows/build-apk.yml` — Automated cloud APK build workflow

## Option 1: Build APK automatically with GitHub Actions (Easiest — No Android Studio)

1. Unzip this package and push the folder to a GitHub repository.
2. Open the **Actions** tab on GitHub and run **Build Android APK** (or push to `main`).
3. When it finishes (~2–3 minutes), download the `app-debug-apk` artifact and extract `app-debug.apk`.
4. Transfer `app-debug.apk` to your Android phone, tap it, allow **Install unknown apps** if prompted, and install.

## Option 2: Build APK locally with Android Studio / CLI

Requirements: Node.js 18+, Java 17, Android Studio (Android SDK 34).

```bash
npm install
npx cap sync android
npx cap open android
```

Or build from the terminal inside `android/`:

```bash
cd android
gradle assembleDebug   # or ./gradlew assembleDebug after generating wrapper
```

Output APK: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Option 3: Install directly on Android as an offline PWA (No APK build needed)

1. Serve the `www/` folder over HTTPS (e.g., GitHub Pages, Netlify, Cloudflare Pages, or local HTTPS).
2. Open the URL in **Google Chrome** on Android.
3. Tap the **⋮** menu → **Add to Home screen / Install app**.
4. Once loaded once, the Service Worker caches all HTML, icons, and Myanmar fonts so it runs 100% offline.
