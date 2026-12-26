# Exam Review Studio Builder (v2.0)

An engineering-grade, cross-agent **Skill & Toolkit** for turning any batch of course notes, textbook photos, or exam key points into a polished, offline-capable single-file HTML exam review web app.

## What's Included

- **`SKILL.md`**: Standard Agent Skill specification (compatible with Gemini Skills, Codex CLI, Claude Code, Cursor, and custom agent orchestrators).
- **`AGENT_HANDOFF.md`**: Ready-to-paste handoff prompt for delegating review-app generation or auditing to another AI agent.
- **`cloudflare-worker/worker.js` & `wrangler.toml`**: Production-ready, zero-secret Cloudflare Worker proxy forwarding OpenAI-compatible requests to Google Gemini (`gemini-3.5-flash-lite`) so classmates get keyless AI tutoring without exposing your API key.
- **`scripts/verify_studio.mjs`**: Zero-dependency Node.js automated verification suite (JS syntax check, duplicate ID check, dark-mode sync check, `[hidden]` shield check, and 1,000-case MM/MMX-6 fuzz tests).

## Core Capabilities Built Into Every Generated App

1. **Single-File Offline Delivery**: 100% inline HTML/CSS/JS—works offline and shares directly in class group chats.
2. **Native-Grade Mobile & Desktop UX**: 2-column desktop split studio + one-handed mobile thumb-zone layout (collapsible topic drawer, horizontal card swipe, `16px` iOS zero-zoom inputs, native `enterkeyhint`, 1-tap clear mobile word-chip tray).
3. **Unified Light/Dark Frosted Glass Theme**: Synchronized `body.dark` + `[data-theme="dark"]` + `color-scheme: dark` with Gemini sparkle SVG branding.
4. **Fuzz-Tested MaiMemo MM/MMX-6 DSR Engine**: Real-timestamp recall probability `R(t) = 0.9^(t/S)`, difficulty mean reversion, anti-inflation guard, lapse-recovery floor, and `NaN`/clock-drift fault tolerance.
5. **3-Card Micro-Session + Mock Exam + Triple Persistence**: `localStorage` + `IndexedDB` + snapshot restore codes + JSON export/import.

## Quick Start

### 1. Run Automated Verification on Any Generated HTML
```bash
node scripts/verify_studio.mjs path/to/review_studio.html
```

### 2. Deploy the Keyless Cloudflare Worker AI Proxy
```bash
cd cloudflare-worker
npx wrangler secret put GEMINI_API_KEY
npx wrangler deploy
```
Then set `DEFAULT_PUBLIC_AI_PROXY` in your generated HTML to your deployed `https://<worker>.<subdomain>.workers.dev` URL. **Never commit real API keys to Git.**
