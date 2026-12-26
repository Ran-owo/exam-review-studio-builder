# Cross-Agent Handoff Instructions

Use this package with any coding or research agent (Codex CLI, Claude Code, Cursor, Gemini, etc.):

1. Read `SKILL.md` in full before writing or modifying any exam review HTML app.
2. Extract all exam points strictly from the user's supplied notes/photos/documents—never invent textbook formulas or thresholds.
3. Build a single self-contained `.html` file following all 7 steps in `SKILL.md`.
4. Before delivering, run:
   ```bash
   node scripts/verify_studio.mjs <generated_file.html>
   ```
   and confirm all checks (including the 1,000-case MM/MMX-6 fuzz test) pass with exit code `0`.
5. Never embed real API keys in the HTML or repository; reference the user's Cloudflare Worker proxy URL (`cloudflare-worker/worker.js`) instead.
