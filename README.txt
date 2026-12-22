MY FINANCE - STARTER WEB APP

Included:
- Email/password registration and sign-in
- Google sign-in
- Email verification and password reset
- Sinhala / English / Tamil UI labels
- Income, expense, investment and loan/debt records
- Edit, soft delete, restore and permanent delete
- Budget and savings goal fields
- Dashboard totals and basic report
- PWA manifest and service worker

IMPORTANT:
1. This is a first working starter version, not a finished audited financial product.
2. PIN, fingerprint and face unlock are NOT implemented in this starter. They need a separate secure device-authentication step and browser/device testing.
3. Before deploying, in Firebase Console > Authentication > Settings > Authorized domains, make sure the deployed domain is listed.
4. Firestore Rules should restrict access to each user's own /users/{uid}/... documents. The rules already set in your project match this app's data paths:
   match /users/{userId}/{document=**} {
     allow read, write: if request.auth != null && request.auth.uid == userId;
   }
5. Never share your Google password or Firebase account password.
6. Firebase web apiKey is a project identifier, not a password. Keep security in Authentication and Firestore Rules.
7. Deploy the contents of this folder to Firebase Hosting. Firebase Hosting setup generally requires Firebase CLI or a supported deployment workflow; do not publish with open Firestore rules.
