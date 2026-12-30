# Morrow

Morrow is a local-first personal assistant prototype. Open `morrow.html` in a browser to use the planner, study studio, fitness and food journal, outfit shelf, skincare checklist, cycle notes, and reminders. New users start with blank trackers. The app shell can be installed and cached for offline use after it is hosted on an HTTPS site.

## AI assistant

Choose **Connect Gemini** and paste a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey). Morrow uses Gemini's Interactions API with the `gemini-3.8-flash` model. Free-tier access and quotas depend on your Google account and region. The key stays in page memory and is cleared when the page reloads. Chat prompts and study notes you ask Morrow to process are sent to Google.

If your browser blocks AI requests from a local file, run a small server from this folder:

```powershell
py -m http.server 8765
```

Then open `http://localhost:8765/morrow.html`.

## Share it with friends

1. Create a GitHub repository. For GitHub Free, make it public.
2. Upload `morrow.html`, `manifest.webmanifest`, `morrow-icon.svg`, and `sw.js` to the repository's top level.
3. In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, then select `main` and the root folder.
4. Once GitHub Pages publishes, send friends `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/morrow.html`.
5. On a phone, open the link in the browser and use its **Add to Home Screen** or **Install app** option.

The hosted code does not include an API key. Each friend who wants AI must connect their own Gemini key. Never paste a shared key into the HTML or publish it in the repository.

## Data and reminders

Planner entries, trackers, cycle notes, and routines are saved in this browser's local storage. Each friend gets a separate set of data on their own device. Trackers are manual; this prototype does not read phone sensors, calendars, or health devices. Browser reminders work while the page is open and notifications are enabled. They are not a reliable replacement for a phone alarm or prescribed medication instructions.

The fitness area tracks movement and meals as habits. It does not create weight-loss or bulking targets.
