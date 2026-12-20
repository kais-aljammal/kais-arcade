<p align="center">
  <img src="assets/hero-banner.svg" alt="Kais Arcade — Tiny games, huge drama" width="100%" />
</p>

<p align="center">
  <a href="https://kais-arcade.vercel.app"><img alt="Play Live" src="https://img.shields.io/badge/PLAY_LIVE-kais--arcade.vercel.app-A3FF12?style=flat-square&labelColor=0B0C10" /></a>
  <img alt="7 Browser Games" src="https://img.shields.io/badge/GAMES-7_PLAYABLE-FF2E93?style=flat-square&labelColor=0B0C10" />
  <img alt="Zero Backend" src="https://img.shields.io/badge/BACKEND-NONE_(STATIC)-00E5FF?style=flat-square&labelColor=0B0C10" />
  <img alt="Security Tests" src="https://img.shields.io/badge/CSP_TESTS-15%2F15_PASS-FFB800?style=flat-square&labelColor=0B0C10" />
</p>

<p align="center">
  <strong>Seven satirical zero-backend browser games</strong> with unified XP, coins, daily streaks, synthesized Web Audio SFX, and strict Content Security Policy hardening.
</p>

<p align="center">
  <img src="assets/arcade-cartridges.svg" alt="Seven Kais Arcade game cartridges" width="100%" />
</p>

---

## Pick a Cartridge

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><code>00</code> Decision Casino &nbsp;<sub><code>CASINO</code></sub></h3>
      <p>Outsource your future irresponsibly with custom odds, spin physics, and saved history.</p>
      <a href="https://kais-arcade.vercel.app/decision-casino/"><strong>▶ Play /decision-casino/</strong></a>
    </td>
    <td width="50%" valign="top">
      <h3><code>01</code> Greed Dice &nbsp;<sub><code>CASINO</code></sub></h3>
      <p>4-player felt-table dice gambling, 6 game modes, Loan Shark Vinny, and persistent bankroll.</p>
      <a href="https://kais-arcade.vercel.app/greed-dice/"><strong>▶ Play /greed-dice/</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><code>02</code> RPS Pay-to-Win &nbsp;<sub><code>PVP</code></sub></h3>
      <p>Lose fairly, win financially — escalating <code>$99–$1,999</code> corporate integrity microtransactions.</p>
      <a href="https://kais-arcade.vercel.app/rps-pay-to-win/"><strong>▶ Play /rps-pay-to-win/</strong></a>
    </td>
    <td width="50%" valign="top">
      <h3><code>03</code> MyFitnessEx &nbsp;<sub><code>CHAOS</code></sub></h3>
      <p>Satirical calorie simulator: cross 1,800 kcal and it drafts a devastating text to your ex.</p>
      <a href="https://kais-arcade.vercel.app/text-my-ex/"><strong>▶ Play /text-my-ex/</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><code>04</code> The Button &nbsp;<sub><code>CHAOS</code></sub></h3>
      <p>One button. Escalating multipliers, golden glitches, and an apocalypse protocol.</p>
      <a href="https://kais-arcade.vercel.app/the-button/"><strong>▶ Play /the-button/</strong></a>
    </td>
    <td width="50%" valign="top">
      <h3><code>05</code> AI Oracle 3000 &nbsp;<sub><code>TOOL</code></sub></h3>
      <p>Sarcastic phosphor superintelligence terminal that roasts your life choices with math.</p>
      <a href="https://kais-arcade.vercel.app/ai-answers/"><strong>▶ Play /ai-answers/</strong></a>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <h3><code>06</code> Existential Life Clock &nbsp;<sub><code>COSMIC</code></sub></h3>
      <p>Live millisecond life ticker, cosmic telemetry, and historical peer dread — <a href="https://kais-arcade.vercel.app/age-calc/"><strong>▶ Play /age-calc/</strong></a></p>
    </td>
  </tr>
</table>

---

## Live Hub Preview

<p align="center">
  <a href="https://kais-arcade.vercel.app">
    <img src="assets/arcade-preview.png" alt="Kais Arcade hub interface" width="92%" />
  </a>
</p>

---

## Under the Hood

> [!TIP]
> **Hardened Static Security:** Every route enforces strict CSP headers in `vercel.json` — `default-src 'none'`, `script-src 'self'`, `script-src-attr 'none'`, `connect-src 'none'`, and `frame-ancestors 'none'` — verified automatically in CI across all HTML pages.

```mermaid
flowchart LR
    HUB["Arcade Hub\nindex.html + game.js"] --> ST["GameStorage\nassets/game-storage.js"]
    ST --> G["7 Standalone Games\n(shared XP · coins · streaks)"]
    G --> SFX["Web Audio SFX\nZero external assets"]
    CSP["Strict CSP + CI\n15 jsdom security tests"] --> HUB
```

- **Resilient State:** `assets/game-storage.js` recovers cleanly from malformed JSON or blocked `localStorage` without crashing any game.
- **Automated CI:** `.github/workflows/site-security.yml` runs `tests/security.test.cjs` on every pull request.

### Local Development

```bash
git clone https://github.com/kais-aljammal/kais-arcade.git
cd kais-arcade
npm ci --ignore-scripts
npm test          # Runs 15 jsdom security, storage-recovery & XSS tests
npm run build     # Packages static output into dist/
```

---

<sub>🎮 Free play at <a href="https://kais-arcade.vercel.app">kais-arcade.vercel.app</a> &nbsp;·&nbsp; No login, no backend, no tracking</sub>
