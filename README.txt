Ahmadullah Tailoring — Offline Obfuscated Build v83

GitHub Pages upload instructions:
1. Extract this ZIP.
2. Upload/replace ALL files inside Ahmadullah-main into the ROOT of your existing GitHub repository.
3. Keep the filenames exactly as shown.
4. Open the website online once so the new service worker can update. Then close and reopen the installed app.
5. If the old cached version remains, open the site in Chrome, refresh twice, then remove and reinstall the home-screen shortcut if needed.

Security changes:
- The main application JavaScript is stored as an encoded payload and decoded only when the app starts.
- The service-worker JavaScript is also stored as an encoded payload.
- The app's existing data key, application logic, HTML interface, CSS, manifest, images and local data behavior were preserved.
- Offline cache version was increased to v83 so the browser can fetch the updated files.

Important limitations:
- This is obfuscation, not encryption-grade source protection. A technically skilled person can recover the JavaScript from the browser or decode the payload.
- HTML structure, CSS, images and manifest remain visible because the browser needs them to render the offline PWA.
- This does not stop a person who has access to the phone from copying or editing their own local app files.
- It does not protect locally stored records from someone who can access the device/browser profile, nor does it create a server-side authorization system.
- A client-side PIN or code cannot securely protect secrets embedded in an offline-only app.
- No application features or data were intentionally removed. First open the site online once to receive the update; after that the app remains usable offline as before.

Files: index.html, manifest.json, sw.js, icon-192.png, icon-512.png, profile-default.jpg.
