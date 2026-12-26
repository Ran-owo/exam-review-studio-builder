# AGENTS.md — OpenAI Codex CLI Edition (Exam Review Studio Builder v3.0)

When working in this repository or asked to build/debug an offline HTML knowledge-point memorization studio, follow these project rules strictly:

## Architecture Rules
- Deliver a **single self-contained HTML file** (`<course>_review_studio.html`) with inline `<style>` and `<script>` and **zero external CDN links**.
- Implement the full **v3.0 Specification** from `SKILL.md`:
  1. Ironclad `先背再默` 3-card micro-session autopilot (`isCardSeen`, pure new vs pure due batches, anti-spoiler cloze shield, `*[hidden] { display: none !important; }`).
  2. Online-adaptive MM/MMX-6 DSR engine (`var mmAdapt = { gain, recent, points }`, `mmGetEffectiveTargetR()`, deterministic `prevD`-seeded fuzz, strict monotonicity `Again <= Hard < Good <= Easy`).
  3. **Dynamic Memory Curve Pro** (`📈 曲线` topbar button + top of `进度与存档`): 0–100 efficiency score, rank badge, interactive log-axis SVG (personal vs standard Ebbinghaus vs reinforcement), sawtooth wave toggle, time-travel forgetting scrub slider, 24h forgetting tide chart, and category retention breakdown.
  4. Triple persistence (`localStorage` + `IndexedDB` + `BM2-` code / JSON export) including sanitized `mmAdapt`, XSS escaping (`mmEscHtml`), and dual dark-mode sync (`data-theme` + `body.dark`).

## Mandatory Codex CLI Verification Commands
Before finishing any turn, run both verification scripts in the terminal and confirm 100% pass:
```bash
node scripts/verify_studio.mjs <path/to/studio.html>
node scripts/boundary_stress_test.mjs
```
Never hardcode API keys or secrets; route optional AI features through `cloudflare-worker/worker.js`.
