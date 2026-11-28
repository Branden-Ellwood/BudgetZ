# BudgetZ (Android)

A budgeting app that splits your money into needs, wants and savings (50/30/20 or your own split), tracks spending, warns you when you are over, and links to BasketZ for grocery prices.

## Install on your phone

1. Open this repository's **Releases** page on your phone and open **BudgetZ (latest)**.
2. Download `BudgetZ.apk`, tap it, and allow installs from this source when asked.
3. A newer APK installs over an older one and keeps your data (every build uses the same signing key in `app/debug.keystore`).

You can also build it yourself: the **Build APK** action runs on every push (about 3 to 5 minutes), or open this folder in Android Studio and choose Build > Build APK(s).

## Notes

- The app lives in `app/src/main/assets/index.html`. Your budget is saved inside the app on the phone.
- The app has no internet permission, so nothing leaves the phone unless you share it. Fonts fall back to the phone's own.
- The signing key is a debug key, so anyone can build an APK that installs over yours. Do not treat it as protection for your data. Use the PIN lock in Settings to lock the screen.
- Moving from the web version: in the web BudgetZ open Settings, Download backup, copy the text, then in the app open Settings, Restore backup, and paste it.

## BasketZ link

- In BasketZ: Share, tap **Send basket to BudgetZ**, then **Share** and pick BudgetZ. You see a preview, then the items join your plan.
- In BudgetZ: Settings, **Send budget to BasketZ**, then **Share** and pick BasketZ. BasketZ shows your cheapest basket against the budget.
