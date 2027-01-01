<div align="center">

<img src=".github/images/logo.svg" alt="" width="96" height="96">

# EatAniManga

**A light Windows app for [AniList](https://anilist.co).**<br>
Your anime and manga lists, airing calendar, feed and forum in one window.

[![Latest release](https://img.shields.io/github/v/release/oghuzderler/eatanimanga?label=release&color=cf4000)](https://github.com/oghuzderler/eatanimanga/releases/latest)
![Windows 10 and 11, 64-bit](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-24242b)

### [Download for Windows](https://github.com/oghuzderler/eatanimanga/releases/latest/download/EatAniManga-Setup.msi)

[Install](#install) · [Connect AniList](#connect-your-anilist-account) · [Updates](#updates) · [Privacy](#privacy) · [Changelog](CHANGELOG.md)

<br>

<img src=".github/images/home.webp" alt="Home page with shows to keep watching and upcoming episodes" width="860">

</div>

## Features

- **Lists:** filter and sort your anime and manga, and add an episode or chapter with one click.
- **Browse:** search anime, manga, characters, staff and studios with AniList's filters.
- **Calendar:** see what airs each day, for everything or only the titles on your list.
- **Community:** feed, forum, reviews, messages and notifications.
- **Statistics:** your profile numbers and a year in review.
- **Offline use:** saved pages and your lists still open without a connection, and list changes are sent when it is back.
- **Your own look:** dark, black and light themes, ten accent colours, and adjustable text, poster and side bar sizes.
- **Light by default:** closing the window ends the app, unless you let it stay in the background for notifications.

| My lists | Calendar | Settings |
| :---: | :---: | :---: |
| <img src=".github/images/library.webp" alt="Anime list shown as posters"> | <img src=".github/images/calendar.webp" alt="Episodes airing today"> | <img src=".github/images/settings.webp" alt="Theme, colour and layout settings"> |

## Install

1. Download [EatAniManga-Setup.msi](https://github.com/oghuzderler/eatanimanga/releases/latest/download/EatAniManga-Setup.msi) and open it. It installs for your Windows account only, needs no administrator rights, and starts the app when it is done.
2. [Connect your AniList account](#connect-your-anilist-account).

> [!NOTE]
> The installer has no code-signing certificate, so Windows may warn about an unknown publisher. Choose **More info → Run anyway** to continue. Each release lists the file's SHA-256 if you want to check your download.

**Requirements:** 64-bit Windows 10 or 11, and WebView2, which comes with Windows 11.

**Language:** English. Turkish is available under **Settings → Account and app**.

**Uninstall:** Windows **Settings → Apps → EatAniManga → Uninstall**. This also deletes the sign-in key and the downloaded data.

## Connect your AniList account

You need a free AniList Client ID. You make it once, and the app shows these steps the first time it opens.

1. Sign in to AniList and open [Settings → Developer](https://anilist.co/settings/developer).
2. Create a new client. Any name will do.
3. Paste exactly this into **Redirect URL**:
   ```text
   http://localhost:47831/
   ```
4. Save, copy the **ID** number into the app and sign in.

The **Client Secret** is not needed; do not share it with anyone. The sign-in lasts one year, then you sign in again.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> | Search anime, manga and commands |
| <kbd>Ctrl</kbd> + <kbd>B</kbd> | Switch the side bar between wide and slim |
| <kbd>Ctrl</kbd> + <kbd>+</kbd> / <kbd>−</kbd> | Make text and buttons larger or smaller |

## Updates

The app looks for a new version when it starts and every 6 hours, downloads it quietly and installs it when you close the window. To update right away, use the button in the side bar. Every update is checked against a signature before it is installed.

You can turn this off under **Settings → Account and app → Updates**.

<details>
<summary>Updating from version 1.0.0</summary>

Version 1.0.0 cannot update itself. Install the new file once by hand; your sign-in and settings are kept.

</details>

## Privacy

- You sign in on AniList's own page in your browser. The app never sees your password.
- Your sign-in key stays on your computer, encrypted for your Windows account, in `%LOCALAPPDATA%\EatAniManga`.
- Your data is only exchanged with AniList. Updates come from GitHub, and pictures and videos in posts load from their own sites.
- Running in the background and starting with Windows are off unless you turn them on.

## Help

Found a problem or have an idea? [Open an issue](https://github.com/oghuzderler/eatanimanga/issues/new/choose). For problems, include the log from **Settings → Status → Problem log**; your sign-in is not in it.

This repository hosts the releases and documentation. The source code is not published here.

---

<sub>EatAniManga is an unofficial app and is not affiliated with AniList. Cover art in the screenshots belongs to its respective owners.</sub>
