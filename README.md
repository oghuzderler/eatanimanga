# EatAniManga

A light Windows app for AniList: your anime and manga lists, discovery, calendar, activity, forum, inbox and statistics.

## Install

1. Download [EatAniManga-Kurulum.msi](https://github.com/oghuzderler/eatanimanga/releases/latest/download/EatAniManga-Kurulum.msi) and double-click it. No administrator rights are needed; the app is installed for your account only and opens by itself.
2. Windows may warn about an unknown publisher, because the file is not signed with a certificate. Choose **More info → Run anyway** to continue.

Requires 64-bit Windows 10 or 11 and WebView2, which comes with Windows 11.

To remove it: **Settings → Apps → EatAniManga → Uninstall**.

The app starts in Turkish. To switch, open **Ayarlar → Hesap ve uygulama** and pick **English** as the language.

## Updates

The app looks for a new version when it starts and every 6 hours, downloads it quietly and installs it when you close the window. To update right away, use the button in the side bar. You can turn this off under **Settings → Account and app → Updates**.

Version 1.0.0 cannot update itself. If you have it, install the new file once by hand; your sign-in and settings are kept.

## Connect your AniList account

The app shows these steps the first time it opens. You need a Client ID, which is free and only has to be made once:

1. Sign in to AniList and open [Settings → Developer](https://anilist.co/settings/developer).
2. Create a new client. Any name will do.
3. Paste exactly this into **Redirect URL**: `http://localhost:47831/`
4. Save, copy the **ID** number into the app and sign in.

The **Client Secret** is not needed; do not share it with anyone. The sign-in lasts one year, then you sign in again.

## Your data

- Your sign-in key stays on your computer, encrypted for your Windows account (`%LOCALAPPDATA%\EatAniManga`).
- Your data is only exchanged with AniList. Updates come from GitHub, and pictures and videos in posts load from their own sites.
- The app never sees your AniList password; you sign in on AniList's own page in your browser.
- Running in the background and starting with Windows are off unless you turn them on.
- Uninstalling deletes the sign-in key and the downloaded data.
