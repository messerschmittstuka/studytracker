# Study Tracker

A cozy, game-like study tracker that lives in a single HTML file. No build step, no dependencies, no account. Open `index.html` and start studying.

![Today screen](docs/today.png)

## Features

**Streaks and sessions**
- Daily minutes goal. The streak only counts days where you hit it.
- Streak freezes: earn one every 7-day streak (max 2). They automatically cover missed days.
- Free timer or Pomodoro, tagged by subject and optionally linked to a task.
- Manual time logging, and a GitHub-style activity heatmap.

**Scenic timer**

Calming music is generated live in the browser (dreamy pads, soft piano, or lo-fi) and plays during study sessions. The timer scene changes as your session progresses: a sunrise that crosses the sky, a night with stars and aurora, a rainy window that brightens into dawn, or a tree that grows. Optional ambient sound.

![Timer scenes](docs/scenes.png)

**Homework and tasks**
- Due dates, times, priorities, subtasks, and recurring tasks (daily, weekdays, weekly).
- Reminders at the due time, 10 minutes, 1 hour, or 1 day before.
- Week calendar view with study progress per day, exams, and one-tap rescheduling.
- Month calendar: tap any day to add events with times, multi-day spans, repeats (daily/weekly/monthly/yearly), colours, notes and reminders. Events also show in the week view and a "Coming up" card on Today.
- Study timer with 8 animated scenes (sunrise, night, rain, grow-a-tree, cosy desk, fireplace, train window, beach sunset), calming music and ambient sound. Pick the task first and the subject fills in; when you finish, it offers to tick the task off.
- Six accent colours, softer light mode and a warm dark mode, frosted bottom nav.

![Week view](docs/week.png)

**Learn**
- Flashcards with spaced repetition (Leitner boxes: 1, 2, 4, 8, 16 days).
- Subject notes with search.
- Exam countdowns with a suggested daily study amount.

**Rewards**
- XP, levels, and badges.
- A study buddy (egg → hatchling → grown-up) whose mood follows your streak.
- Confetti, sounds, and haptics. Dark mode and mobile-first layout.

It starts with seven subjects (English, Math, Science, Chinese, Geography, History, Literature), and you can rename, recolor, add or remove them.

Everything is editable: tasks, sessions, exams, cards, and subjects.

## Usage

1. Download the repo (or just `index.html` if you only want to open it locally).
2. Open it in any modern browser (Chrome, Edge, Safari, Firefox).
3. On a phone, open it from your files app or host it somewhere and add it to your home screen.

To run it from a local server instead:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Install it as an app (PWA)

The repo includes a web app manifest (`manifest.webmanifest`), a service worker (`sw.js`) and icons, so once it is served over HTTPS (for example on GitHub Pages) it can be installed and used offline:

- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** Menu → Install app
- **Desktop (Chrome/Edge):** Click the install icon in the address bar

Keep all files from this repo in the same folder. Opening `index.html` straight from disk still works, it just won't be installable. Note that browser storage is per address, so use **Export backup** / **Import backup** to move your data to the hosted version.

### Hosting on GitHub Pages (optional)

Push the repo, then go to **Settings → Pages**, choose the `main` branch and the root folder. The app is already named `index.html`, so it works as is.

## Your data

All data is stored in your browser's `localStorage`. That means:

- It stays on your device and is not sent anywhere.
- It does not sync between devices or browsers.
- Clearing site data erases it.

Use **Settings → Export backup** regularly. **Import backup** restores it on any device.

## Reminders: what they can and can't do

Reminders show up inside the app (a banner on the Today screen, with sound and vibration) and, if you allow it, as browser pop-ups. Because this is a plain web page with no server, reminders only fire **while the page is open**. Anything that came due while it was closed appears as "missed" the next time you open it. Some phones also block pop-ups for pages opened from local files.

## Tech notes

- One file: HTML, CSS and vanilla JavaScript. No frameworks, no network requests.
- Scenes are inline SVG animated with CSS. Sounds use the Web Audio API.
- Respects `prefers-reduced-motion` and `prefers-color-scheme`.

## License

MIT, see [LICENSE](LICENSE).
