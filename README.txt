Class Attendance PWA Version 9.0

Upload the extracted files (index.html, app.js, sw.js, manifest.webmanifest and icons/) to the ROOT of your existing GitHub Pages repository, replacing prior files. Do not upload this ZIP directly. Do not upload any student records or backups.

Version 9 changes:
- Finish Attendance closes/locks the selected attendance session; NO download.
- Reopen Attendance unlocks a closed session for corrections.
- Backup All (JSON) is the ONLY backup button, downloading all classes including open/closed status.
- Backup reminder after two days, shown when the app is open.
- Roster, attendance and exports sorted by last name, then first name and ID.
- Visible version number at bottom of screen.
- No OneDrive sharing code.

After GitHub Pages deployment, open the site online on Android, then fully close and reopen the installed PWA. The service worker uses a new cache version. Do not clear site data or uninstall the app; that may erase locally stored attendance. Make a backup before updating. If you still see an older interface, verify that GitHub has replaced index.html and app.js, and reload online before restarting the PWA.
