# Binu Tracker v2 - build the APK with GitHub

1. Create a NEW GitHub repository (e.g. `binu-tracker`).
2. Upload EVERYTHING from this folder, keeping the folders: `www`, `icons` and the hidden `.github/workflows`.
   (Easiest: unzip, then drag all files and folders into the repo's "Upload files" page. If the hidden
   `.github` folder is skipped, create the file `.github/workflows/build-apk.yml` with "Add file -> Create new file".)
3. Open the repo -> **Actions** -> **Build Android APK** -> **Run workflow** (it also runs on every push).
4. When it turns green (about 5 min), open the run and download **binu-tracker-apk** under *Artifacts*. Unzip it to get `app-debug.apk`.
5. Copy the APK to your phone, allow "Install unknown apps", and install.

Edit `www/index.html` to change the app, commit, and a new APK is built automatically.
