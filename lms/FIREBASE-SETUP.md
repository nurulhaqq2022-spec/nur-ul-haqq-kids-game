# Nur-ul-Haqq Student Profile — Firebase setup

Project created in Firebase Console: `nur-ul-haqq`
Authentication: Email/Password enabled
Firestore location chosen: `nam5` (United States), Production mode

## Remaining console steps

1. Register a Web app in Firebase Console → Project settings → Your apps.
2. Copy the web config values into `window.NUH_FIREBASE_CONFIG` in `index.html`:
   - `apiKey`
   - `authDomain`
   - `projectId`
   - `storageBucket`
   - `messagingSenderId`
   - `appId`
3. Publish the contents of `firestore.rules` in Firestore Database → Rules.
4. In Authentication → Settings → Authorized domains, confirm
   `nurulhaqq2022-spec.github.io` is authorized.
5. Test with one sister profile: create profile, logout, login again, mark a
   lesson done, and confirm `students/{uid}` in Firestore contains name, email,
   course, feeStatus and progress.

Until `apiKey` and `appId` are filled, the page safely keeps using the existing
device-only sample profile and does not claim that profiles are in Firebase.
