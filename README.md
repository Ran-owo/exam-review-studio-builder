# Exam Review Studio Builder (v3.0 — Multi-Agent Skill)

A production-grade, **cross-agent Skill** for turning any course notes, exam syllabus, or textbook photos into an **offline-capable, single-file HTML memorization & exam review studio** — featuring MaiMemo-style adaptive spaced repetition, a live Dynamic Memory Curve Pro dashboard, and automated 12-case boundary stress testing.

## What's New in v3.0
- **Ironclad `先背再默` Autopilot State Machine**: Pure-new 3-card study batches auto-shuffle into dictation after the 3rd card (zero manual mode switching); pure-due review batches go straight to dictation; anti-spoiler shield hides hints during cloze.
- **Online-Adaptive MM/MMX-6 DSR Engine**: Real wall-clock scheduling, `mmAdapt` online personal gain (`0.75×–1.35×`), rolling 12-review dynamic `Target R`, deterministic `prevD`-seeded fuzz preserving strict monotonicity (`Again <= Hard < Good <= Easy`).
- **Dynamic Memory Curve Pro (`📈 曲线`)**:
  - **0–100 Memory Efficiency Score & Sprint Rank Badge** (`🌱` → `⚡` → `🔥` → `💎` → `👑`)
  - **Interactive Log-Axis SVG** comparing Personal Curve vs. Standard Ebbinghaus vs. Reinforcement Forecast, with real empirical scatter dots & collision-free clickable card nodes
  - **Sawtooth Reinforcement Wave (`📈 锯齿跃升波`)** overlay
  - **Time-Travel Forgetting Scrub (`⏱️ 遗忘快进预览`)** laser cursor
  - **24h Forgetting Tide Forecast** + **Category Retention Efficiency Breakdown**
- **Engineering Hardening**: Full `mmAdapt` backup/restore in `BM2-` codes & JSON, XSS escaping, prototype-pollution guards, clock-drift & `NaN` resilience, single-line desktop topbar, dual dark-mode sync (`data-theme` + `body.dark`).

## Multi-Agent Adapters (Ready to Drop In)

| Agent / Platform | Files to Use | Install Location |
|---|---|---|
| **OpenAI Codex CLI** | `agents/codex/AGENTS.md` + `agents/codex/SKILL.md` | Project root `AGENTS.md` & `~/.codex/skills/exam-review-studio-builder/SKILL.md` |
| **Gemini (App / CLI)** | `agents/gemini/SKILL.md` | Skills Manager / `~/.gemini/skills/exam-review-studio-builder/SKILL.md` |
| **Google Antigravity** | `agents/antigravity/RULES.md` + `agents/antigravity/SKILL.md` | `.agent/rules/memory-studio.md` & `.agent/skills/exam-review-studio-builder/SKILL.md` |
| **Claude Code / Claude** | `agents/claude/CLAUDE.md` + `agents/claude/SKILL.md` | Project root `CLAUDE.md` & `.claude/skills/exam-review-studio-builder/SKILL.md` |
| **Universal / Other Agents** | Root `SKILL.md` + `AGENT_HANDOFF.md` | Paste `AGENT_HANDOFF.md` or attach the v3.0 ZIP |

## Automated Verification Suites
```bash
# 5-point static audit + 1,000-case MM/MMX-6 fuzz test
node scripts/verify_studio.mjs path/to/your_review_studio.html

# 12-case extreme boundary stress test (XSS, prototype pollution, clock drift, NaN, 40-node collision, Pro curve)
node scripts/boundary_stress_test.mjs
```

## Optional Keyless AI Proxy
Deploy `cloudflare-worker/worker.js` using `cloudflare-worker/wrangler.toml` and store your `GEMINI_API_KEY` as a Cloudflare secret (`wrangler secret put GEMINI_API_KEY`) so your shared single-file HTML never contains any API key.
