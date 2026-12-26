---
name: exam-review-studio-builder
description: Build a polished, offline-capable single-file HTML knowledge-point memorization & exam review studio from course notes, textbook photos, or syllabus dumps. Includes ironclad "study-before-dictation" autopilot, online-adaptive MaiMemo MM/MMX-6 spaced repetition, interactive Dynamic Memory Curve Pro (efficiency score, rank badge, sawtooth reinforcement wave, time-travel forgetting scrub, 24h forgetting tide, category retention breakdown), triple anti-loss persistence, dark mode, mobile ergonomics, optional keyless Cloudflare Worker AI proxy, and automated 12-case boundary stress testing.
---

# Exam Review Studio Builder (v3.0 — Multi-Agent Edition)

Build a production-grade, **100% offline-capable single-file HTML** memorization & exam review web application from user-provided course notes, exam key points, or textbook screenshots.

## 1. Core Architecture & Non-Negotiable Invariants

1. **Single Self-Contained HTML File (`<course>_review_studio.html`)**:
   - Inline `<style>` and `<script>`; **zero** external CDN dependencies (`Chart.js`, `Tailwind`, etc. are forbidden so the file opens offline in WeChat/mobile/desktop browsers).
   - Pure inline responsive `<svg>` for all charts and icons; zero raw `🤖` emojis (use clean inline SVG).
2. **Ironclad "先背再默" Autopilot State Machine (3-Card Micro-Session)**:
   - Track `isCardSeen(id)` (`rec.reps > 0 || microBatch.readDone.has(id)`).
   - **Never** mix unseen new cards with due review cards in the same 3-card batch:
     - **Pure New Batch (`📖 新学连背`)**: User taps the primary green CTA 3 times to study all 3 cards; **automatically** shuffles into `✍️ 新学乱序默写` when all 3 are in `readDone` (no manual switch to tab ② required).
     - **Pure Due Batch (`✍️ 老卡复习默写`)**: All 3 cards were previously studied -> enters dictation directly.
   - **Anti-Spoiler Shield**: Hide `💡 0基础秒懂` / hints during Cloze dictation mode; reveal only after checking or clicking "Show Answer".
   - **Hard Gate**: Clicking an unseen card pill or auto-advancing never forces dictation on an unseen card.
   - **Global `[hidden]` Shield**: Always include `*[hidden] { display: none !important; }` so flex/grid buttons never overlap.
3. **Online-Adaptive MaiMemo MM/MMX-6 DSR Algorithm**:
   - Real wall-clock timestamp scheduling (`due = now + intervalMs`) with 4 grades (`1=忘了`, `2=模糊`, `3=记得`, `4=秒答`).
   - Online personal calibration persisted in `localStorage` (`mmAdapt = { gain, recent, points }`):
     - `gain ∈ [0.75, 1.35]` updated via `gain * exp(0.08 * (actual - R_pred))`.
     - Dynamic `mmGetEffectiveTargetR()` adjusting target retention (`0.88–0.94`) from rolling 12-review accuracy.
     - Deterministic `±3%` anti-clumping fuzz seeded from `(reps, prevD)` (never post-step `D`) preserving strict monotonicity: `Again <= Hard < Good <= Easy`.
     - Declare `var mmAdapt` (not `let`) to prevent Temporal Dead Zone `ReferenceError` during initial boot.
   - 4-State Sidebar Filter (`待回顾` / `巩固中` / `未背` / `已牢记`) where `stage === 0` (`忘了/模糊`) immediately counts as `待回顾` (`due + short + new + ok === totalCards`).
4. **Dynamic Memory Curve Pro (`📈 曲线` Quick Entry + Top of `进度与存档`)**:
   - **Memory Efficiency Score (0–100) + Sprint Rank Badge** (`🌱 初入考场` → `⚡ 瞬时闪记` → `🔥 抗遗忘达人` → `💎 过目不忘` → `👑 满血冲刺王`).
   - **Interactive Dual-Curve SVG** (log-friendly time axis toggle `7天冲刺轴` / `24小时高频轴`, single-card selector, `0..3` reinforcement preview slider):
     - Personal fitted curve vs. Standard Ebbinghaus baseline vs. Target Retention line + real empirical scatter dots (`记住` green / `忘了` rose) + clickable live card nodes with collision de-overlapping & 11px touch targets.
   - **Multi-Round Sawtooth Reinforcement Wave (`📈 锯齿跃升波`)** toggle.
   - **Time-Travel Forgetting Scrub (`⏱️ 遗忘快进预览`)** slider with live vertical laser cursor showing projected retention `R(now + Δt)` and how many studied cards will drop below `Target R`.
   - **Dual Insights Grid**: 6-bucket **24h Forgetting Tide Forecast** + **Category Retention Efficiency Breakdown**.
5. **Triple Anti-Loss Persistence & Security Hardening**:
   - Auto dual-write to `localStorage` + `IndexedDB`, plus copyable `BM2-` Base64 UTF-8 restore code and `.json` export/import.
   - `collectFullSnapshot()` & `applyFullSnapshot()` **must** include and strictly sanitize `mmAdapt` (clamping `gain`, `tDays`, `rPred`, blocking `__proto__`/`constructor`/`prototype` pollution).
   - Escape all dynamic/custom card titles with `mmEscHtml()` to prevent XSS.
   - Never hardcode any API keys; if AI explanations/grading are included, route through a keyless Cloudflare Worker proxy (`cloudflare-worker/worker.js`).
6. **Layout, Dark Mode & Mobile Ergonomics**:
   - Dual dark-mode sync: set both `body.classList.toggle("dark")` and `document.documentElement.setAttribute("data-theme", ...)` plus `color-scheme: dark`.
   - Keep desktop topbar cleanly on **one single line** (`max-width: 1220px`, compact `.util-btn`).
   - Mobile: `16px` cloze inputs (iOS zero-zoom), collapsible sidebar drawer, 48px primary CTAs, 2×2 rating grid, `.desk-only` hiding desktop keyboard hints.

## 2. Mandatory Verification Gate (Before Handoff)

Run **both** automated test suites after every edit:
1. `node scripts/verify_studio.mjs <output.html>` — must pass **5/5** (JS syntax, zero duplicate IDs, secret scan, `[hidden]` & dark-mode dual sync, 1,000-case MM/MMX-6 fuzz invariance).
2. `node scripts/boundary_stress_test.mjs` — must pass **12/12** (cold start, first review, 40-node collision de-overlap, +365d clock drift, NaN/Infinity corruption, prototype pollution, XSS escape, BM2 round-trip, 20 lapses clamp, 20 easy recalls monotonicity, all view permutations, Pro features).
3. Render the final HTML in a real browser / preview to verify **zero console errors** and single-line topbar alignment.
