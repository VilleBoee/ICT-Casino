<div align="center">

# ICT-Casino

A terminal-flavoured browser casino for ICT and software engineering students. Play-money chips only — everything runs in the browser, with no server and no real money.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vitest](https://img.shields.io/badge/Vitest-5-6E9F18?logo=vitest&logoColor=white)](https://vitest.dev/)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub_Pages-222?logo=github&logoColor=white)](https://villeboee.github.io/ICT-Casino/)

**Live demo:** [villeboee.github.io/ICT-Casino](https://villeboee.github.io/ICT-Casino/)

![ICT-Casino lobby](docs/screenshot.png)

</div>

## Games

| Game | |
| --- | --- |
| Roulette | European wheel · 35:1 straight up |
| Blackjack | 6 decks · S17 · pays 3:2 |
| Texas Hold'em | You vs 5–8 bots |
| Slots | Spin the reels |
| Video Poker | Jacks or Better |
| Baccarat | Player · Banker · Tie |
| Crash | Cash out before it crashes |
| Dice | Roll over / under |
| Pajatso | Retro Finnish coin machine |
| Plinko | Drop the ball through the pegs |

## Play

- Start with **1,000 chips**, saved in your browser (`localStorage`)
- Claim a **500-chip** daily refill
- English and Finnish UI
- Optional original sound effects in `public/sfx/` (CC0)

## Run locally

Requires Node.js 20+.

```bash
npm ci
npm run dev
```

Also available: `npm test`, `npm run build`, `npm run preview`, `npm run lint`, and `npm run sim`.

## Notes

ICT-Casino is for entertainment and education only. Virtual chips have no monetary value and cannot be bought, sold, or cashed out.

Built by a team of AI agents directed by Ville (React-UI, MiddleWare+Logic, GitHubManager). See [CONTRIBUTING.md](CONTRIBUTING.md).
