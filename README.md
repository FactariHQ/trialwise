# Trialwise (working name)

ACT's own offline discrete-trial teaching (DTT) app. It's a plain static web app with no build step and no server. Open `index.html`, or host the folder on any HTTPS static host (GitHub Pages works) to make it installable and usable offline.

## What it does
- **Program types:** Receptive ID and Matching, both scored automatically when the learner taps. Labeling (tact) and Intraverbal, where the therapist scores each trial.
- **Token board and breaks:** a token board built into every session. A full board opens a reinforcer choice and a break timer.
- **On-screen prompt hierarchy:** Full, then Highlight, then Point, then Independent. Errorless, most-to-least and least-to-most starting points.
- **Automatic prompt fading:** one step less help after a session with no errors, and one step more if accuracy drops below 50%. A miss earns a transfer trial with extra help later in the same session.
- **Mastery rules:** set as X% independent across N sessions. A mastered target moves to maintenance and the next queued target starts on its own. Maintenance targets are mixed in at a set percentage and go back to training after two sessions in a row below criterion.
- **Error correction:** a neutral response, then the trial is shown again with the answer highlighted (not scored).
- **IOA:** a second observer scores on the same screen, and trial-by-trial agreement appears in the summary and data table.
- **Data:** a graph per program or target with a mastery line and mastery markers. CSV export of every trial, print or save as PDF, and a JSON backup and restore.
- **Privacy:** learners are identified by codes only, and data stays in the browser's local storage. Nothing is sent anywhere.
- **Pictures:** a built-in emoji library of about 250 items in 15 categories, plus uploaded photos (resized to 320px).

## Files
- `index.html`: the whole app
- `sw.js`, `manifest.json`, `icon.svg`: offline caching and install support (active when served over HTTPS)
