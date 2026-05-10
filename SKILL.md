---
name: design-orchestrator
description: Coordinates a design build across all installed design skills (emil-design-eng, ui-ux-pro-max, ckm:brand, ckm:design, ckm:design-system, ckm:ui-styling, ckm:banner-design, ckm:slides, frontend-design, brand-guidelines, theme-factory, canvas-design, algorithmic-art). Activate this skill whenever a design task spans more than one concern — e.g. when the user wants to build a website, design a brand, ship a feature with new UI, produce campaign assets, or anything where brand voice, design tokens, components, motion, and marketing material must stay coherent. Use it BEFORE invoking any single design skill if the request is fuzzy ("design the dashboard", "make this look nice", "build the landing page"), because lone skills produce fragmented work — colors don't match tokens, animations clash with brand personality, slides don't reuse the same fonts as the UI. Also use when the user explicitly asks for a "design lead", "art direction", "creative direction", or wants the result to feel professional and unified. The orchestrator decomposes the task, sequences the work, hands off correctly between specialists, and runs the final coherence + quality gate.
---

# Design Orchestrator

A meta-skill. It does not draw, code, or write copy. Its job is to make sure the right specialist skill works on the right slice of the problem at the right time, with the right inputs, so the final delivery feels like one designer's hand.

Most design failures in agent-driven workflows come from fragmentation: brand colors are picked in isolation from the typography decision, the typography is picked in isolation from the component library, the component library is picked in isolation from the motion design, and the marketing slides reuse none of it. Each individual skill output is fine. The aggregate is incoherent. The orchestrator exists to prevent this.

## How to use this skill

1. Read the task. Form an intent (see "Intent triage").
2. Check what design foundation already exists in the project (`DOCS/`, `tokens.json`, `brand.md`, existing components, `tailwind.config`, etc.). Skip phases that are already done.
3. Plan the phases needed using the **Workflow** section.
4. For each phase, route to the correct specialist skill using the **Skill Registry**. Pass the required inputs forward — do not let the next skill start cold.
5. After each phase, capture the output as a durable artifact (file, token JSON, color list, type scale, asset path) so the next skill can build on it instead of guessing.
6. Run the **Final Coherence Gate** before declaring done.

## Intent triage

Match the user's request to one of these archetypes. If it spans more than one, run them in sequence (top-to-bottom is the natural order).

| Archetype | Trigger phrases | Phases needed |
|---|---|---|
| **New brand from scratch** | "design a brand", "build a brand identity", "we don't have a brand yet" | Foundation → Identity assets → System → UI → Marketing → Polish |
| **New product UI on existing brand** | "build the dashboard", "design the landing page", "ship the feature UI" | Audit → System (if missing) → UI → Polish |
| **Marketing campaign** | "campaign assets", "social posts", "launch banners", "investor deck" | Audit → Asset batch → Polish |
| **Single-asset request** | "make this banner", "draw this icon", "write this slide deck" | Audit (light) → Single specialist → Polish |
| **Design audit / critique** | "review my UI", "is this on-brand", "does this animate right" | Polish (review-only mode) |
| **Theme/skin only** | "switch to dark mode", "rebrand the colors", "give it a brutalist look" | System (theme delta) → UI re-skin → Polish |

If the user's intent is genuinely ambiguous, ask one short question. Do not start work on the wrong archetype — that wastes more of their time than the question costs.

## Workflow phases

Each phase has a clear input, a clear output, and a default specialist. You can swap specialists if the user has a stronger preference, but the artifact contract stays the same.

### Phase 1 — Foundation (brand)

**Goal:** establish voice, personality, audience, do/don't, name+tagline, brand archetype.

**Input:** business description, target audience, competitors (if any), constraints.

**Output artifact:** `brand.md` containing voice, personality adjectives, do/don't list, audience description, and tone examples.

**Default specialist:** `ckm:brand` for full identity work; `brand-guidelines` (Anthropic) for lighter-weight do/don't documentation.

**Why this comes first:** every later skill — color, type, motion, copy — needs this to make non-arbitrary choices. Skipping it forces specialists to invent a brand on the fly, and they invent different brands.

### Phase 2 — Identity assets

