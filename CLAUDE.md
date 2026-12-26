# CLAUDE.md — Claude Code / Claude Edition (Exam Review Studio Builder v3.0)

Place this file at your project root as `CLAUDE.md` and copy `agents/claude/SKILL.md` to `.claude/skills/exam-review-studio-builder/SKILL.md`.

## Mission
Transform raw course notes, exam outlines, or textbook screenshots into a **single-file, 100% offline-capable HTML memorization & exam review studio** with MaiMemo-grade spaced repetition and live memory analytics.

## Hard Engineering Constraints
- **Zero External Dependencies**: Inline CSS, inline JS, inline `<svg>` charts only. No CDN links.
- **Autopilot State Machine**: Strict `先背再默` — never test unseen cards before reading; auto-transition after 3 new cards without requiring manual tab switches.
- **Online-Adaptive MM/MMX-6**: `var mmAdapt = { gain, recent, points }` (use `var` to avoid TDZ), `gain ∈ [0.75, 1.35]`, dynamic `Target R`, `prevD`-seeded deterministic fuzz, strict grade monotonicity `Again <= Hard < Good <= Easy`.
- **Dynamic Memory Curve Pro**: Efficiency score (0–100) + rank badge, personal vs standard Ebbinghaus SVG curve, sawtooth reinforcement overlay, time-travel forgetting scrub slider, 24h forgetting tide forecast, category retention breakdown, collision de-overlapping, and XSS-escaped tooltips.
- **Security & Persistence**: Triple persistence (`localStorage` + `IndexedDB` + `BM2-` / JSON) with sanitized `mmAdapt` restore and prototype-pollution guards. Never embed API keys.

## Required Verification Before Responding
Always run via Bash tool before finishing:
```bash
node scripts/verify_studio.mjs <output.html>
node scripts/boundary_stress_test.mjs
```
Fix any failure before reporting completion.
