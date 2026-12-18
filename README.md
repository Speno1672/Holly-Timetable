# Holly's Timetable

A phone app for Holly's college timetable. It shows where she is now, every lesson and free from 9:00 to 16:00, and the room and teacher for each lesson.

## Files

| File | What it does |
|---|---|
| `index.html` | The app itself (timetable data is near the top of the script) |
| `manifest.json` | Lets phones install it as an app (name, colours, icons) |
| `sw.js` | Saves the app on the phone so it opens with no signal |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons for Android |
| `apple-touch-icon.png` | App icon for iPhone |

## Put it on GitHub

1. On GitHub, click **New repository**. Name it `hollys-timetable`, set it to **Public**, and click **Create repository**.
2. Click **uploading an existing file**. Drag in all the files from this folder (not the folder itself), then click **Commit changes**.
3. Go to **Settings > Pages**. Under **Branch**, pick `main` and `/ (root)`, then click **Save**.
4. Wait a minute or two, then refresh the page. The link appears at the top:
   `https://YOUR-USERNAME.github.io/hollys-timetable/`

## Install it on Holly's phone

**iPhone (Safari):** open the link, tap the **Share** button, then **Add to Home Screen**, then **Add**.

**Android (Chrome):** open the link, tap the **⋮** menu, then **Install app** (or **Add to Home screen**).

Open it once with signal. After that it works offline too.

## Changing the timetable

1. Open `index.html` and find `const LESSONS = [` near the top of the script.
2. Each lesson is one line. `day` is 0 for Monday up to 4 for Friday, and times are 24-hour, like `"13:30"`.
3. Open `sw.js` and change `const VERSION = "v1";` to `"v2"` (then `"v3"` next time, and so on). This tells phones to get the new copy.
4. Upload both changed files to the repository. Holly's app updates the next time she opens it with signal (it may take two opens).

If a lesson is typed wrong, the app leaves it out and shows a message saying what to fix, instead of breaking.

## Test mode

Add `?test` to the end of the link (`.../hollys-timetable/?test`) to show a panel where you can pretend it's any day and time. Holly's installed app doesn't show it.
