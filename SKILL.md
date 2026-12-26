---
name: exam-review-studio-builder
description: Build a polished, offline-capable single-file HTML exam review web app from user-provided course notes, textbook photos, or knowledge-point dumps. Use whenever the user shares a block of study notes, exam key points, or course materials and asks to create an interactive HTML review site, memorization studio, spaced-repetition web app, or mock-exam study tool.
---

# Exam Review Studio Builder (v2.0)

Build a production-grade, self-contained, mobile-first and desktop-responsive single-file HTML exam review application that combines active typing-first recall, a fuzz-tested MaiMemo MM/MMX-6 spaced-repetition engine, rubric-graded mock exams, triple anti-loss persistence, and optional keyless Gemini AI tutoring via a Cloudflare Worker proxy.

## When to Use

- The user pastes or uploads course knowledge points, textbook photos, past exam papers, or study outlines and wants an interactive HTML review web app.
- The user wants a zero-install, offline-capable study tool shareable in class group chats.
- The user asks to upgrade, audit, or polish an existing single-file HTML review app (mobile UX, dark mode, spaced repetition, mock exams, or AI proxy).

## Steps

1. Extract and structure verified study data

- Parse all user-provided materials (text, documents, photos, archives) and verify every fact, formula, and numerical threshold directly against the source. Never invent exam points or alter textbook numbers.
- Embed two clean JSON structures inside the single HTML file: `SRS_CARDS` (multi-keyword cloze cards using `【keyword】` markers with `id`, `cat`, `tag`, `tpl`, `ans`, `hint`, `why`) and `BANK` (objective, fill-in-the-blank, calculation, short-answer, and case questions with explicit rubric points `pts`).
- Provide realistic, subject-specific distractors (`SRS_DISTRACTORS`) for every card ID so the mobile word-chip tray works without generic placeholders.

2. Build a responsive single-file UI with unified Light/Dark theming

- Keep all HTML, CSS, and JS inline in one `.html` file so it opens offline in any browser and shares cleanly in chat groups.
- Synchronize `document.body.classList.toggle("dark", isDark)`, `document.documentElement.setAttribute("data-theme", isDark ? "dark" : "light")`, and CSS `color-scheme: dark` on both initialization and toggle so frosted headers, borders, scrollbars, toasts, and modals (`z-index: 9999`) stay crisp in Dark Mode.
- Enforce a global end-of-stylesheet `[hidden] { display: none !important; }` shield and scope all mobile grid/flex overrides with `:not([hidden])` so read-mode and test-mode controls never collide.
- Use a single global `<svg>` gradient definition (`id="gemG"`) referenced by inline Gemini four-point star SVG icons across all AI buttons and boxes (never repeat gradient IDs or use robot emojis).
- Never use `alert()`, `confirm()`, or `prompt()`; use in-page modals and non-blocking toasts.

3. Implement native-grade mobile memorization ergonomics

- Collapse the topic sidebar into a toggleable drawer on mobile (`<= 680px` and `body.mobile-mode`), auto-closing on card selection and scrolling smoothly to `#study-stage`.
- Compress top chrome so the knowledge sentence sits high above the fold in a dedicated focus card, with secondary tools (`朗读 / Gemini 秒懂 / 去刷真题`) arranged in a compact 3-column bar.
- Anchor primary actions in the one-handed thumb zone (`48px` primary button, 2x2 MM rating grid, horizontal card swipe navigation) and lock `.cloze-in` font size to `16px` on mobile to prevent iOS Safari auto-zoom.
- Set `enterkeyhint="next"` / `"done"` on inline blanks, include a 1-tap `↺ 清空空格` button inside the mobile word-chip tray, and wrap desktop keyboard hints (`按回车`, `Space`, `快捷键`) in `.desk-only` so they stay hidden on mobile.

4. Implement the 3-card micro-session loop and typing-first cloze engine

- Left sidebar: live keyword search (`renderSidebarListOnly` so typing never wipes the right-hand study stage), status filter pills (`All / Due / New / Mastered`), and topic grouping.
- 3-card micro-session loop: read 3 cards sequentially to break instant-echo illusion, then shuffle the 3 cards into randomized variant cloze tests.
- Track test completion with a `testDone` Set (order-independent) so tapping pills out of order never skips an untested card.
- Sort "换一组 3 条" candidates by priority (`due` lowest `R` -> `new` -> `short` -> `ok` lowest `R`) so mastered decks rotate cleanly instead of looping back to card #1.
- Normalize common input variants (full-width/half-width symbols, Chinese/English units, common typos) before grading, and guard desktop keyboard shortcuts (`1/2/3/4`, `Enter`, `Space`) by active-tab, non-modal, non-input, non-button, and modifier-key checks with a 300ms reveal cooldown.

5. Wire the fuzz-tested MaiMemo MM / MMX-6 DSR algorithm

- Track `(D, S, stage, due, lastTs, reps, lapses)` per card using real timestamps (`Date.now()`).
- Compute live recall probability with `R(t) = 0.9^(t_days / S)` and guard against `NaN`, non-positive `S`, corrupted `localStorage`, and negative elapsed time from clock skew.
- Apply gentle difficulty mean reversion (`D_new = 0.12 * d0 + 0.88 * D_raw`, clamped to `[1.0, 10.0]`) to eliminate permanent ease hell.
- Apply an anti-inflation guard on ultra-early same-session reviews (`stage > 0 && R > 0.975 && elapsedDays < 0.25 * S` -> `1.05x` Good, `1.15x` Easy) and a lapse-recovery floor when recovering from `stage === 0`.
- Enforce strict monotonicity (`Again <= Hard < Good <= Easy`), keep `getSrsStatusKind` and `fmtShortMeta` 100% consistent, display live `D / S / R` on each card, and avoid background 30-second toast spam or hidden-tab DOM rebuilds.

6. Build the Mock Exam engine, triple persistence, and keyless AI proxy

- Provide 3 paper presets (Standard 100-pt, Fast Objective, Weak-Type Targeted) with countdown timer cleanup, anti-double-submit lock, inline blanks, live question-dot highlights, and interactive per-rubric-point checklists.
- Persist wrong exam items to `localStorage` + `IndexedDB`, tag weak question types, and push linked `SRS_CARDS` back into the MM due queue.
- Wire 3 AI touchpoints (Study Studio analogy/mnemonic, Quiz trap explainer, Mock Exam subjective rubric grader) to an OpenAI-compatible keyless Cloudflare Worker proxy (`gemini-3.5-flash-lite` default) with a 25-second `AbortController` timeout, robust JSON extraction fallback, per-card in-memory caching, double-click locks, and stale-card race-condition guards.

7. Run mandatory engineering verification before delivery

- Run `node scripts/verify_studio.mjs <path-to-html>` to verify JS syntax (`node --check`), duplicate HTML IDs, `[hidden]` override safety, Dark Mode dual-selector sync, and 1,000-case randomized MM/MMX-6 fuzz & corrupted-state invariance tests.

## Gotchas

- Never bind a click listener directly to a function identifier that gets reassigned later (`addEventListener("click", fn)` captures the stale reference); always wrap in `() => fn()` or define the final function once.
- Never place tab-switching overrides inside another element's click listener.
- Never hardcode or commit any API key inside the HTML file, `wrangler.toml`, or repository; store upstream keys exclusively as encrypted Cloudflare Worker Secrets.
- Filter out synthetic SRS fill-in-the-blank IDs (`EX_*`) when loading wrong mock-exam items into the Quiz tab, routing them to the Study Studio instead of an empty quiz batch.
