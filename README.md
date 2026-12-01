# StudyPoker

An interactive nine-player preflop study-room prototype.

## Demo

- Premium hands: AA, KK, QQ, JJ, AK suited and AK offsuit.
- All nine positions, with valid situations filtered by seat.
- One to three limpers, an open with callers, 3-bets and 4-bets.
- Direct hints, decision reviews, scripted bot replay and a saved notebook.
- Other hand categories are previews, not completed coaching lessons.
- Fixed early-tournament setup: 100 BB starting stacks and no ante.

Coaching lines are illustrative UI examples, not verified solver recommendations. Bot responses are scripted. No real-money play or payments.

## Run locally

Open `index.html`, or serve this directory with `python3 -m http.server 8000`.
No build step or dependencies are required.

## Hosting

GitHub Pages publishes the root of the `main` branch. Update `index.html` and push to `main` to deploy changes.

## Privacy and progress

Progress and saved questions stay in browser local storage on the current device. There are no accounts, analytics, API requests, or cloud progress synchronization. Clearing site data resets progress. Browser settings may prevent persistence.
