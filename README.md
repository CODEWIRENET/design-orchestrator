# design-orchestrator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A meta-skill for [Claude Code](https://github.com/anthropics/claude-code) that coordinates design work across multiple specialist skills so the final delivery feels like one designer's hand — not five disconnected tools that happened to ship in the same project.

> Most design failures in agent-driven workflows come from fragmentation: brand colors picked in isolation from typography, typography in isolation from components, components in isolation from motion, marketing assets reusing none of it. Each individual skill output is fine. The aggregate is incoherent. The orchestrator exists to prevent this.

## What it does

Takes a fuzzy design request — *"build the landing page"*, *"design the brand"*, *"make this look nice"* — and:

1. **Triages intent** — picks one of six archetypes (new brand, new product UI, marketing campaign, single asset, audit, theme/skin).
2. **Plans the phases** — Foundation → Identity → System → UI → Marketing → Polish.
3. **Routes each phase** to the right specialist skill with the right inputs.
4. **Captures durable artifacts** between phases (`brand.md`, `palette.json`, `tokens.json`, ...) so the next skill builds on a real foundation, not guesses.
5. **Runs the coherence gate** at the end — token usage, voice consistency, motion-fits-brand, accessibility, responsive integrity, cross-asset alignment.

It does not draw, code, or write copy itself. Its job is sequencing and hand-off.

## Install

```bash
# As a Claude Code skill
git clone https://github.com/CODEWIRENET/design-orchestrator.git ~/.claude/skills/design-orchestrator
```

Or copy `SKILL.md` into any folder Claude Code reads as a skill source.

## Use

In any Claude Code session:

```
"design the brand for our new SaaS product"
"build the landing page — make it feel professional"
"give me five website variants for codewire.net"
"audit my UI — does this animate right?"
```

The orchestrator activates automatically for fuzzy multi-concern design requests. You can also invoke it explicitly: *"use design-orchestrator to coordinate this."*

## Skills it coordinates

The orchestrator routes to specialist skills based on the phase. Each one is its own installable skill — install the ones you want available; the orchestrator skips phases whose specialist isn't installed.

### Anthropic plugins (from [`anthropics/claude-code`](https://github.com/anthropics/claude-code))

| Skill | Used in phase |
|---|---|
| [`frontend-design`](https://github.com/anthropics/claude-code) | Phase 4 — distinctive, opinionated UI implementation |
| [`brand-guidelines`](https://github.com/anthropics/claude-code) | Phase 1 — lighter-weight do/don't documentation |
| [`theme-factory`](https://github.com/anthropics/claude-code) | Phase 3 — Tailwind theme generation |
| [`canvas-design`](https://github.com/anthropics/claude-code) | Phase 2 — generative / illustration art |
| [`algorithmic-art`](https://github.com/anthropics/claude-code) | Phase 2 — algorithmic / generative imagery |

Install via `/plugin marketplace add anthropics/claude-code` and `/plugin install <name>@claude-code-plugins`.

### Third-party `ckm:` namespace

The `ckm:` skills form a coherent design suite. Install them as a bundle:

| Skill | Used in phase |
|---|---|
| `ckm:brand` | Phase 1 — brand voice, personality, do/don't |
| `ckm:design` | Phase 2 — logo + icon generation, multi-asset bundles |
| `ckm:design-system` | Phase 3 — design tokens architecture |
| `ckm:ui-styling` | Phase 4 — shadcn/ui + Tailwind component implementation |
| `ckm:banner-design` | Phase 5 — banners (social/ads/web/print) |
| `ckm:slides` | Phase 5 — HTML slide decks with charts |

### Open source companion skills

| Skill | Purpose |
|---|---|
| [`emil-design-eng`](https://github.com/emilkowalski) | Phase 6 — animation, micro-interactions, "feel" critique |
| [`ui-ux-pro-max`](https://github.com/) | Phase 2 + 4 — 161 curated palettes, 57 font pairings, 99 UX guidelines, review mode |

## The six phases

```
Phase 1 ─ Foundation              brand.md (voice, audience, do/don't)
            ↓
Phase 2 ─ Identity assets         logo.svg, palette.json, typography.json
            ↓
Phase 3 ─ Design system           tokens.json, theme.css, component spec
            ↓
Phase 4 ─ UI implementation       working components, pages, state coverage
            ↓
Phase 5 ─ Marketing & support     banners, slides, OG images, emails
            ↓
Phase 6 ─ Polish & coherence      Before/After review, fix list, gate report
```

Phases 1–3 are the foundation; skipping them forces specialists to invent inconsistent things on the fly. Phases 4–5 are where work ships. Phase 6 is mandatory and never optional — it catches what the other phases couldn't see in isolation.

## The intent triage

| Archetype | Trigger phrases | Phases needed |
|---|---|---|
| New brand from scratch | "design a brand", "build a brand identity" | All six |
| New product UI on existing brand | "build the dashboard", "design the landing page" | Audit → System → UI → Polish |
| Marketing campaign | "campaign assets", "social posts", "investor deck" | Audit → Asset batch → Polish |
| Single-asset request | "make this banner", "draw this icon" | Audit (light) → Single specialist → Polish |
| Design audit / critique | "review my UI", "is this on-brand" | Polish (review-only mode) |
| Theme/skin only | "switch to dark mode", "rebrand the colors" | System (theme delta) → UI re-skin → Polish |

## The coherence gate (Phase 6)

Always runs before declaring done. Outputs a markdown table the user can read:

| Check | Pass criteria |
|---|---|
| Token usage | All UI components reference tokens (no hardcoded hex/px) |
| Typography reuse | Same display font in product UI, marketing, and slides |
| Voice consistency | Microcopy / marketing / slide copy match `brand.md` |
| Motion fits brand | Animation easing/duration matches brand personality |
| State coverage | Every interactive component has hover/active/focus/disabled |
| Accessibility | Contrast ≥4.5:1 body, ≥3:1 large text, `prefers-reduced-motion` honored |
| Responsive integrity | Layouts work at 360 / 768 / 1280 / 1920 px |
| Cross-asset alignment | OG image, landing page, slide deck all look like one product |

If any row fails, the orchestrator routes the fix back to the right specialist — it never patches ad-hoc itself.

## When NOT to use this skill

- The user asks for a single, well-scoped artifact and has already provided brand + tokens. Route directly.
- The user is iterating on existing work and only one specialist's domain is in scope (*"change the dropdown easing"*). Go straight to `emil-design-eng`.
- The user explicitly opts out: *"skip the orchestration, just give me the banner."*

In these cases, document the choice in one line and proceed.

## Why this exists — read the article

The Codewire wiki has a longer-form walkthrough of the orchestrator, including the rationale for meta-skills, common pitfalls, and how it shaped the codewire.net website itself:

> [Coherent design across many specialists](https://codewire.net/wiki/design-orchestrator.html)

## License

MIT — see [LICENSE](LICENSE).

## Companion skills from CODEWIRENET

- [`security-audit`](https://github.com/CODEWIRENET/security-audit) — gate before installing any external dependency.
- [`claude-history`](https://github.com/CODEWIRENET/claude-history) — version-control your `~/.claude/` folder.
