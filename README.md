# SNs Security 0.1

## Included
- Neon purple/blue dashboard inspired by the supplied reference.
- App ID + Password sign-in (no phone OTP and no user-facing Gmail login).
- Six-digit local PIN gate and PIN reset after re-authentication with App Password.
- Calculator with +, -, *, /, %, decimal, clear, backspace and history.
- Local encrypted photo/video vault (AES-GCM; PBKDF2-SHA256 key derivation).
- Folder labels, remove, save-to-phone, encrypted Firebase Storage backup and restore.
- Privacy/terms page and PWA manifest/service worker.

## Important setup
1. Open Firebase Console for project `sns-security-bfcf1`.
2. Authentication > Sign-in method: enable **Email/Password**. This is only used internally for App ID credentials; users enter App ID, not Gmail.
3. Create/confirm Firestore database and Firebase Storage.
4. Replace `PASTE_YOUR_FIREBASE_API_KEY`, `PASTE_YOUR_MESSAGING_SENDER_ID`, and `PASTE_YOUR_FIREBASE_APP_ID` in `index.html` with the Web App config values from Project settings > Your apps.
5. Publish `firestore.rules` and `storage.rules` from Firebase Console.
6. Upload `index.html`, `manifest.json`, `sw.js` to the GitHub Pages app folder. Serve over HTTPS.

## Critical limitations to understand before real use
- This is a browser/PWA implementation, not a native Android app. It cannot request every Android permission or lock the whole phone.
- Files are encrypted locally using a key derived from the App Password. If the App Password is lost, encrypted files cannot be decrypted. There is no password recovery channel in this no-email/no-OTP design.
- PIN Forgot verifies the current App Password and resets the local PIN. It does not recover a forgotten App Password.
- Local PIN hash is stored in this browser profile. Clearing site data may remove it.
- Cloud backup uploads encrypted blobs to Firebase Storage. Cloud restore requires signing in with the same App ID and Password and having working Firebase rules/billing/quotas.
- Firebase Authentication's Email/Password provider is used with an internal synthetic address derived from the App ID (`<appid>@snsvault.app`). No email is sent and the user does not enter a Gmail address.
- Before storing important/private data, test with disposable sample files and confirm backup/restore on a second device.
- A legal disclaimer cannot waive statutory obligations or consumer rights. Have the privacy policy reviewed for your jurisdiction before public release.
- This source is a functional starter implementation, not a security audit or production certification. Have it independently reviewed before relying on it for highly sensitive files.
