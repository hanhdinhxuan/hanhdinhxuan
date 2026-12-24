<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-mobile-dark.png">
  <source media="(max-width: 600px)" srcset="assets/banner-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="Hanh Dinh Xuan, full-stack software engineer. Two featured projects: My Money and Multiplayer RPG.">
</picture></p>

I'm a full-stack software engineer in Vietnam, working commercially since 2022. I build web products end to end, from database schemas and APIs to React interfaces, mostly with TypeScript, Node.js, NestJS and PostgreSQL.

Portfolio and CV: [hanhdinhxuan.pages.dev](https://hanhdinhxuan.pages.dev)

## Featured projects

### [My Money](https://github.com/hanhdinhxuan/my-money)

An offline-first finance app for people in Vietnam. It shows how much you can safely spend after bills and savings. There is no account and no tracking.

<p>
  <img src="assets/my-money-home.png" width="31%" alt="My Money overview: amount available to spend, wallets and budget">
  <img src="assets/my-money-plan.png" width="31%" alt="My Money plan: remaining budget, bills and savings">
  <img src="assets/my-money-report.png" width="31%" alt="My Money report: income and spending by category">
</p>

- Each transaction save carries an operation ID. Retrying the same save returns the first result instead of adding a second expense.
- Balances are calculated from the opening amount and the transactions, so there is no stored total to disagree with them.
- Tests include random operation sequences, a check that breaks eight chosen rules on purpose, and full browser flows.

React, TypeScript, Capacitor, SQLite. The app is in Vietnamese, and the screenshots use sample data. Open source under the MIT license.

### Multiplayer RPG, in development

A 2D online game with a Unity client and a server written in Go. The client sends what the player wants to do, and the server decides what happens.

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/game-dark.png">
  <img src="assets/game-light.png" width="100%" alt="The Unity client sends input to the Go server, which decides movement, combat and inventory and stores characters in PostgreSQL">
</picture></p>

- The server runs movement and combat in a fixed-step loop and does not take results from the client.
- After a dropped reply, the client asks what happened to its request instead of repeating it. The record is short-lived and kept in memory.
- A login from a second device waits until the first session has been saved.

Unity, Go, WebSocket, PostgreSQL. The source is private.

## Other projects

**[Recent Tab](https://github.com/hanhdinhxuan/recent-tab)**, a small Chrome extension. Alt+Q jumps to the last tab you used, and back again. JavaScript, MIT license.

## Tools

| Area | Tools |
|---|---|
| **Web** | TypeScript, Node.js, NestJS, React, Next.js |
| **Data** | PostgreSQL, MySQL, MongoDB, Redis, SQLite |
| **Game** | Go, Unity, WebSocket |
| **Quality** | Playwright, Vitest, GitHub Actions |
| **AI-assisted engineering** | Clear specifications, independent review and automated checks |