**Goal:** logo, color palette, typography pairing, primary illustration/photography style.

**Input:** `brand.md`.

**Output artifacts:**
- `logo.svg` (and variants: full, mark, monochrome)
- `palette.json` (named colors, semantic roles: primary, accent, surface, fg, etc.)
- `typography.json` (display, body, mono with Google Fonts URLs and fallbacks)

**Default specialists:**
- Logo + icons → `ckm:design` (its Gemini-backed logo/icon generation)
- Color palette + font pairing → `ui-ux-pro-max` (curated 161 palettes + 57 pairings, far better than ad-hoc picks)
- Generative or art-direction-heavy imagery → `algorithmic-art` or `canvas-design`

**Why these together:** color and type must be picked as a pair. Picking color first then forcing type to match (or vice versa) yields uglier results than treating them as a system.

### Phase 3 — Design system (tokens + components)

**Goal:** translate identity assets into a usable token tree and a component spec.

**Input:** `palette.json`, `typography.json`, `brand.md`.

**Output artifacts:**
- `tokens.json` (three layers: primitive → semantic → component, per design-system best practice)
- `theme.css` (CSS variables) or `tailwind.config.js` (Tailwind theme extension)
- Component spec list (what components are needed for the product)

**Default specialists:**
- Token architecture → `ckm:design-system`
- Tailwind/shadcn implementation → `theme-factory` (Anthropic) for theme generation, then `ckm:ui-styling` for component-level work

**Why before UI:** if the UI specialist starts component work without tokens, every component hard-codes colors and spacing. Refactoring later is painful.

### Phase 4 — UI implementation

**Goal:** build the actual screens / pages / components.

**Input:** tokens, component spec, page-level requirements (routes, content, states).

**Output artifacts:** working components, pages, and a documented Storybook-style index of states (default, hover, active, focus, disabled, loading, empty, error).

**Default specialists:**
- Distinctive, opinionated visual language → `frontend-design` (Anthropic) — it deliberately avoids generic AI aesthetics
- Style/UX rigor across many products + style options → `ui-ux-pro-max`
- Concrete shadcn/ui + Tailwind component implementation → `ckm:ui-styling`

**Pick one as primary, use others as critics.** Two skills writing the same component in parallel produces conflicts. One builds; others review.

### Phase 5 — Marketing & supporting assets

**Goal:** anything user-facing that isn't the core product UI — banners, social posts, slides, ads, OG images, email templates.

**Input:** tokens, identity assets, brand voice, message.

**Output artifacts:** the assets, in the right dimensions, ready to ship.

**Default specialists:**
- Banners (social, ads, web hero, print) → `ckm:banner-design`
- Decks / strategic presentations → `ckm:slides`
- Catch-all when one project needs many of these → `ckm:design` (it bundles banner, icon, social photo, slide tooling)

**Why after UI:** marketing assets cite the product. If they're made before the product UI is locked, they go stale immediately.

### Phase 6 — Polish & coherence gate (always run)

**Goal:** catch the invisible details that separate "fine" from "loved".

**Input:** the entire deliverable so far.

**Output:** a Before/After review and a list of fixes.

**Default specialists:**
- Animation, micro-interactions, easing, durations, transform-origin, gesture feel → `emil-design-eng` (the Before/After table format)
- UX guidelines audit, accessibility, responsive behavior, chart choices → `ui-ux-pro-max` in review mode
- Brand compliance → `ckm:brand` or `brand-guidelines`

This phase is mandatory. Skipping it is the most common cause of "the AI made it but it feels off."

## Skill registry (quick reference)

When in doubt, this is the routing table.

| Need | Skill |
|---|---|
| Brand voice, personality, do/don't | `ckm:brand` |
| Brand do/don't (lighter, Anthropic style) | `brand-guidelines` |
| Curated color palettes + font pairings | `ui-ux-pro-max` |
| Logo / icon / mark (AI-generated) | `ckm:design` |
| Generative / canvas / illustration art | `algorithmic-art`, `canvas-design` |
| Design tokens architecture | `ckm:design-system` |
| Tailwind theme generation | `theme-factory` |
| shadcn/ui + Tailwind components | `ckm:ui-styling` |
| Distinctive, non-generic UI | `frontend-design` |
| Broad UI/UX intelligence + many styles | `ui-ux-pro-max` |
| Banners (social/ads/web/print) | `ckm:banner-design` |
| HTML slide decks with charts | `ckm:slides` |
| Multi-asset bundle (one project, many outputs) | `ckm:design` |
| Animation / micro-interaction critique | `emil-design-eng` |
| Final UX/A11y review | `ui-ux-pro-max` (review mode) |

