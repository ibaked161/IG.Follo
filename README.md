# IG.Follo

A private, local-first tracker for your Instagram followers. Import your official Instagram data export, see who started following you, who is no longer on your list, and who doesn't follow you back. Everything runs in your browser. There is no login, no server and no tracking.

**Live app:** https://ibaked161.github.io/IG.Follo/

> IG.Follo is an independent hobby project. It is not affiliated with, endorsed by, or connected to Instagram or Meta.

## Features

- **Dashboard** with follower count, following count, new followers, missing followers, a follower trend chart (selectable time range), a follow-back ring and the latest changes.
- **Follower and Following lists** with search, sorting (name, date), status filter, favorites and CSV export. Your sort choice is remembered per tab.
- **Change detection** between two imports: new followers, followers no longer on the list, newly followed accounts, accounts you no longer follow.
- **Follow-back analysis:** mutual follows, accounts that don't follow you back, accounts you don't follow back.
- **Statistics:** follow-back rate, followers per followed account, growth per month, busiest day, weekday and hour, average follow duration, oldest and newest followers, who followed first.
- **Import history** with a chart over all your imports.
- **ZIP import:** select the ZIP file from Instagram directly, no need to unpack it. Unpacked JSON files work too.
- **Automatic saving** on your device, plus an optional backup file (export and restore).
- **Dark and light theme**, swipe between tabs, smooth transitions.
- **Installable** on your phone's home screen as a web app (PWA-style) and works offline after the first load.

## Honest by design

The Instagram export only contains the current lists. It does not say *why* an account is missing. That is why IG.Follo never claims that someone "unfollowed you":

- Accounts that disappeared from your follower list are shown as **"not in list anymore"** and marked **unclear**. The reason can be an unfollow, a deleted, deactivated or blocked account, or an incomplete export.
- If an export looks incomplete (for example a missing `followers_2.json` or a sudden large change in list size), changes are marked as **unclear**.
- The first import has nothing to compare with, so no changes are shown until you import a second export.
- Profile pictures, private/public status and **profile visitors are not part of the export**. IG.Follo cannot show who viewed your profile. Be careful with apps that promise this.

## How to use

1. **Request your data from Instagram** (menu names may differ by app version):
   - Instagram app → Profile → Menu → **Accounts Center** (Konto-Center)
   - Your information and permissions → **Download your information**
   - Choose your account → **Some of your information** → **Followers and following**
   - Download to device, date range **All time**, format **JSON** (not HTML)
   - Submit the request and wait for Instagram's notification (minutes to days).
2. Open IG.Follo and tap the upload button, then select the **ZIP file** (or `followers_1.json`, further `followers_N.json` files and `following.json`).
3. Repeat the export and import regularly. From the second import on, IG.Follo shows what changed.

### Add to your iPhone home screen

Open the app in Safari → Share → **Add to Home Screen**. The installed app has its own storage, separate from Safari. Import your data again inside the installed app (or restore a backup file).

## Privacy

- All data is processed and stored **only on your device** (IndexedDB, with a copy in local storage as a fallback).
- Only usernames and, if present in the export, timestamps of the follower and following lists are used.
- No passwords, no Instagram login, no scraping, no analytics, no cookies, no network requests with your data.
- Clearing website data in your browser, or removing the home screen app, deletes your saved analyses. Use **Settings → Export backup** if you want to keep them.
- Profile links open Instagram only when you tap them.

**Please never upload your Instagram export to a public repository.** This repository contains only the app itself and fictional demo data.

## Tech

- A single `index.html` file with plain HTML, CSS and JavaScript. No framework, no build step, no external requests.
- Fonts (DM Sans and Space Grotesk, SIL Open Font License) are embedded in the file.
- Icon shapes are adapted from [Lucide](https://lucide.dev) (ISC License).
- The ZIP file is read in the browser using the built-in `DecompressionStream`, so a recent browser is needed (iOS 16.4 or newer).

## Hosting your own copy

1. Fork or create a repository and add `index.html` to the root.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. Open `https://<your-username>.github.io/<repository>/`.

GitHub Pages on a free account requires a public repository. Your Instagram data stays on your own device either way.

## Limitations

- No profile pictures, private/public status, or profile visitors (not in the export).
- Time statistics use the timestamps from the export and your device's time zone. They only count accounts that are still in your lists.
- Data between devices or browsers is not synced. Use the backup file to move your data.
- The structure of Instagram's export can change at any time and may require an update of the importer.
