MONGOL DERBY TRAINING APP — FIXED WEBSITE PACKAGE

This ZIP contains the website files. A ZIP file itself is NOT a website and cannot be opened as an installed iPhone app. First extract/unzip it, then publish the CONTENTS to a static web host.

FILES (keep this structure):
- index.html
- manifest.webmanifest
- sw.js
- icons/icon-192.png
- icons/icon-512.png

EASIEST PUBLISH METHOD (GitHub Pages, free):
1. On a computer, sign in to https://github.com and create a NEW public repository.
2. Open the repository and choose Add file > Upload files.
3. IMPORTANT: extract this ZIP on your computer first. Upload the files INSIDE the extracted folder, not the ZIP file itself.
4. Keep the icons folder and its two PNG files in that exact folder structure.
5. Commit the upload.
6. Open repository Settings > Pages. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
7. Wait for GitHub Pages to publish. The website address will look like https://YOUR-USERNAME.github.io/REPOSITORY-NAME/
8. Open that HTTPS address in Safari on your iPhone. Tap Share > Add to Home Screen > Add.

IMPORTANT TROUBLESHOOTING:
- Do not try to open the ZIP as a website.
- Do not upload only index.html; the manifest and icons are needed for installation, and sw.js enables offline caching.
- If GitHub Pages shows a 404, check that index.html is in the repository ROOT (not inside an extra nested folder) and Pages is set to main / (root).
- After updating files, refresh the published website. If an older version remains cached, close the installed app and reload the website in Safari.

APP DATA:
Training logs and checklists are stored in this browser on this device. Export your ride data from Progress regularly. Clearing Safari website data may erase local app data. There is no cloud sync.
