# BudgetZ (Android)

A budgeting app that splits your money into needs, wants and savings (50/30/20 or your own split), tracks spending, warns you when you are over, and links to BasketZ for grocery prices.

## Install on your phone

1. Open this repository's **Releases** page on your phone and open the newest version.
2. Download `BudgetZ.apk`, tap it, and allow installs from this source when asked.
3. A newer APK installs over an older one and keeps your data (every build uses the same signing key in `app/debug.keystore`).

You can also build it yourself: the **Build APK** action runs on every push (about 3 to 5 minutes), or open this folder in Android Studio and choose Build > Build APK(s).

## iPhone and iPad

There is no App Store app (that needs an Apple developer account), but BudgetZ installs from Safari and then behaves like an app, with its own icon, full screen and offline use.

1. On the iPhone, open the BudgetZ web address in **Safari**: https://branden-ellwood.github.io/BudgetZ/
2. Tap the **Share** button, then **Add to Home Screen**.
3. Open BudgetZ from the new icon. Enter your budget **after** installing, because the installed app keeps its own data, separate from Safari.

Updates arrive by themselves when the app is opened online. Settings, More options, About and updates shows the version and can check. The web app is built by the `pages` job in the workflow from the same page as the Android app.

## Updating

- Open Settings, then About, then **Check for updates**. Most updates change only the app page: they download, are checked against a fingerprint, and apply on the next load without an installer. Your data is left alone and a backup is kept first.
- If an update needs a new APK (the Android part changed), the app downloads it and opens Android's installer. Android asks once to allow installs from BudgetZ.
- Every version is a release (v1.2, v1.3 ...) with its changelog. **Use built-in version** in About returns to the page that shipped inside your installed APK.
- To publish an update: edit `app/src/main/assets/index.html`, raise `versionName` and `versionCode` in `app/build.gradle`, add a section to `CHANGELOG.md`, and push to main. If the Android code or permissions changed, set `min-apk-code.txt` to the new `versionCode` so older apps are told to install the APK.

## Notes

- The app lives in `app/src/main/assets/index.html`. Your budget is saved inside the app on the phone.
- The only internet use is the update check against this repository's releases. The page itself is blocked from the network, so your budget never leaves the phone unless you share it. Fonts fall back to the phone's own.
- Updates are checked against a SHA-256 fingerprint published in the same release. That catches damaged downloads but not a compromised GitHub account, so keep your GitHub login protected with two-step verification.
- The signing key is a debug key, so anyone can build an APK that installs over yours. Do not treat it as protection for your data. Use the PIN lock in Settings to lock the screen.
- Moving from the web version: in the web BudgetZ open Settings, Download backup, copy the text, then in the app open Settings, Restore backup, and paste it.

## BasketZ link

- In BasketZ: Share, tap **Send basket to BudgetZ**, then **Share** and pick BudgetZ. You see a preview, then the items join your plan.
- In BudgetZ: Settings, **Send budget to BasketZ**, then **Share** and pick BasketZ. BasketZ shows your cheapest basket against the budget.
