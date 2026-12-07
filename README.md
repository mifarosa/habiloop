# Habiloop

Interval habit tracker (PWA). Instead of a daily streak, every habit has a window: choose **every how many days** and a **tolerance**, and the app works out the ideal day and the last day from when you last did it. When the day comes, it asks "did you do it?".

Example: litter box, every 3 days, 1 day tolerance. Clean it on Wednesday:

| Day | State |
| --- | --- |
| Thursday, Friday | 🟢 Relaxed |
| Saturday | 🟡 Ideal day |
| Sunday | 🔴 Last day |
| Monday | ⛔ Overdue |

## Features
- Habits sorted by urgency, with a one-tap **Done** button and **Another day** (pick any of the last 14 days).
- A **Daily** tab for habits that repeat every day: a checklist that starts over each day (undone first, done below with a tick, "2/5 done today"). Today keeps the longer rhythms and shows one summary line for the dailies.
- **Repeat** shortcuts when adding a habit: daily, weekly, every 2 weeks, monthly (30 days). They just fill in the interval, so any number of days still works.
- The calendar flags the days a job is due in the month grid. Tap any day, also a future one, to see what is scheduled then (ideal day or last day), or what was logged.
- "It's time" prompt once a day after the reminder time; optional browser notifications while the app is open or in the background.
- **Keep it relaxed** (per habit, ticked by default for daily): a late habit never turns red and gets no "overdue" reminders; it stays due, shows "Last: N days ago" and is listed in the day's notification. Good for things like reading; leave it unticked to build a habit (late turns red and is reminded).
- **Green on the day it is due**, with a smile in the ring, or an emoji you pick for the habit (yellow only once it slips past that day).
- **Notes** per habit and day (200 characters), from the detail sheet or the calendar. A note can be **carried to the next time**: it keeps showing on every later day until you change or turn it off, and is stored once, not copied. Notes and emoji sync encrypted with the habit and are part of the JSON backup.
- On-time rate (share of cycles done by the last day) instead of a streak.
- Interval suggestion after 5+ entries when your real rhythm differs.
- Calendar with a log per day, history editing, JSON backup and restore.
- Paper-and-ink UI with progress rings: light/dark/system theme, five accent colors, Turkish and English.
- Delete a habit from its detail sheet; "Delete all data" in settings.
- Notifications with a "Done" action on the notification itself. On their own they arrive while the app is open or in the background. With the optional **home notification server** (`server/`, installs with one command) they also arrive when the app is closed.
- Data stays on the device (localStorage) unless you turn on the optional Google sync. Works offline, installable on Android and iOS.
- Optional Google sync: sign in, set a sync password, and habits are encrypted in the browser (AES-256-GCM, PBKDF2) before they go to Firestore, so the server only stores ciphertext.

## Run
No build step. Serve the folder with any static server, for example `python -m http.server`, and open http://localhost:8000.

Tests (Node 20+, no install needed): `node --test "tests/*.test.mjs"` for the habit logic, `cd server && npm test` for the notification server.

## Sync setup
Sync is off until a Firebase project is configured; with an empty `js/firebase-config.js` the account section stays hidden.

1. Create a Firebase project and add a **Web app**.
2. **Authentication → Sign-in method**: enable **Google**.
3. **Authentication → Settings → Authorized domains**: add `habiloop.mifarosa.com` (and `localhost` for testing). Subdomains are not covered by `mifarosa.com`, so list it exactly.
4. **Firestore Database**: create it, then paste `firestore.rules` into **Rules** and publish.
5. Put the web app's config values into `js/firebase-config.js`. They are public by design; access is enforced by sign-in and the rules.

Habits are merged one by one (the newer edit wins) and deletions travel as tombstones.

**Security question.** "Forgot password" deletes the cloud copy (the habits are encrypted with the password, so nobody can recover them without it). To keep that from happening by accident, the app asks for a question and answer when sync is first set up, and asks it again before offering the deletion. Five wrong answers lock it for 15 minutes. The answer does not unlock the data; only the password does. It is stored as a salted PBKDF2 hash, the question as plain text so it can be shown to someone who cannot unlock. Accounts made before this get asked on their next unlock (they can say "not now"), and **Settings > Account > Security question** sets it (that row disappears once a question exists, so it is not shown again). Changing the password asks the question first. An account that never set one has to sign in with Google again and type its e-mail and the word `DELETE` (`SİL`). This gate lives in the app: the owner of the Google account can always delete their own data in Firestore, so it guards against accidents and a borrowed unlocked browser, not against someone who owns the account. After updating, paste `firestore.rules` into Firestore **Rules** and publish it again (it now allows the `q` and `qa` fields), otherwise saving the question fails with "Access denied".

The habits are encrypted with a random data key; the sync password only locks that key. **Settings > Change password** re-locks the same key with a new password: no habit is re-encrypted or deleted, and devices that are already signed in keep working. Only "Forgot password" (no signed-in device left) wipes the cloud copy and re-uploads from a device that still has the habits.

## Server notifications (optional)
A small Node service in `server/` runs on an always-on machine and sends the reminders as Web Push. Habit data stays
encrypted: the app prepares a list of "send this at that time" reminders per device and the service only sends them.
Everything due on a day comes as **one notification** (a count in the title, one line per habit; a lone habit keeps its own text and the Done button), sent at the day's earliest reminder time. Setup is one command, see [`server/README.md`](server/README.md). Then paste the server's public key into `js/push-config.js`.

## Files
| File | Purpose |
| --- | --- |
| `js/schedule.js` | Window, on-time rate, interval suggestion and "up next" logic (pure functions, tested in `tests/`) |
| `js/app.js` | UI: habits, calendar, settings, prompts |
| `js/i18n.js` | Turkish and English strings |
| `js/sync.js`, `js/sync-core.js`, `js/firebase-config.js` | Optional Google sync: Firebase wiring, encryption and merge, config |
| `firestore.rules` | Firestore security rules for the sync data and push subscriptions |
| `server/` | Home notification server (Node, Web Push) and its installer |
| `js/push-config.js` | Public VAPID key of the notification server |
| `sw.js` | Service worker (bump `CACHE` on every release) |
