# StudyPoker

An interactive nine-player preflop study-room prototype.

## Demo

- 62 playable hands across premium hands, other pairs, broadways, suited aces, suited connectors and weak offsuit hands.
- All nine positions, with valid situations filtered by seat.
- One to three limpers, an open with callers, 3-bets and 4-bets.
- Direct hints, decision reviews, scripted bot replay and a saved notebook.
- Every listed hand supports hints, review, replay and per-hand saved progress.
- Non-premium practice lines use simplified position- and situation-aware rules, including folds and calls.
- Position-dependent examples include K9s, Q9s, J9s, T8s, 97s, 86s, A9o, A8o, K9o and Q9o. Bluff examples explicitly assume a wide-opening BTN who folds often to 3-bets.
- Fold practice includes 72o, 92o, 83o, T4o and J3o, with free checks in the big blind against limpers.
- Fixed early-tournament setup: 100 BB starting stacks and no ante.

Coaching lines are illustrative UI examples, not verified solver recommendations. Bot responses are scripted. No real-money play or payments.

## Run locally

Open `index.html`, or serve this directory with `python3 -m http.server 8000`.
No build step or dependencies are required.

## Hosting

GitHub Pages publishes the root of the `main` branch. Update `index.html` and push to `main` to deploy changes.

## Demo accounts and progress

Sign in with `admin` / `admin`, or use Sign up to create a local demo account.
Accounts and per-user progress are stored in IndexedDB on the current browser and origin. Sessions last in the current browser tab across reloads until sign-out. New passwords are stored as salted PBKDF2 hashes. Existing anonymous local-storage progress is imported into the admin account on its first login.

This is a static, client-side demo, not production authentication. There is no server-side access control, password reset, or cross-device synchronization. Use demo passwords only. Clearing browser site data removes accounts and progress. A shared backend and real authentication must replace this layer before storing sensitive information.

There are no analytics, payments, or external API calls.

## Stack module

Use the Stacks tab for chip-stack, in-the-money and final-table practice. Presets include leader, third in chips, average, 15 BB, 10 BB, second shortest and shortest. All nine starting stacks and their average/high/low are shown. Short-stack unopened drills offer shove/fold; deeper stacks retain a normal raise; facing an all-in uses call/fold and an explicit opponent stack.

Stage rules are illustrative heuristics, not computed ICM, Nash equilibrium or solver ranges. The lesson assumptions show example payouts, no ante, and the action setup. No actual prize-equity calculation is performed. General payout-pressure background: https://www.pokerstars.com/poker/learn/lesson/icm-and-its-impact-on-tournaments/

Stack-module selections and reviewed scenario keys are stored separately per demo username in localStorage. The original practice module continues to use IndexedDB. Both remain local to the browser and origin.
