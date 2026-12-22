SHANKAR STORE MONEY DESK — PWA

Files:
- index.html: complete app
- manifest.json: install metadata
- sw.js: service worker for offline app shell
- icon-192.png / icon-512.png: app icons
- icon.svg: browser icon

Deploy:
1. Create a public GitHub repository named shankar-store-money.
2. Upload all files from this folder to the repository root.
3. Repository Settings → Pages → Deploy from branch → main → /(root) → Save.
4. Open https://YOUR-USERNAME.github.io/shankar-store-money/ in Chrome.
5. Use Chrome menu ⋮ → Install app / Add to Home screen.

Setup:
- Open Settings and enter your real UPI ID and payee name.
- Export backups regularly. Records are stored locally in the browser on this device.

Important:
- This app does not connect to your bank or verify UPI payments.
- QR generation uses an internet QR image service; the rest of the app shell and local records work offline after first load.
- Always verify payment in your bank/UPI app before recording it.
- This is a local single-device ledger, not multi-device cloud sync or accounting/tax software.
