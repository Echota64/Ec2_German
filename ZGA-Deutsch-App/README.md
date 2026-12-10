# ZGA Deutsch – German A1–B2 for Zambians

An offline German course for phones. Learners take an adaptive placement chat and then work through 17 units (A1–B2). Each unit has vocabulary with audio, a grammar card, adaptive exercises and a role-play conversation. Spaced repetition brings back what they got wrong, and level tests end in a report on where they need to improve. There are no servers or accounts, and nothing needs internet once it is installed.

## What's in this folder

| Path | What it is |
|---|---|
| `www/` | The complete app: `index.html` (all content and code), `manifest.webmanifest`, `sw.js` (offline cache), `icons/` |
| `capacitor.config.json`, `package.json` | Wrapper project that turns `www/` into an Android APK/AAB and an iOS app |

## Option A – Install as a web app (fastest, free, Android and iPhone)

1. Upload the contents of `www/` to any HTTPS host. Free options: GitHub Pages, Netlify (drag and drop the folder), Cloudflare Pages.
2. Learners open the link **once** with internet:
   - **Android (Chrome):** menu ⋮ › *Install app* / *Add to Home screen*
   - **iPhone (Safari):** Share › *Add to Home Screen*
3. From then on the app opens from the home screen and works **fully offline**. Progress is saved on the phone.

## Option B – Build an Android APK (to share by WhatsApp, Bluetooth or SD card, or to publish on Google Play)

Requirements: Node.js 24+, Android Studio (with the Android SDK).

```bash
npm install
npx cap add android
npm run android        # syncs www/ and opens Android Studio
```
In Android Studio: **Build › Build App Bundle(s) / APK(s) › Build APK(s)**. To share the APK directly, receivers allow *Install unknown apps*. For Google Play, build a signed **AAB** (Build › Generate Signed Bundle) and upload it in the Play Console (one-time $25 developer fee).

## Option C – iOS app (App Store)
Requirements: a Mac with Xcode and an Apple Developer account ($99/year).
```bash
npm install
npx cap add ios
npm run ios            # opens Xcode → Product › Archive → upload
```

## Audio (pronunciation) offline
The app uses the phone's built-in text-to-speech, so it adds no audio files and the app stays under 200 KB. For audio without internet, install a German voice once:
- **Android:** Settings › Accessibility (or System › Language) › Text-to-speech › Google › Install voice data › *Deutsch (Deutschland)*
- **iPhone:** Settings › Accessibility › Spoken Content › Voices › German

## Editing or adding content
All course content is plain JavaScript in `index.html` (search for `COURSE.levels.push`). Each unit has:
- `voc`: `[German, English]` word pairs
- `gram`: a title and HTML explanation
- `ex`: exercises. The **first option is always the correct one** (the app shuffles them). Types are `mc` (multiple choice), `gap` (fill in), `tr` (translate), `ord` (word order), `lis` (listening) and `rd` (reading).
- `dlg`: a role-play with partner lines (`P`), choice turns (`U`: correct reply first, then `[wrong, why]`) and free-typing turns (`F`).

After you change the content, bump `VERSION` in `sw.js` (the `zga-x.y.z` cache name) so installed phones pick up the update the next time they're online.

## Suggested next steps
- Native-speaker review of all German content before public release
- Recorded audio by native speakers (replacing text-to-speech)
- Bemba / Nyanja / Tonga explanations next to English
- C1 level and exam-format mock tests (Goethe, telc, ÖSD)
