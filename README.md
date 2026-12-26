# Exter Tracker: install guide

This folder is your app. It needs to be put on a free website once, then you install it on your phone like any app. Your data stays on your phone only.

## What is in this folder
- index.html: the app itself
- sw.js: lets the app work with no internet
- manifest.webmanifest and the three icon-*.png files: the name and icon on your home screen
- .nojekyll: a small helper file for GitHub (keep it)

## Step 1: put the files online (free, about 10 minutes, easiest on a computer)
1. Create a free account at github.com.
2. Click the + at the top right, then "New repository". Name it exter-tracker. Choose Public (free hosting needs this). Click "Create repository".
3. Click "uploading an existing file". Unzip this folder, drag ALL the files into the page (including .nojekyll), then click "Commit changes".
4. Go to Settings, then Pages. Under "Branch" choose main and /(root), then Save.
5. Wait 1 to 2 minutes and refresh. GitHub shows your address: https://YOUR-USERNAME.github.io/exter-tracker/

Only the app is public. None of your expenses are in these files, they stay on your phone.

## Step 2: install on your phone
1. Open that address in Chrome on your Android phone.
2. Tap the three dots, then "Install app" (or "Add to Home screen"), then Install.
3. Open Exter Tracker from your home screen. It now works like a normal app, even with no internet.

## Step 3: bring in your 2026 history
1. Copy exter-2026-backup.json to your phone (WhatsApp to yourself, email, Drive).
2. In the app: Home, the sliders icon, "Import backup", choose the file, tap Import, then tap Restore (it asks twice).
3. Check Home and Expenses to see your data.

## Step 4: test it works offline
Turn on airplane mode and open the app. It should still load and let you add entries.

## Everyday habits
- Once a month: sliders icon, Export CSV, copy the Full backup and save it somewhere safe (Drive, email to yourself).
- Never uninstall the app or clear Chrome's site data without a backup. That erases your data.
- Always open the app from the home screen icon. Do not use a different address, as data is stored per address.

## When I send you an updated app
1. Open your repository on github.com.
2. Add file, Upload files, drop the new index.html (and sw.js if included), Commit.
3. Wait a minute, then open the app twice (the second open shows the new version).

## Optional later: a real APK file
Not needed, since the installed app already behaves like an app. If you still want a file to share: go to pwabuilder.com, enter your address, choose Android, and download the package.
