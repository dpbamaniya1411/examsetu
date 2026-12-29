# EXAMSETU Student Practice

Static student practice site for Firebase Hosting.

Files:
- `index.html` — student practice, mock test, Firebase Phone OTP and Google sign-in UI.
- `firebase.json` — Firebase Hosting configuration.
- `.firebaserc` — Firebase project alias (`examsetu-4bc7a`).

Important setup notes:
1. Upload the contents of this folder to the root of the GitHub repository (not the enclosing folder).
2. Deploy using Firebase Hosting's GitHub integration or Firebase CLI from a computer/terminal environment.
3. Add the deployed Hosting domain to Firebase Authentication > Settings > Authorized domains.
4. Phone sign-in requires reCAPTCHA and the deployed HTTPS domain.
5. Firestore rules must separately permit authenticated users to create their own `users/{uid}/testResults/{resultId}` documents. Do not open Firestore writes publicly.
