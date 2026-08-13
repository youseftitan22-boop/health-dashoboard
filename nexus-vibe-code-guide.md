# Nexus — Full Build Guide for AI Coding Sessions

Paste this whole thing in at the start of a Claude Code / Cursor / similar
session. It's written so an AI picking this up cold — with no memory of
prior sessions — builds the right thing, at the right quality, in the
right order, and actually proves it works before saying it's done.

---

## 0. Read before writing a single line

This repo is not a fresh scaffold. Read these four files in full before
touching anything:

- `DESIGN.md` — the design system. Every color, font, spacing, and motion
  decision in this app traces back to this file. If you're about to pick
  a color or animation timing that isn't in here, stop and re-derive it
  from a token that is.
- `nexus-longevity-web-PRD.md` — product spec, judging criteria, explicit
  non-goals, and a risk section that tells you what to cut first if
  you're behind schedule. Read the risk section twice.
- `README.md` — current status. Trust this over your own assumptions
  about what's built; it's kept accurate on purpose.
- `content/*.json` `_readme` fields — the domains, interaction effects,
  and playbook items are the product's actual intellectual property. Read
  the citations before extending them.

If any of these files are missing or look stale relative to the actual
code, say so before proceeding — don't guess.

---

## 1. Non-negotiable constraints

These override any instinct you have to "improve" or "modernize" the
design. They are not style suggestions.

**Palette** — exactly `abyss #0B1613`, `loam #16241F`, `marrow #E8B04B`,
`rust #C1553B`, `lichen #7FA894`, `bone #F5F1E8`. No pure black, no pure
white, no other colors, ever, for anything.

**Typography** — Fraunces (display: app name, Network Integrity Score,
section headers), IBM Plex Sans (body/UI), IBM Plex Mono (stats,
citations, XP/streak numbers). Nothing else.

**No AI-generated-health-app clichés.** No neon-on-black circuit-board
network look. No clinical white/blue medical dashboard. No cream/serif/
terracotta combo. DESIGN.md's section 0 and 2 explain exactly why each of
these is wrong for this specific product — re-read them if you feel the
pull toward any of these defaults, because this exact brief is the one
most likely to produce them by accident.

**The Web is the hero.** Full-bleed, not a card in a grid. Everything
else on screen exists to frame it.

**Content discipline.** Never invent a new domain, interaction edge, or
playbook item without a real, checkable citation. Never write specific
dosages, brand names, or anything that reads as prescriptive medical
advice — categories and cited behavioral methods only. This is a judged
"Health Impact & Rigor" criterion, not a style preference.

**Copy discipline** (DESIGN.md section 4) — name things by what the user
controls ("Log tonight's sleep," not "Submit sleep data"). The disclaimer
is always the same wording, always visible, never gated behind a tap. The
weakest-node line is always specific and causal, never generic advice.

---

## 2. The actual quality bar — how to not produce something that feels AI-built

"Vibe code it" is an instruction to move fast, not an instruction to skip
craft. Concretely, that means:

- **No ad-hoc magic numbers.** Every color, radius, spacing value, and
  animation duration should trace to a token in DESIGN.md or an existing
  pattern already in the codebase. If you catch yourself writing `#e8b04a`
  instead of `var(--marrow)`, or `580ms` instead of the spec'd `600ms`,
  stop and fix it before moving on.
- **Every interactive element has a real hover/pressed/disabled state,**
  not just a default and nothing else. A button that only looks correct
  in its resting state isn't finished.
- **Every animation has a `prefers-reduced-motion` fallback.** Not "most"
  — every one. Check this explicitly before calling a feature done.
- **No placeholder content dressed as real content.** If a citation isn't
  real, don't write a fake-sounding one — flag the gap instead and leave
  it visibly incomplete, or ask.
- **No silent failure states.** If check-in data doesn't load, if
  localStorage is unavailable, if a domain has no playbook items in the
  current severity range — the UI should say something honest, not
  render blank or crash.
- **Match the existing code's voice.** This codebase comments *why*, not
  *what* — read a few existing comments in `lib/scoring-engine.ts` or
  `lib/personal-calibration.ts` before adding your own, and match that
  register instead of defaulting to generic boilerplate comments.
- **Don't add a dependency to solve something the design system already
  solves.** Check `app/globals.css` and existing components for an
  existing pattern before reaching for a new library.

---

## 3. Definition of done — for every single change

Never report a feature as finished without actually doing these, in
order, and showing the output:

1. `npx tsc --noEmit` — zero errors.
2. `npm run test` (or `npx vitest run`) — all existing tests still pass,
   plus new tests for any new scoring/calibration logic.
3. `npm run build` — clean production build, zero warnings. If Next.js
   flags a deprecation, fix it now, don't defer it.
4. **Actually run it and look at it.** Boot the dev server, interact with
   the real feature (click it, tap it, trigger the animation), and
   confirm it looks and behaves the way DESIGN.md describes — not just
   that it compiles. A feature that type-checks but was never actually
   viewed in a browser is not done.
5. Check the specific DESIGN.md/PRD section the feature maps to and
   re-read it once more against what you just built, line by line.

If you can't run a browser in your environment, say so explicitly rather
than claiming visual confirmation you don't have.

---

## 4. Build order (work through these in sequence — don't skip ahead)

This mirrors the project's own risk-aware build plan: cut from the bottom
of this list if time runs short, never from the top.

### Phase 1 — Content depth (do this first, every time)
- Audit `content/interaction-effects.json`: currently ~4 edges. Add up to
  6 total, each with a real citation you've actually read. Strong
  unclaimed candidates per the PRD: Nutrition↔Movement, Social
  Connection↔Stress.
- Audit `content/playbook-catalog.json`: confirm every domain has
  playbook coverage across its full severity range, not just the most
  severe tier.
- Re-verify every existing citation is accurately represented, not just
  present.

### Phase 2 — Edge-case correctness
- Test (and if needed, fix) behavior for an all-strong user, an
  all-weak user, a zero-check-in user, and a 20+-check-in user
  (calibration should phase in smoothly at the 6-check-in threshold, not
  jump).
- Verify offline mode actually works: build, serve, kill the network,
  confirm the shell and content still load.

### Phase 3 — Visual and accessibility polish
- Real icon design pass (current icons are functional placeholders).
- Colorblind check: confirm strong/weak nodes are distinguishable by
  glow/size alone, not just hue — DESIGN.md's own accessibility note.
- Full `prefers-reduced-motion` audit across every animated component.
- Real mobile device pass: tap targets, bottom sheet gesture, legibility.

### Phase 4 — Stretch (only once 1–3 are solid)
1. Streak decay check on load (missed day should reflect immediately,
   not just on next check-in).
2. "What-if" simulator — drag a node, watch the graph and score update
   live.
3. Exportable playbook PDF — lowest priority of the three.

### Phase 5 — Submission assets
Demo video, one-page PDF, repo cleanup, code-to-PDF export. Don't start
this phase until 1–3 are genuinely stable — re-recording a demo after a
late bug fix costs more than building in a buffer would have.

---

## 5. If you're not sure

If a request conflicts with DESIGN.md or the PRD, DESIGN.md and the PRD
win — say so explicitly, then proceed with the spec's version rather than
silently picking one. If you're about to add scope the PRD's non-goals
section explicitly rules out (brand recommendations, dosages, new
domains without citations, social/leaderboard features), stop and flag
it instead of building it.
