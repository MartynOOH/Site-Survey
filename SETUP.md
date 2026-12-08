# MPN Site Survey: setup guide

A phone web app that saves GPS, photos and a description for each site. It uploads the photos to Dropbox (GPS written into each JPEG, coordinates in each file name, plus a JSON record) and adds one row per survey to an Excel log in the same Dropbox folder.

Setup takes about 30 minutes, done once by one person (the admin). After that, each surveyor needs about 2 minutes.

---

## 1. Create the shared Dropbox folder

1. In Dropbox, create a folder, for example **`MPN Site Surveys`**.
2. Share it with each surveyor's Dropbox account and give them **edit** rights.
3. **Every surveyor must see the folder at the same path.** For most people that is the top level of their Dropbox. If MPN uses a Dropbox **team** account with a team space, make it a **team folder** instead. Otherwise it ends up inside each person's own member folder, the paths differ, and uploads split across folders.

You don't need to create the Excel file. The app creates `Site_Survey_Log.xlsx` on the first upload.

## 2. Create the Dropbox app (this is the connection, not something you install)

1. Go to **https://www.dropbox.com/developers/apps** and choose **Create app**.
2. Choose **Scoped access**, then **Full Dropbox**. Don't choose "App folder": with that option each person's uploads land in their own private folder and the team never shares one log.
3. Name it, for example `MPN Site Survey`.
4. **Permissions** tab: tick `account_info.read`, `files.metadata.read`, `files.content.read` and `files.content.write`, then press **Submit**.
5. **Settings** tab:
   - **OAuth 2 → Redirect URIs**: add your GitHub Pages address from step 3, exactly as written, including the trailing slash, e.g. `https://mpn-surveys.github.io/site-survey/`
   - **Allow public clients (Implicit Grant & PKCE)**: set to **Allow**.
   - **Development users**: press **Enable additional users**. Until you do this, only you can connect. A development-status app takes a limited number of users, plenty for 2–5 people, so you don't need to apply for production.
   - Copy the **App key**. Ignore the App secret: the app never uses it.

## 3. Host the app on GitHub Pages (free)

1. Create a GitHub account (an organisation account such as `mpn-surveys` is tidier than a personal one).
2. Create a new **public** repository, e.g. `site-survey`. Free Pages hosting needs a public repo. That's fine here: the code contains no secrets, and no survey data ever goes to GitHub.
3. Before uploading, open `index.html` and fill in the `CONFIG` block near the top of the script:
   ```js
   const CONFIG = {
     appKey: 'your-app-key-here',
     folder: '/MPN Site Surveys',
     excelName: 'Site_Survey_Log.xlsx'
   };
   ```
4. Upload all files: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
5. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
6. After about a minute the site is live at `https://<account>.github.io/site-survey/`. Make sure this is the exact address you entered as the Redirect URI in step 2.

## 4. Each surveyor (2 minutes)

1. Open the link in **Safari** (iPhone) or **Chrome** (Android).
2. iPhone: **Share → Add to Home Screen**. Android: **⋮ → Add to Home screen / Install app**.
3. Open the app from the home screen, go to **Settings**, enter your name and press **Connect Dropbox**.
4. Allow **Location** and **Camera** when the phone asks.

If Connect opens Dropbox but doesn't return you to the app (this can happen on iPhone home-screen apps), use **"Use a code instead"** under the Connect button.

---

## What lands in Dropbox

```
MPN Site Surveys/
├── Site_Survey_Log.xlsx                      ← one row per survey
└── Photos/
    └── 2026-12-08_DHCM-014-Al-Barsha_x7Qa/   ← one folder per survey
        ├── DHCM-014-Al-Barsha_20261208-174210_25.204850N_55.270780E_01.jpg
        ├── DHCM-014-Al-Barsha_20261208-174210_25.204850N_55.270780E_02.jpg
        └── DHCM-014-Al-Barsha_20261208-174210_survey.json
```

- **Photo file names** contain the site, the local date and time, the coordinates and a sequence number, so they still make sense after being moved or emailed.
- **Photo metadata (EXIF)**: GPS latitude, longitude and altitude, the GPS time, the description (site | type | notes), and the surveyor as Artist. Windows, macOS Photos, Google Photos and Dropbox all read this.
- **Excel columns**: Survey ID, Date, Time, Surveyor, Site, Site type, Latitude, Longitude, GPS accuracy (m), Altitude, Map link (clickable), Description, Photo count, Photo files, Dropbox folder, Submitted (UTC).

## Rules for the Excel log (important)

The app rewrites the log every time it adds a row. That means:

1. **Treat `Site_Survey_Log.xlsx` as read-only.** Don't add formatting, colours, extra sheets or formulas to it: formatting is not kept when the app rewrites the file. Do your reporting in a **separate workbook** that pulls from the log (Excel → Data → Get Data → From Workbook, or Power Query).
2. **Don't leave it open in desktop Excel while people are surveying.** If you edit and save it while the app is writing, the Dropbox desktop app may create a "conflicted copy".
3. Two surveyors saving at the same moment is handled: the app spots the clash, re-reads the file and retries, so no row is lost.

## Offline use

Every survey is saved on the phone first, then uploaded. With no signal the app keeps working: surveys wait in the **Queue** tab and upload automatically when signal returns or the app is reopened. Don't delete the app or clear Safari data while the queue is not empty.

## Updating the app

Edit the files in GitHub. In `sw.js`, change `VERSION` (e.g. `mpn-survey-v2`) so phones fetch the new copy. Phones update the next time the app is opened online, sometimes only on the second open.

## Troubleshooting

| Symptom | Fix |
|---|---|
| "redirect_uri mismatch" | The Redirect URI in the Dropbox console must exactly match the address shown in the app under Settings, trailing slash included. |
| Only the admin can connect | In the Dropbox console, press "Enable additional users". |
| "Folder not found" after connecting | The shared folder isn't in that person's Dropbox, or it sits at a different path. See step 1. |
| No GPS / poor accuracy | Allow Location for the site (iPhone: Settings → Privacy → Location Services → Safari Websites → While Using). Accuracy is poor indoors; stand outside for 10–20 s. |
| Uploads stuck in Queue with "sign-in expired" | Settings → Connect Dropbox again. Queued surveys are kept. |
