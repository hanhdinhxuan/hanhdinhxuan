<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-mobile-dark.png">
  <source media="(max-width: 600px)" srcset="assets/banner-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="Hanh Dinh Xuan, full-stack software engineer, mainly backend. A map connects three projects: My Money, Recent Tab and an online game.">
</picture></p>

I'm a full-stack software engineer in Vietnam with 3+ years of experience, mainly in backend work: APIs, databases, authentication, payments and background jobs. I use Node.js, TypeScript and React, and I build my own products from the first screen to the data layer.

## [My Money](https://github.com/hanhdinhxuan/my-money)

A personal finance app for Android that shows how much you can safely spend after bills and savings. It works fully offline, with no account and no tracking.

<p>
  <img src="assets/my-money-home.png" width="31%" alt="My Money overview: amount available to spend, wallets and budget">
  <img src="assets/my-money-plan.png" width="31%" alt="My Money plan: remaining budget, bills and savings">
  <img src="assets/my-money-report.png" width="31%" alt="My Money report: income and spending by category">
</p>

- Saving an expense is atomic, and a retry after a crash cannot record it twice.
- Balances are calculated from the transactions, so they cannot drift from the ledger.
- Tests include random operation sequences, deliberately broken financial rules and full browser flows.

React, TypeScript, Capacitor, SQLite. The app is in Vietnamese, and the screenshots use sample data. Open source under the MIT license.

## Online game, in development

A 2D MMORPG with a Unity client and a server written in Go. I'm designing it so that a modified client cannot decide the outcome of anything.

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/game-dark.png">
  <img src="assets/game-light.png" width="100%" alt="The Unity client sends input to the Go server, which decides movement, combat and trade and stores accounts and characters in PostgreSQL">
</picture></p>

- The server runs the simulation at a fixed rate and validates every action.
- A repeated request gets the original answer instead of running twice.
- Version checks on character saves prevent one write from silently undoing another.

Unity, Go, WebSocket, PostgreSQL. The source is private.

## [Recent Tab](https://github.com/hanhdinhxuan/recent-tab)

A Chrome extension that brings Alt+Tab to browser tabs. It remembers your recent tabs even when Chrome shuts down its background worker.

<a href="https://github.com/hanhdinhxuan/recent-tab"><img src="assets/recent-tab.gif" width="100%" alt="Pressing Alt+Q switches Chrome from Code review to Docs, and pressing it again switches back"></a>

JavaScript, Chrome Extensions API. Open source under the MIT license.

## Tools

| Area | Tools |
|---|---|
| **Web** | Node.js, TypeScript, React |
| **Data** | PostgreSQL, SQLite |
| **Game** | Go, Unity, WebSocket |
| **Quality** | Playwright, Vitest, GitHub Actions |

I'm currently learning more about AI engineering and working towards SaaS products of my own.
