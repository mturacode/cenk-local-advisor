# Cenk Local Advisor — Karbonat President & Creative Director Edition (v5.3.0)

> **🎄 from the xmas gift from Turac to Cenk Gumuscuoglu, Happy New Year! ✨**

A bespoke, zero-vendor, offline cognitive & creative advisory suite forked from `local-advisor-suite v5.0.0`, tailored for **Cenk Gümüşçüoğlu** (Founder, Agency President & Creative Director / Head of Strategy at **[Karbonat](https://karbonat.com)**), and engineered for **Claude Desktop / Cowork**, Claude Code, Codex, ZCode, Cursor, OpenCode, and any `AGENTS.md`-compatible agent.

**29 provider-neutral skills · 116 offline CLI commands · 12 playbooks · Claude Desktop & Cowork compatible** (zero `bin/`, zero `hooks/`, zero `.mcp.json`, zero vendor lock-in).

---

## Built Around Karbonat's DNA (`karbonat.com`)

Karbonat stands out as an independent, full-service hybrid creative & digital agency built on commercial clarity, dedicated year-round **Marka Takımları (Brand Teams)**, low turnover, and pioneering AI + Hybrid production (from global Full-Shoot ATL films to Hybrid Shoot + AI-CGI and Zero-Set Full-AI/3D campaigns).

On top of the full **v5.0.0 self-evolving advisory stack** (`as-skill-evolve`, `as-grill-improve`, `as-competing-hypotheses`, `as-get-more-perspective v2`, `as-devil-advocate v3`), this edition adds:

### 1. Bespoke Agency President & Creative Director Skills
- **`as-brief-deconstructor`** (`brief-open`, `brief-tension`, `brief-scope`, `brief-check`) — Never execute a client brief verbatim. Separates raw asks from the real commercial business problem, pins human truth + brand truth + consumer tension (*içgörü*) + cross-channel platform idea, and protects the Marka Takımı with explicit out-of-scope walls before creative kickoff.
- **`as-creative-director-review`** (`cd-open`, `cd-score`, `cd-production`, `cd-rok-check`, `cd-verdict`) — 6-axis weighted creative scoring + logo-swap test, Karbonat's **Full-Shoot vs. Hybrid AI-CGI vs. Zero-Set Full-AI** production matrix (enforcing locked 3D packshots & brand-safety fit), and **RÖK (Reklam Özdenetim Kurulu) & AI IP/likeness** pre-flight gating (`GREENLIGHT` / `REWORK_CRAFT` / `KILL_CONCEPT`).
- **`as-agency-president`** (`agency-pitch-gate`, `agency-retainer-health`, `agency-team-check`, `agency-brief`) — Deterministic **Pitch Go/No-Go ROI & unpaid spec-trap gate**, **retainer burn & over-servicing audit** (>115% alert + effective hourly rate), and **Marka Takımı capacity & turnover protection** (>85% burnout alert) rendered into `PRESIDENT_DESK.md`.
- **`as-ai-visual-director`** (`vis-route`, `vis-anchor`, `vis-shot`, `vis-verify`) — Vendor-neutral **Claude Desktop AI Visual & Video Director** for Karbonat's Hybrid AI-CGI & Full-AI campaigns: routes exact copy/charts/storyboards to HTML/CSS code, enforces reference-first rules for real people, anchors recurring characters & 3D packshots across shots, stages pinned-frame video clips, and enforces a pixel-inspection QA loop (`PRODUCTION_BIBLE.md`).
- **`as-pitch-deck-craft`** (`deck-init`, `deck-slide`, `deck-qa`, `deck-check`) — **Claude Desktop Pitch Deck & Client Document Craft**: assertion-led slide blueprints with automatic `>65`-word wall-of-text warnings, anti-AI-slop brand-creative rules & Klein Blue Swiss Editorial system (`brand-creative-decks.md`), leftover placeholder scanning, aspect-ratio lock, and a ruthless Visual QA bug-hunt loop (`DECK_QA.md`).
- **`as-design-asset-studio`** (`asset-theme`, `asset-plan`, `asset-check`) — **Claude Desktop Visual Design Studio**: 11 curated theme palettes (10 Theme Factory hex/font systems + `klein-swiss-editorial` CSS `:root` tokens), **21×21 Infographic Layout × Visual Style Matrix** (from `baoyu-infographic`), exact pixel canvases (`1080x1350`, `1080x1920`, `1200x675`, A3 poster), and HTML/SVG asset pre-flight checks (`ASSET_BRIEF.md`).
- **`as-editorial-showcase`** (`editorial-scaffold`, `editorial-check`) — **Claude Desktop Editorial Magazine & Campaign Microsite Showcase**: zero-dependency single-file HTML `magazine-spread` (Photo Magazine aesthetic for agency case studies & annual reports) and 5-section `campaign-microsite` prototypes ready to render directly in Claude Desktop Artifacts with responsive/inline-CSS QA verification.

### 2. Karbonat-Native Panel Presets, Red-Team Archetypes & Playbooks
- **`as-get-more-perspective`** gains **`--preset agency`** (`client-cmo`, `creative-director`, `brand-strategist`, `executive-producer`, `consumer-voice`) and **`--preset pitch`** (`procurement-skeptic`, `cmo-buyer`, `rival-agency`, `finance`, `creative-director`).
- **`as-devil-advocate`** gains **`campaign`** and **`agency-pitch`** archetypes (13 total) alongside Cognitive Bias Audits (`devil-bias`) and Red-Team Rival Counter-Theses (`devil-counter`).
- **4 Karbonat Agency Playbooks** (12 total): **`win-pitch`**, **`launch-campaign`**, **`protect-retainer`**, and **`build-pitch-deck`**.

### 3. Evidence-Hardened Skill Evolution (`as-skill-evolve`)
Every complex request adapts routed skills **ephemerally** (`evolve-adapt`) while keeping canonical `SKILL.md` files strictly read-only and SHA-256 pinned, with optional gated durable overlays (5-slot cap, 0-regression probe, anti-sycophancy gate, byte-for-byte snapshot rollback).

---

## Quick Install

### Claude Code Plugin
```text
/plugin marketplace add https://github.com/mturacode/cenk-local-advisor
/plugin install cenk-local-advisor@cenk-local-advisor
```

### Project / Global Install (6 Hosts: Claude Code, Codex, ZCode, Cursor, OpenCode, generic)
```bash
git clone https://github.com/mturacode/cenk-local-advisor.git
cd cenk-local-advisor/suite
./run_tests.sh                                  # Full test suite (zero dependencies)
python3 install.py --project ~/my-workspace --gitignore
```

Full documentation: [suite/README.md](suite/README.md) · Installation guide: [INSTALL.md](INSTALL.md) · License: Apache-2.0.

---

*from the xmas gift from Turac to Cenk Gumuscuoglu, Happy New Year!*
