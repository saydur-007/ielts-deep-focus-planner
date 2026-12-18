# IELTS Deep Focus Planner

A responsive, single-page IELTS study planner for a **Band 7.0** target with a grammar and vocabulary focus. It provides a deep-focus schedule from **19 December 2026 to 29 January 2027** (Dhaka time), ahead of the **30 January 2027** exam, with two full mock tests every week, task tracking, diagnostic priorities, practice-score history, an IELTS error log, calendar navigation, offline storage, JSON backups, and optional Firebase synchronization across browsers and devices.



## Live site

[Open the IELTS Deep Focus Planner](https://saydur-007.github.io/ielts-deep-focus-planner/)

## Features

- **Now bar**: the task you should be doing right now (Dhaka time), with a live countdown, catch-up prompts for late tasks, and the time left shown in the browser tab
- **Focus mode**: one task full screen with a countdown timer, pause, +5 min and Done; the screen stays awake and the timer survives a refresh
- **Reminders** (tab must stay open): a notification and chime 10 minutes before each session and when each task starts, a wrap-up warning, and a reminder the evening before each mock
- **Alert banners**: register for the real mocks (cannot be dismissed until done), mock tomorrow, and yesterday's unfinished tasks
- **Focus layout** (default): shows only today's plan; switch to the full planner from the header
- Structured daily Listening, Reading, Writing, Speaking, Grammar, Vocabulary, Mock, and Review tasks
- Morning and evening study blocks
- Required-task progress, weekly completion rate, streak, and days remaining
- Baseline diagnostic and editable module priorities
- Estimated IELTS score tracker and trend display
- Structured central Error Log with filters and review status
- December 2026–January 2027 calendar
- Move or skip unfinished tasks without overloading normal study days
- Local offline persistence through `localStorage`
- Export and import of planner data as JSON
- Secure Firebase Authentication and Firestore synchronization
- Responsive layout suitable for desktop, mobile, and a Notion embed

## Technology

The application is contained in [`index.html`](./index.html) and uses:

- HTML, CSS, and vanilla JavaScript
- Firebase Authentication with email and password
- Cloud Firestore for cross-device synchronization
- Firebase browser modules loaded from Google's CDN
- GitHub Pages for hosting

No package installation or build step is required.

## Study schedule

| Block | Time | What happens |
| --- | --- | --- |
| Restart (Sat 19 Dec) | Holiday routine | Fresh start after being sick: 10MS Writing Task 2 videos 1–8 with hand-written notes |
| Morning (Sun–Thu) | 6:00–7:30 AM (90 minutes) | Reading 30 min → word meanings 30 min → speaking 30 min |
| On the go | Office journey | 20-minute listening |
| Fri / Sat / holidays | 6:00–7:30 AM · 8:00–11:00 AM · 6:00–10:00 PM | Morning session · **full mock** · evening session (marking, fixing, grammar, new words) |
| Government holidays | Same as Fri/Sat | Christmas 25 Dec (diagnostic mock) · Shab-e-Barat 24 Jan (final mock) |
| Evening (Sun–Thu) | 6:00–10:00 PM (240 minutes) | One deep topic (max two: topic + grammar), 15-minute recap · regular Mondays: 1-hour YouTube strategy session |

| Dates | Phase |
| --- | --- |
| 19–24 Dec | Finish the 10MS course: Writing Task 2 (19–20 Dec), then 23 Reading videos (21–24 Dec) |
| 25–30 Dec | Diagnostic mock on Fri 25 Dec, then the grammar and vocabulary sprint on 26–29 Dec |
| 31 Dec–2 Jan | Real mock #1 at the exam centre (Thu 31 Dec), full analysis on 1 Jan, mock on Sat 2 Jan |
| 3–27 Jan | Band 7 push: advanced grammar and topic vocabulary; mocks every Fri/Sat; final mock on 24 Jan |
| 28–29 Jan | Light review and exam preparation |

Real mock tests at the exam centre: **Thursday 31 December 2026** and **Monday 11 January 2027**, 5:00–8:00 PM, no evening session that day (register via the Google Form 3 days before). Emoji: [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji) (MIT).

The week-by-week grammar and vocabulary plan is in [STUDY_PLAN.md](STUDY_PLAN.md).

Unfinished high-priority tasks can be moved into free Friday/Saturday daytime slots.

## Architecture

The application runs in the browser. GitHub Pages serves `index.html`, which contains the interface, schedule generation, task tracking, storage, and cloud synchronization logic.

```mermaid
flowchart TD
    Hosting[GitHub Pages] -->|Serves index.html| UI
    subgraph Browser[Browser · HTML, CSS, and vanilla JavaScript]
        UI[Daily plan, calendar, progress, scores, and error log]
        Logic[Schedule generation and task management]
        Data[State and synchronization]
        Local[(localStorage)]
        JSON[JSON backup files]
        UI <--> Logic
        Logic <--> Data
        Data <-->|Local saving and loading| Local
        Data <-->|Import and export| JSON
    end
    UI <-->|Email and password sign-in| Auth[Firebase Authentication]
    Auth -.->|User identity for cloud access| Data
    Data <-->|Authenticated cloud sync| Firestore[(Cloud Firestore)]
    Other[Another signed-in browser or device] <-->|Same account| Firestore
```

| Component | Responsibility |
| --- | --- |
| Interface | Displays study blocks, tasks, calendar, progress, scores, and the Error Log. |
| Planner logic | Generates dated plans, adjusts weekday task blocks, and finds space for catch-up work. |
| Local persistence | Saves progress and user-entered data in browser `localStorage`. |
| JSON backups | Exports and restores planner data manually. |
| Firebase Authentication | Signs users in with email and password for cloud access. |
| Cloud Firestore | Stores account-specific planner state at `users/{userId}/planner/state`. |

Task changes update local state and storage, then schedule a cloud save when signed in. A Firestore listener receives changes from other devices. Synchronization compares state timestamps; newer state replaces older state, with an initial merge for existing local data without a sync timestamp. Simultaneous edits on multiple devices can overwrite older changes because ongoing synchronization operates on the whole planner state.

![IELTS Deep Focus Planner architecture](assets/architecture.png)

## Run locally

Opening `index.html` directly works for most offline features. For reliable browser-module loading, run a small local web server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Firebase setup

The Firebase project configuration is included in `index.html`. Complete the following console setup before using cloud synchronization.

### 1. Enable authentication

In Firebase Console:

1. Open **Authentication → Sign-in method**.
2. Add **Email/Password**.
3. Enable the first Email/Password option and save it.
4. Open **Authentication → Users** and create the account that will be used on every device.

Google sign-in is not required by the current application.

### 2. Add authorized domains

Open **Authentication → Settings → Authorized domains** and add:

```text
saydur-007.github.io
```

Add `localhost` as well if it is not already listed and local authentication testing is needed.

### 3. Create Firestore

1. Open **Firestore Database**.
2. Create a **Standard edition** database.
3. Keep the database ID as `(default)`.
4. Choose an appropriate nearby region.
5. Select **Production mode**.

### 4. Publish security rules

Open the Firestore **Rules** tab and publish:

```text
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/planner/{documentId} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
  }
}
```

The application stores each account's state at:

```text
users/{userId}/planner/state
```

Do not manually create this document. It is created automatically after the first successful sign-in and synchronization.

## Deploy to GitHub Pages

Commit and push the site:

```bash
git add index.html README.md
git commit -m "Add Firebase cloud synchronization and documentation"
git push origin main
```

In the GitHub repository, open **Settings → Pages**, select **Deploy from a branch**, and use the `main` branch and `/ (root)` directory. GitHub Pages may take a few minutes to publish an update.

## Use cloud synchronization

1. Open the deployed planner.
2. Sign in from the **Cloud sync** panel using the Firebase email and password.
3. Wait for the status to report that the planner is synchronized.
4. Sign in with the same account on each additional browser, device, and Notion embed.

The synchronized state includes checkmarks, diagnostic results, priorities, practice scores, Error Log entries, moved tasks, and skipped tasks. Local storage remains available when the network is offline, and changes synchronize again after reconnection.

Each browser context may require its own initial sign-in. A Notion embed may also keep a separate login session because it runs inside an iframe, but it reads and writes the same Firestore data after authentication.

## Embed in Notion

1. Copy the GitHub Pages URL.
2. In Notion, type `/embed`.
3. Paste the URL and select **Embed link**.
4. Resize the embed as needed.
5. Sign in through the planner's Cloud sync panel inside the embed.

Notion only displays the hosted application. Planner data is synchronized by Firebase, not by Notion itself.

## Data and backups

Use **Export JSON** periodically to keep a portable backup. Use **Import JSON** to restore a valid backup, or **Reset all data** to remove planner data after confirmation.

The Firebase web API key in frontend code is an application identifier and is expected to be visible. Data protection depends on Firebase Authentication, restricted Firestore rules, and keeping the account password private.

## License

This project is intended for personal IELTS preparation. Add a license file before redistributing or accepting third-party contributions.
