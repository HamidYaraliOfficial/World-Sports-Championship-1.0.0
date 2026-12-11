# Complete guide (English) – World Sports Championship 1.0.0

By Hamid & Hamed Yarali

## 1. What is in this package?

| Folder / file | What it is |
|---|---|
| `1_APK/` | The Android install file (`WorldSportsChampionship-1.0.0.apk`), its SHA-256 and the signing certificate details |
| `2_GitHub/` | A GitHub-ready zip: the whole project with a bilingual `README.md` and screenshots |
| `3_Store_Assets/` | Images shared by both markets: 1600x900 screenshots in Persian and English (PNG), 512 icon, two 1600x900 banners |
| `4_Bazaar/` | Cafe Bazaar package: Persian and English texts (name, short and full description, what's new, reviewer note) and the APK |
| `5_Myket/` | Myket package: the same texts and the APK |
| `6_Logo/` | Logo and icon PNGs |
| `7_Keystore_CONFIDENTIAL/` | **The signing key and its passwords - confidential** (read below) |
| `8_Guides/` | This guide and the Persian one |
| `README_FIRST.txt` | One-page summary |

(To keep the zip small the shared images are stored once in `3_Store_Assets`; both markets use the same ones.)

APK: 0.42 MB · SHA-256 = `25aba7cd55842e6d776038221ef49e0de2736f52578cc45596ab8d9885316e99` · signing certificate SHA-256 fingerprint = `6E:53:01:D3:14:0E:87:37:01:29:48:D5:E3:73:37:9C:D9:4D:40:A2:CB:FD:93:58:F0:E1:4C:AC:23:09:B5:0E`

## 2. Installing on a phone

1. Copy the APK to the phone.
2. Tap it; if Android asks, allow "install from this source" for the app you opened it with (browser / file manager).
3. It needs Android 7.0 or newer and asks for no permissions.

## 3. Before publishing: test on a real phone (important)

The game was built in a cloud environment and tested only in desktop Chromium; it has **not been tested on a real phone**. Please go through this list on at least one phone (ideally two, one older):

* Install and launch; the screen must be landscape and full-screen, the on-screen controls must work under your fingers.
* Play several sports by touch (tennis, boxing, swimming, golf, diving) and judge the smoothness.
* Back button: pauses inside a match, goes back in menus, exits on the home screen after pressing twice.
* Go to the Android home screen and come back; lock and unlock the phone (the game must pause and keep your progress).
* Airplane mode: the game must behave exactly the same.
* Switch Persian / English, left-handed mode, sound.
* Close the app completely and reopen it: progress must still be there.

If anything goes wrong (for example the start-up error page that appears after a few seconds), note the phone model, Android version and WebView version.

## 4. Publishing on Cafe Bazaar and Myket

For both markets:

* `4_Bazaar/` or `5_Myket/` → `Listing_FA.txt` and `Listing_EN.txt`: name, short description, full description, what's new, keywords and a reviewer note. Copy and paste. The same folder holds the APK.
* `3_Store_Assets/Screenshots_FA/` and `Screenshots_EN/`: 12 images of 1600x900 pixels (landscape). Pick as many as the market accepts.
* `3_Store_Assets/Icon_512.png` (square, no rounded corners; the store rounds it) and `Banner_FA.png` / `Banner_EN.png` (1600x900).

Notes:

* Image sizes, counts and form fields in the panels may have changed; read each market's current rules in the panel before uploading. The images are 1600x900 as you asked (for portrait you would swap the sides; this game is landscape).
* Choose the age rating yourself in the panel. Boxing and fencing are cartoon-style sport, with no realistic violence.
* Privacy policy: `PRIVACY_POLICY.md` is inside the GitHub zip. If a market asks for a link, give the link to that file once your repository is public.
* The images come from the game itself, played automatically (simulation), and the texts say honestly that the graphics are 2D / pseudo-3D. Do not change that, otherwise a reviewer may say the description does not match the app.
* Per the note in your brief: review and publication take up to about three business days, Thursday and Friday do not count as working days, and reviewer messages arrive at the developer e-mail. Watch that inbox.
* For every update, raise `version` in `package.json` (`versionCode` is derived from it), rebuild and sign **with the same key**.

## 5. GitHub

1. Create an empty repository on GitHub.
2. Unzip `2_GitHub/WorldSportsChampionship-GitHub.zip`, put the content in the repository and commit / push.
3. The bilingual `README.md` with screenshots is shown on the repository page.
4. **Never** put the signing key in the repository; `.gitignore` already ignores it.
5. If you want GitHub Actions to build, add the four secrets listed in the README. **That workflow was not run in the build environment**, so treat the first run as a test.

## 6. The signing key (folder 6, confidential)

* `wsc-release.jks` is the release key and `KEYSTORE_INFO.txt` holds its passwords and details.
* **If you lose this key you can never publish an update under the same signature.** Keep at least two offline backups and never publish it.
* The key was generated by a script **inside a cloud environment**, not on your computer. If it matters to you that the key never existed on anyone else's machine, create a fresh one with `node scripts/make-keystore.mjs` before your first store upload and rebuild the APK (commands are in the README). After publishing you can no longer change the key.

## 6.1 Rebuilding the APK

Commands are in the *Build* section of `README.md`. In short: Node 20+, JDK 17+, the four pinned tools in `tools/`, then `npm ci`, `npm run build:web`, `node scripts/build-apk.mjs --props <keystore.properties>` and `node scripts/verify-apk.mjs`.

## 7. Honest limitations

* The graphics are **2D / pseudo-3D**; it is not a photo-realistic Unity-style 3D game.
* No online mode and no team management.
* Tests ran in desktop Chromium only; nothing was tested on a real phone or a real device WebView. The Android shell (`MainActivity`) was reviewed, built and statically checked in the APK but not run.
* There is no vibration, because it needs the `VIBRATE` permission and the brief required "no permissions at all".
* The Gradle project and the GitHub workflow were written but not run. The offline script `build-apk.mjs` was run and its output verified.
* The screenshots are simulations (automatic play in Chromium), not photographs of a phone.
* I cannot open the Cafe Bazaar or Myket panels; uploading and submitting for review is up to you.
