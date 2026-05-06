# Social Media Agency OS

> © 2026 **[Usama Ali](https://www.linkedin.com/in/usamaalipk/)** — Agentic AI Expert · Licensed under [CC BY-NC-ND 4.0](LICENSE)

A complete AI-powered content production system for personal brands and agencies.
Takes a client from raw onboarding answers to **90 days of platform-ready content** — across TikTok, Instagram, LinkedIn, and Facebook — with full research, strategy, hooks, scripts, captions, and hashtags.

Built on the **WAT framework** (Workflows · Agents · Tools). Every step is documented, repeatable, and runs with Claude Code.

---

## Quick Start

```bash
npx create-social-media-agency-os my-agency
cd my-agency
```

The CLI provisions a Python virtual environment, copies the full template, and prompts for API keys. After setup, open `.env` and fill in Notion page IDs and Make.com webhook URLs (see `template/docs/guides/deploy.md`).

Then launch your AI and say: **`Run Agent 0 for [Client Name]`**

---

## Agent Architecture

```
                    ┌─────────────────────────────────────┐
                    │         CLIENT ONBOARDING           │
                    │  23-question intake form / .txt file│
                    └──────────────────┬──────────────────┘
                                       │
                                       ▼
                    ┌─────────────────────────────────────┐
                    │     AGENT 0 — Brand Foundation      │
                    │  00a Profile Parser                 │
                    │  00b Niche Validator                │
                    │  00c Brand Positioner               │
                    │  00d Pain Mapper                    │
                    │  00e Foundation Writer              │
                    │  → brand-foundation.md              │
                    └──────────────────┬──────────────────┘
                                       │
                                       ▼
                    ┌─────────────────────────────────────┐
                    │   AGENT 1 — Research + Strategy     │
                    │  00a Niche Discovery                │
                    │  00b Competitor Intelligence        │
                    │  01a Business Research ──┐          │
                    │  01b Audience Research ──┤          │
                    │       01c Niche Definition          │
                    │       01d Content Pillars           │
                    │       01e Strategy Builder          │
                    │  → research files + calendar        │
                    └──────────────────┬──────────────────┘
                                       │
                                       ▼
                    ┌─────────────────────────────────────┐
                    │    AGENT 2 — Hook Generation        │
                    │  02a Trend Scanner                  │
                    │  02b–02e Platform Hook Writers      │
                    │  02f Hook Review                    │
                    │     (4Cs · Wrapping Paper · Trust)  │
                    │  → approved platform hooks          │
                    └──────────────────┬──────────────────┘
                                       │
                                       ▼
                    ┌─────────────────────────────────────┐
                    │    AGENT 3 — Content Creation       │
                    │  03a Video Scripts                  │
                    │  03b Carousel Content               │
                    │  03c Text Posts                     │
                    │  03d Captions + Hashtags            │
                    │  03e Content Review + Humaniser     │
                    │  → fully-written posts              │
                    └──────────────────┬──────────────────┘
                                       │
                                       ▼
                    ┌─────────────────────────────────────┐
                    │   AGENT 4 — Publish  [coming soon]  │
                    │   AGENT 5 — Analytics [coming soon] │
                    └─────────────────────────────────────┘
```

> In Agent 1, sub-agents 01a and 01b run in parallel.

---

## Modes

| Mode | When to use | Requires |
|------|-------------|----------|
| `MODE=notion` | Full cloud workflow — Notion stores all data, Make.com automates intake | NOTION_TOKEN + Make.com |
| `MODE=local` | No external services — all outputs to local files and CSV | Python 3.10+ only |

Set once in `.env`. All scripts and agents read it automatically.

**Local mode output per client:**
```
clients/{slug}/
  brand-foundation.md
  strategy-context.md
  competitor-intelligence.md
  marketing-context.md
  niche-selection.md
  research/
    business-research.md
    audience-research.md
    niche-definition.md
    content-pillars.md
  content-calendar/
    calendar.csv          ← N posts per platform (hook · script · caption · hashtags)
```

Post counts are **dynamic** — set per client via `calendar-config.json` (duration, frequency tier, platforms). Not hardcoded.

---

## Content Frameworks Built In

| Framework | Used In | What It Does |
|-----------|---------|-------------|
| **Caleb Ralston Structure** | Agent 3 scripts | Context → Principle → Story → Tactic → Example → Link → CTA |
| **4Cs** | Hook review | Call Out / Credibility / Compass / Core Learning |
| **Wrapping Paper** | Hook generation | Painful Gift wrapped in a scroll-stopping hook |
| **Trust-over-virality** | Hook review | Filters out shock-bait that damages brand trust |
| **Profile-as-Signal** | Agents 0–1 | Intake answers are hypothesis — research is truth |
| **Eye of Sauron** | Content strategy | Single dominant content angle per platform |

---

## Skills Library

110+ skills across 6 categories. All are plain markdown files — no plugin required. Read with the Read tool and follow.

| Category | Highlights |
|----------|-----------|
| `research/` | TikTok scraping, Instagram analysis, video hook breakdown, content planning |
| `youtube/` | Transcripts, channel benchmarking, outlier detection, playlist analysis |
| `marketing/` | Content strategy, copywriting, marketing psychology, paid ads |
| `social-media/` | TikTok marketing, LinkedIn content, Meta ads, Postbridge growth, carousels |
| `personal-brand/` | 6-pillar brand system: foundation, positioning, strategy, creation, operations |
| `utils/` | Humanizer (mandatory final pass), Notion UI design |

Full index: [`template/system/skills/INDEX.md`](template/system/skills/INDEX.md)

---

## Project Structure

```
Social Media Agency OS/
│
├── README.md                    ← This file
├── CLAUDE.md                    ← AI agent instructions (contributors + internal dev)
├── CHANGELOG.md
├── package.json                 ← npm package config
├── bin/cli.js                   ← npx installer
│
└── template/                    ← The product (everything customers install)
    ├── CLAUDE.md                ← End-user agent instructions (read this to run the pipeline)
    ├── .env.example             ← All required env vars
    ├── requirements.txt
    ├── system/
    │   ├── workflows/           ← SOPs, one AGENT.md per stage
    │   │   ├── 00_intake/       ← Client onboarding
    │   │   ├── 01_brand_foundation/  ← Agent 0 (5 sub-agents)
    │   │   ├── 02_research/          ← Agent 1 (7 sub-agents)
    │   │   ├── 03_hooks/             ← Agent 2 (6 sub-agents)
    │   │   ├── 04_content/           ← Agent 3 (5 sub-agents)
    │   │   ├── 05_publish/           ← Agent 4 [not built]
    │   │   └── 06_analytics/         ← Agent 5 [not built]
    │   ├── tools/
    │   │   ├── content/         ← Calendar builder + content generator
    │   │   ├── notion/          ← Notion API write scripts
    │   │   ├── skills/          ← Skill loader + validators
    │   │   └── utils/           ← config.py, storage.py
    │   └── skills/              ← 110+ skill markdown files
    ├── clients/
    │   └── _template/           ← Blank client folder (copy per client)
    └── docs/
        ├── wiki/                ← Karpathy LLM-Wiki (agent-optimised knowledge base)
        └── guides/              ← deploy.md · onboard-client.md · run-pipeline.md
```

---

## Pipeline Status

| Stage | Agent | Status |
|-------|-------|--------|
| Client Intake | — | ✅ Built |
| Brand Foundation | Agent 0 | ✅ Built |
| Research + Strategy | Agent 1 | ✅ Built |
| Hook Generation | Agent 2 | ✅ Built |
| Content Creation | Agent 3 | ✅ Built |
| Publish | Agent 4 | 🔜 Coming soon |
| Analytics | Agent 5 | 🔜 Coming soon |

---

## Built With

- **Claude Code** — AI orchestration across all agents and sub-agents
- **Python 3.10+** — pipeline tooling and API integrations
- **Apify** — TikTok and Instagram scraping (competitor research)
- **Gemini AI** — Video content analysis (hook + structure breakdown)
- **TubeLab** — YouTube outlier detection (optional)
- **Notion API** — Client workspace and content calendar (Notion mode)
- **Make.com** — Intake automation and calendar generation (Notion mode)

---

## Developer

**Usama Ali** — Agentic AI Expert

Designed and built this system end-to-end — WAT framework architecture, agent pipeline, sub-agent logic, content frameworks, and dual-mode infrastructure.

- LinkedIn: [linkedin.com/in/usamaalipk](https://www.linkedin.com/in/usamaalipk/)
- GitHub: [github.com/UsamaAli-PK](https://github.com/UsamaAli-PK)

If this system saved you time, give it a star ⭐ and connect on LinkedIn.
