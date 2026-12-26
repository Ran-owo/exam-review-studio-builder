---
name: exam-review-studio-builder
description: Gemini-optimized skill for building offline-capable single-file HTML knowledge-point memorization studios with Canvas preview, online-adaptive MM/MMX-6 spaced repetition, ironclad study-before-dictation autopilot, Dynamic Memory Curve Pro, and 12-case boundary stress testing.
---

# Exam Review Studio Builder — Gemini Edition (v3.0)

> Inherits the complete v3.0 engineering specification from root `SKILL.md`. This file adds Gemini-specific runtime and Canvas delivery rules.

## Gemini Runtime & Canvas Delivery Rules
1. **Single-File Canvas Preview**: Write the complete self-contained HTML to `artifacts/file_generation/ttl=63d/output/<course>_review_studio.html` and present it via `google:show_file` (omitting `presentation_mode` so it renders interactively in Canvas).
2. **Zero CDN / 100% Offline**: Never load external JS/CSS CDNs; draw the Dynamic Memory Curve Pro, sawtooth wave, 24h forgetting tide, and category efficiency bars with pure inline `<svg>` and CSS.
3. **No Blocked Browser APIs**: Never use `alert()`, `confirm()`, or `prompt()`; wrap all `localStorage` and `IndexedDB` calls in `try/catch`; include `document.execCommand('copy')` fallback.
4. **Edit-In-Place Discipline**: On follow-up edits, back up `output/<file>` to `intermediate/<file>.prev`, apply surgical exact-string patches, and run `check_web_app.py --previous ...` so zero features regress.
5. **Mandatory 3-Layer Verification Before `google:show_file`**:
   - `python3 skills/web-app-generation/scripts/check_web_app.py <output.html> --previous <prev.html>` -> `OK: no issues found.`
   - `node scripts/verify_studio.mjs <output.html>` -> `5/5 PASS`
   - `node scripts/boundary_stress_test.mjs` -> `12/12 PASS`
   - `google:load_file(filename=<abs_path>, render_images=true)` -> confirm **0 console errors** and single-line topbar layout.
