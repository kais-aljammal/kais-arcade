<p align="center">
  <img src="assets/hero-banner.svg" alt="Kais Arcade — Tiny Games, Huge Drama" width="100%" />
</p>

<p align="center">
  <strong>Tiny games. Huge drama.</strong><br />
  A zero-backend collection of seven satirical browser games and experiments with unified XP, coins, streaks, Web Audio SFX, and strict Content Security Policy hardening.
</p>

<p align="center">
  <img alt="Series" src="https://img.shields.io/badge/SERIES-006-d62828?style=for-the-badge&labelColor=111114" />
  <a href="https://kais-arcade.vercel.app"><img alt="Play Live" src="https://img.shields.io/badge/LIVE-PLAY_NOW-0a0a0a?style=for-the-badge&labelColor=111114" /></a>
  <img alt="Games" src="https://img.shields.io/badge/GAMES-7_PLAYABLE-0a0a0a?style=for-the-badge&labelColor=111114" />
  <img alt="Tests" src="https://img.shields.io/badge/SECURITY_TESTS-15%2F15_PASS-242429?style=for-the-badge&labelColor=111114" />
</p>

<p align="center">
  <a href="https://kais-arcade.vercel.app">Play Live</a> &nbsp;·&nbsp;
  <a href="#the-7-games">The 7 Games</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#local-development">Local Dev</a>
</p>

---

## Preview

<p align="center">
  <a href="https://kais-arcade.vercel.app">
    <img src="assets/arcade-preview.png" alt="Kais Arcade hub interface" width="90%" />
  </a>
</p>

---

## The 7 Games

| `N°` | Game | Category | What It Does | Route |
| :--- | :--- | :--- | :--- | :--- |
| `00` | **Decision Casino** | Casino | Outsource your future irresponsibly with custom odds and saved history. | [`/decision-casino/`](https://kais-arcade.vercel.app/decision-casino/) |
| `01` | **Greed Dice** | Casino | 4-player dice gambling, 6 modes, Loan Shark Vinny, and persistent bankroll. | [`/greed-dice/`](https://kais-arcade.vercel.app/greed-dice/) |
| `02` | **RPS Pay-to-Win** | PvP | Lose fairly, win financially — escalating `$99–$1,999` corporate integrity. | [`/rps-pay-to-win/`](https://kais-arcade.vercel.app/rps-pay-to-win/) |
| `03` | **MyFitnessEx** | Chaos / Tool | Satirical calorie simulator: cross 1,800 kcal and it drafts a text to your ex. | [`/text-my-ex/`](https://kais-arcade.vercel.app/text-my-ex/) |
| `04` | **The Button** | Chaos | One button. Multipliers, golden glitches, and apocalypse protocol. | [`/the-button/`](https://kais-arcade.vercel.app/the-button/) |
| `05` | **AI Oracle 3000** | Tool | Sarcastic superintelligence terminal that roasts questions with math. | [`/ai-answers/`](https://kais-arcade.vercel.app/ai-answers/) |
| `06` | **Existential Life Clock** | Tool / Chaos | Live millisecond life ticker, cosmic telemetry, and historical peer dread. | [`/age-calc/`](https://kais-arcade.vercel.app/age-calc/) |

---

## Architecture

Every game is pure static HTML/CSS/JS — zero backend, zero login, zero tracking — backed by a fault-tolerant storage wrapper and automated security test suite.

```mermaid
flowchart LR
    HUB["Arcade Hub\nindex.html + game.js"] --> ST["GameStorage\nassets/game-storage.js"]
    ST --> G["7 Standalone Games\n(shared XP · coins · streaks)"]
    G --> SFX["Web Audio SFX\nZero external assets"]
    CSP["Strict CSP + CI\nscript-src 'self' · 15 jsdom tests"] --> HUB
```

- **Hardened CSP** (`vercel.json`): `default-src 'none'`, `script-src 'self'`, `script-src-attr 'none'`, `connect-src 'none'`, `frame-ancestors 'none'`.
- **Resilient State**: `assets/game-storage.js` gracefully recovers from malformed JSON or blocked `localStorage` without crashing any game.
- **Automated CI**: `.github/workflows/site-security.yml` runs `tests/security.test.cjs` across every HTML route.

---

## Local Development

```bash
git clone https://github.com/kais-aljammal/kais-arcade.git
cd kais-arcade
npm ci --ignore-scripts
npm test          # Runs 15 jsdom security, storage-recovery & XSS tests
npm run build     # Packages static output into dist/
```

---

<p align="center">
  <sub>N° MMXXVI / 006 &nbsp;·&nbsp; <a href="https://kais-arcade.vercel.app">KAIS-ARCADE.VERCEL.APP</a> &nbsp;·&nbsp; <a href="https://github.com/kais-aljammal/SoftFex-AI">SOFTFEX AI</a> &nbsp;·&nbsp; <a href="https://kais.live">KAIS.LIVE &gt;</a></sub>
</p>
