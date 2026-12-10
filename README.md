<p align="center">
  <img src="landing/favicon.png" alt="SpoTracker logo" width="96" height="96">
</p>

<h1 align="center">SpoTracker</h1>

<p align="center">
  <strong>Your Spotify Wrapped, every day.</strong><br>
  SpoTracker logs every song you play on Spotify and turns it into charts you can open whenever you like.
</p>

<p align="center">
  <a href="https://github.com/andreferreira04/spoTracker/releases/latest"><img src="https://img.shields.io/github/downloads/andreferreira04/spoTracker/total?label=downloads&color=f0712c" alt="Total downloads"></a>
  <a href="https://github.com/andreferreira04/spoTracker/releases/latest"><img src="https://img.shields.io/github/v/release/andreferreira04/spoTracker?label=latest&color=f0712c" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-a39b90" alt="Windows 10 and 11">
</p>

<p align="center">
  <a href="https://github.com/andreferreira04/spoTracker/releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows-f0712c?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTAgMy40IDkuOCAydjkuNUgwek0xMSAxLjggMjQgMHYxMS40SDExek0wIDEyLjZoOS44VjIyTDAgMjAuNnpNMTEgMTIuNmgxM1YyNGwtMTMtMS44eiIvPjwvc3ZnPg==" alt="Download for Windows" height="36"></a>
  <br>
  <a href="https://www.spotracker.eu/">Website</a>
</p>

<p align="center">
  <img src="landing/screenshots/overview.png" alt="SpoTracker overview report with total listening time, top artists and listening by day of the week" width="800">
</p>

---

## What you get

- **Tracks by itself.** Every song you play on Spotify is logged in the background. It starts with Windows, so no day goes missing.
- **Visual reports.** Top artists, top tracks, listening time and the days of the week you listen most.
- **Playlist charts and artist pages.** Connect your Spotify account (optional) to rank your playlists and see your most played songs per artist.
- **Import your past history.** Load Spotify's streaming history export so your charts don't start from zero.
- **Images to share.** Weekly, monthly and yearly images, ready to post.
- **Your data stays yours.** Everything is saved on your PC. Nothing is sent to the cloud.
- **Free and open source.** No paid version, no ads, no account needed.

## Getting started

1. **Download** the installer from the [latest release](https://github.com/andreferreira04/spoTracker/releases/latest) (`SpoTrackerInstaller-x.y.z.exe`).
2. **Run it** and follow the steps, like any other program. It takes about 30 seconds.
3. **Play some music on Spotify.** SpoTracker is now running in the background, look for its icon in the system tray (bottom-right corner, it may be under the `^` arrow).
4. **Open your report** by clicking the tray icon.

That's it. SpoTracker starts with Windows from now on.

> [!NOTE]
> **Windows Defender or SmartScreen flagged it?** Small apps without a paid code-signing certificate are often flagged by Windows. Click **More info → Run anyway**. The code is all here, so you can check exactly what it does.

## Using SpoTracker

Right-click the tray icon to see the menu:

| Option | What it does |
| --- | --- |
| **Open Report** | Opens your stats in the browser (also a left-click on the icon). |
| **Generate New Report** | Rebuilds the reports with your latest plays. |
| **Settings** | Preferences, and importing your Spotify history. |
| **Clear Data…** | Deletes part or all of your listening history. |
| **Tracking** | Pauses or resumes tracking. |
| **Update** | Shows up when a new version is available. |
| **Exit** | Closes SpoTracker until the next time you log in. |

### Import your past listening history

1. Request your **Extended streaming history** in your [Spotify privacy settings](https://www.spotify.com/account/privacy/). Spotify emails you a `.zip` file (it can take a few days).
2. In SpoTracker, open **Settings → Import Spotify history (.zip)…** and choose that file.

Plays you already have are skipped, so you can import more than once safely.

## FAQ

**Is it really free?**
Yes. There is no paid version and no ads.

**Do I have to log in to Spotify?**
Not to track. Connecting your account is optional and only adds playlist charts and artist pages.

**Will it slow down my PC?**
No. It is a small background process that uses almost no CPU or memory.

**Does it count songs I played before installing it?**
Yes, if you import them. See [Import your past listening history](#import-your-past-listening-history).

**Is there a Mac version?**
Not at the moment. SpoTracker runs on Windows 10 and 11 only.

**Where is my data?**
In `Documents\SpoTracker` (for example `C:\Users\<your-user>\Documents\SpoTracker`). Your history is a plain CSV file (`music-list.csv`) next to the generated reports, so you can back it up or take it with you.

---

<details>
<summary><strong>Technical details</strong></summary>

### How it works

SpoTracker reads the title of the Spotify desktop window to know what is playing and writes each play to a local CSV file (`artist;track;seconds;date;time`). The reports are static HTML files built from that CSV by `get_stats.py`. They open from disk and work offline.

Connecting a Spotify account uses the Spotify Web API only for playlists and artist data.

### First run

On some machines Windows asks for confirmation the first time SpoTracker starts with the PC. Select **Don't ask again** and click **Yes**.

### Run from source

Requires Python 3.12+.

```bash
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt

python music-register.py                    # tray + tracker
python music-register.py --generate-report  # build the reports and exit
```

Building the installer, running the tests and publishing a release are covered in [BUILDING.md](BUILDING.md).

### Project layout

| Path | Contents |
| --- | --- |
| `music-register.py` | Entry point: tray icon and tracker. |
| `get_stats.py` | Builds the HTML reports from the CSV. |
| `spotify_import.py` | Imports Spotify's streaming history export. |
| `templates/` | Report templates. |
| `landing/` | Website ([spotracker.eu](https://www.spotracker.eu/)). |
| `SpoTracker.iss` | Inno Setup installer script. |

</details>

<p align="center">
  Made by <a href="https://github.com/andreferreira04">André Ferreira</a>
</p>
