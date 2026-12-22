MYMONEY — PRIVATE IPHONE PWA

Files:
- index.html: MyMoney app and local encryption/unlock flow
- manifest.webmanifest: installable app metadata
- sw.js: caches the static app shell for offline launch
- icons/: app icons

Privacy and security:
- Financial records are encrypted on the device using AES-GCM (256-bit).
- A key is derived from the user's passphrase using PBKDF2-SHA-256.
- The passphrase and encryption key are not stored in localStorage.
- The encrypted record envelope is stored locally in this browser on this device.
- The app has a manual lock and an inactivity lock.
- Backup files are encrypted; restore requires the passphrase.
- No backend, shared database, analytics, bank connection, or app-initiated network data upload is included.
- The service worker caches only static app files. The page's Content Security Policy blocks network connections initiated by the app.
- Anyone who knows the passphrase or can access the app while it is unlocked may be able to view records. Device security remains important.
- If the passphrase is forgotten, records cannot be recovered. Keep an encrypted backup in a safe location.
- Clearing browser/site data can erase the local encrypted records. Back up regularly.

Deployment:
- Host these files on an HTTPS static host.
- Open the HTTPS URL in Safari on iPhone, tap Share, then Add to Home Screen.
- Do not enter real financial information until the security and device tests have been completed.