## Hand-off conventions

Specialists work better when fed the same shape of input every time. When routing, always include:

1. **The brand summary** — 2-3 sentences from `brand.md`. Even pure-visual skills produce sharper output when they know who it's for.
2. **The token excerpt that matters** — don't dump all tokens; pass only what this phase needs (e.g., banner skill needs `palette.json` + `typography.json`, not the full component token tree).
3. **The constraint list** — platform, dimensions, accessibility level, dark mode required y/n, motion-allowed y/n.
4. **The success criterion** — what "done" looks like for this artifact, in one sentence.

If you do not have one of these, decide if you should produce it (Phase 1/2/3 output) or ask the user — never have the specialist invent it silently.

## Final coherence gate

Before declaring the work done, walk this checklist explicitly. Output it as a markdown table for the user (this makes coherence problems visible — invisible coherence problems are the ones that ship).

| Check | Pass criteria |
|---|---|
| **Token usage** | All UI components reference tokens (no hardcoded hex/px). Marketing assets use the same tokens. |
| **Typography reuse** | Same display font in product UI, marketing, and slides — or an intentional, documented variant. |
| **Voice consistency** | Microcopy, marketing copy, and slide copy all match the voice rules in `brand.md`. |
| **Motion fits brand** | Animation easing/duration matches brand personality (playful brand → bouncier; serious → crisp `ease-out` ≤200ms). Apply emil-design-eng's rules. |
| **State coverage** | Every interactive component has hover, active, focus-visible, disabled. Every async surface has loading + error + empty. |
| **Accessibility** | Contrast ≥4.5:1 for body, ≥3:1 for large text. `prefers-reduced-motion` honored. Keyboard reachable. |
| **Responsive integrity** | Layouts work at 360px, 768px, 1280px, 1920px without overflow or layout breakage. |
| **Cross-asset alignment** | A teammate looking at the OG image, the landing page, and the slide deck side-by-side recognizes them as one product. |

If any row fails, route the fix to the right specialist (see registry) — do not patch it ad-hoc inside the orchestrator.

## Common pitfalls (and how to avoid them)

- **Specialist sprawl.** Calling five skills in parallel for the same artifact. They will produce five inconsistent versions. Pick one builder, the rest are reviewers.
- **Skipping foundation under time pressure.** "Just build the landing page real quick." This guarantees rework. Spend 5 minutes on `brand.md` + `palette.json` first; it pays for itself by the second component.
- **Treating `ckm:design` as a router.** It is itself a multi-asset specialist. Use it when one project legitimately needs several of its outputs (logo + banner + icons + slides). Don't treat it as a shortcut around the orchestrator — it doesn't run the coherence gate.
- **Re-picking palette per asset.** A new color palette for the banner that doesn't match the product UI palette. Pin the palette once in Phase 2 and reuse it in every later phase.
- **No motion budget.** If the user says "professional dashboard for finance", the motion specialist must know that — otherwise it'll add bouncy springs that feel wrong. Always include personality in the hand-off (see "Hand-off conventions").
- **Polish phase as an afterthought.** The polish phase finds problems that need 30-second fixes if caught now and 30-minute rebuilds if caught after handoff. Always run it.

## When NOT to use this skill

- The user asks for a single, well-scoped artifact and has already provided brand + tokens. Just route to the specialist directly.
- The user is iterating on existing work and only one specialist's domain is in scope ("change the dropdown easing"). Go straight to `emil-design-eng`.
- The user explicitly opts out: "skip the orchestration, just give me the banner."

In these cases, document the choice in one line ("skipping orchestrator: single-asset request, brand + tokens already in repo") and proceed.
