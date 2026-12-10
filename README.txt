MAHARATHI STUDENT MANAGEMENT — ANDROID PWA PACKAGE

CONTENTS
- index.html: existing attendance/fee app, prepared for PWA use
- manifest.webmanifest: Android install information
- sw.js: offline app-shell cache
- icons/: app icons

RECOMMENDED HOSTING FOR PRIVATE ACCESS
Use Cloudflare Pages for static hosting and Cloudflare Access to require sign-in before anyone can open the site. Cloudflare Access has a free tier for up to 50 users. For this single-admin app, configure an allow policy for only your own email address.

DEPLOYMENT OUTLINE
1. Create/sign in to a Cloudflare account.
2. Create a Pages project and upload/deploy the extracted folder containing index.html, manifest.webmanifest, sw.js and icons/.
3. Keep the generated project.pages.dev address unchanged after deployment. The browser database belongs to that exact website origin.
4. In the Pages project settings, enable the Access policy for the project. Cloudflare's current Pages instructions require enabling Access for the pages.dev production hostname as well as preview deployments; follow the official steps linked below.
5. In Cloudflare Zero Trust > Access > Applications, edit the Pages application and set an Allow policy for only your own email address. Choose an email one-time PIN or another sign-in method available in your account.
6. Test the website in a private/incognito browser window. It should ask for authentication before showing the app.
7. Open the HTTPS website on Android using Chrome while online once, sign in, and wait for the app to finish loading.
8. Use the Install button shown by Chrome/the app, or Chrome menu > Install app / Add to Home screen.

OFFICIAL GUIDES
Cloudflare Pages known issues / securing the pages.dev hostname:
https://developers.cloudflare.com/pages/platform/known-issues/
Cloudflare Access free plan:
https://www.cloudflare.com/en-in/products/access/

IMPORTANT DATA MIGRATION
The current app uses IndexedDB. The old file:// copy and the new https:// website have separate browser storage. Data will NOT move automatically.
1. On the Android device, open the OLD app and use Backup & Restore > Backup.
2. Keep the downloaded JSON backup file safe.
3. Open the NEW hosted website on the same Android device and complete sign-in.
4. Use Backup & Restore > Restore and select the JSON file.
5. Check student names, attendance and payments before continuing regular use.

STORAGE AND PRIVACY
- This package keeps using IndexedDB; it does not yet synchronise data to a cloud database.
- Records stay in browser storage for this website on this device. Cloudflare Access protects entry to the website; it does not synchronise the IndexedDB records.
- Installing the app does not create a second database; the installed app uses the same website-origin storage.
- Do not clear Chrome site data for this website unless you have a current backup.
- Make regular JSON backups. Browser storage persistence is requested where supported, but it is not a substitute for backups.
- To access the same records on another device, a later cloud-sync feature will be needed, or restore a backup manually.
