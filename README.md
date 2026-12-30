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

This GitHub repository is private. A friend can get repository access if you invite their GitHub account from **Settings → Collaborators**. That lets them see the app source, but does not create a public app link.

To share a copy without granting repository access, send `morrow-share-bundle.zip`. They can open `morrow.html` locally, or run the local server command above. Their plans and trackers stay in their own browser. Each friend who wants AI must connect their own Gemini key. Never paste a shared key into the HTML or publish it in the repository.

GitHub Pages would publish a hosted app and can make it publicly reachable. Keep it off unless you decide you want that public link.

## Data and reminders

Planner entries, trackers, cycle notes, and routines are saved in this browser's local storage. Each friend gets a separate set of data on their own device. Trackers are manual; this prototype does not read phone sensors, calendars, or health devices. Browser reminders work while the page is open and notifications are enabled. They are not a reliable replacement for a phone alarm or prescribed medication instructions.

The fitness area tracks movement and meals as habits. It does not create weight-loss or bulking targets.
