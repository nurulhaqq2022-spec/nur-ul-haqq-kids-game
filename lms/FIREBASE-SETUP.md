# Nur-ul-Haqq Student Profile — Firebase setup

Project created in Firebase Console: `nur-ul-haqq`
Authentication: Email/Password enabled
Firestore location chosen: `nam5` (United States), Production mode

Web app registered: `Nur-ul-Haqq Web`; its config is plugged into
`window.NUH_FIREBASE_CONFIG` in `index.html`.

## Remaining console steps

1. Publish the contents of `firestore.rules` in Firestore Database → Rules.
   The console currently has `users/{userId}` rules; the page writes
   `students/{uid}`, so profile saving will be denied until the
   `students/{uid}` rules in `firestore.rules` are published.
2. In Authentication → Settings → Authorized domains, confirm
   `nurulhaqq2022-spec.github.io` is authorized.
3. Test with one sister profile: create profile, logout, login again, mark a
   lesson done, and confirm `students/{uid}` in Firestore contains name, email,
   course, feeStatus and progress.
