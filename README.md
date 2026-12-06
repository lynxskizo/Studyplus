# Studyplus — Firebase web starter

Mobile-first static web app using Firebase Web SDK (modular CDN imports), Firebase Authentication, Cloud Firestore, optional Cloud Storage, and Firebase Hosting.

## Included
- Email/password sign up and sign in
- Google sign-in popup
- Password reset
- First-login student onboarding and editable profile
- Dashboard and recent quiz results
- One-question-at-a-time sample quiz with answer review
- Firestore and Storage rules
- Basic PWA shell

## Configure Firebase Console
1. Authentication → Sign-in method: enable **Email/Password** and **Google**.
2. Authentication → Settings → Authorized domains: add your real hosting domain (for GitHub Pages, add `yourname.github.io`; for Firebase Hosting, add `studyplus-lynx.web.app` and `studyplus-lynx.firebaseapp.com` if shown/needed).
3. Firestore Database → Create database → Production mode. Choose a region close to your users and keep it consistent; database location cannot easily be changed later.
4. Firestore → Rules: publish `firestore.rules`.
5. Storage → Get started (if you want profile-photo uploads) → Rules: publish `storage.rules`. Storage may require billing/Blaze depending on current Firebase policy and bucket provisioning; check the console before enabling.
6. Project settings → Your apps → Web app: config is in `js/firebase-config.js`.
7. Optional: Analytics is not required for login, profiles, or quizzes. It can be enabled later.
8. Optional before public launch: configure App Check for supported services and monitor before enforcing.

## Run locally
Because this uses ES modules, do not open `index.html` as a `file://` URL. Serve the folder over localhost with any static server. If using Firebase Hosting:
- Install Firebase CLI on a computer, run `firebase login`
- In this folder run `firebase deploy`
The current `firebase.json` already points Hosting at this folder.

## Important limitations
- The included quiz is sample/demo content, not a verified NCTB, board, or university question bank.
- The included interface is a frontend starter, not a finished commercial learning platform. A production admin panel, trusted admin role assignment, verified content workflow, moderation, backups, analytics consent, privacy policy, terms, accessibility audit, and automated tests are still required before public launch.
- `questions` are currently hard-coded in `js/app.js`; the Firestore `questions` collection is read-public/write-denied until a trusted admin publishing workflow is implemented.
- Never place Firebase Admin SDK credentials, service-account JSON, private keys, or privileged API secrets in frontend files.
- Do not use open/test rules in production. Keep Security Rules restrictive and test them.
- Firebase web config/API key is client-visible by design; protect data using Security Rules, Authentication, API restrictions, and App Check.
