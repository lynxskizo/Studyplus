# Studyplus — Firebase starter

Mobile-first Studyplus frontend for GitHub Pages or Firebase Hosting.

## Included
- Email/password signup and login
- Google popup sign-in
- Password reset
- Student onboarding and editable profile
- Dashboard and sample MCQ practice with explanations
- Firestore quiz-result saving
- PWA manifest and service worker
- Firestore and Storage security rules

## Important limitations
This is a working starter, not a finished commercial learning platform. The included five MCQs are sample/demo questions, not verified board or admission questions. Learning Library is a placeholder. There is no admin panel, content publishing interface, payment system, analytics dashboard, or formal privacy/terms pages. Review privacy, consent, accessibility, security and age-appropriate data handling before public launch.

## Firebase setup
1. In Firebase Console, open project `studyplus-lynx`.
2. Authentication → Sign-in method: enable Email/Password and Google.
3. Authentication → Settings → Authorized domains: add `lynxskizo.github.io` (and any Firebase Hosting domain you actually use).
4. Create a Cloud Firestore database.
5. Firestore → Rules: paste/publish `firestore.rules`.
6. Storage is optional. If enabled, publish `storage.rules`. Do not enable Storage unless needed; check current billing requirements in your console.
7. Keep the Firebase web config in `js/firebase-config.js`. Web config is intended to be present in client apps; security comes from Auth, Security Rules, domain controls and App Check—not hiding this config.

## GitHub Pages upload
Upload the ENTIRE contents of this ZIP into the repository root, preserving folders:
- `index.html`
- `css/styles.css`
- `js/app.js`
- `js/firebase-config.js`
- `assets/icon.svg`
- `manifest.webmanifest`
- `sw.js`
- `firestore.rules`
- `storage.rules`
- `firebase.json`
- `README.md`

The folder names are case-sensitive. Do not upload the ZIP itself as the website.

Your GitHub Pages URL is a project site, so keep relative paths beginning with `./` as supplied. After upload, wait for Pages to redeploy and refresh the page. If an older service worker is cached, clear the site data/cache or change the CACHE_NAME in `sw.js`.

## Firebase Hosting deploy
`firebase.json` is included for Firebase CLI deployment from a computer or compatible terminal. GitHub Pages does not deploy Firestore or Storage rules; publish those separately in Firebase Console.
