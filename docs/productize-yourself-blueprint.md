# OCD Records — Productize Yourself Blueprint

> Scheduled-task draft. The upstream prompt arrived with its personal fields
> unfilled (`[WHAT DO YOU HELP PEOPLE DO OR BECOME]`, `[LIST — EVEN SMALL]`,
> `[HOURS/WEEK]`), so the blueprint is grounded in OCD Records' own public
> positioning — "Where Obsession Becomes Art", artist submissions, catalog,
> sync licensing, studios — and should be tightened once the operator fills
> the three fields above.

---

## Your Core Transformation

**I help unsigned, obsession-grade electronic / experimental producers go from
*an unreleased hard drive* to *a catalogued, sync-licensable release the
industry can actually buy* — using the OCD Signal Method™ (Submit → Sharpen →
Catalog → License).**

Four stages, each with a pass/fail gate:

1. **Signal** — is the track obsession-grade? (score ≥ 80 on the 10-axis OCD
   Signal Scorecard)
2. **Sharpen** — does the master, metadata and visual identity clear the
   catalog bar?
3. **Catalog** — is it indexed with ISRC, mood tags, tempo tags, stem splits,
   and a one-sheet a sync agent can forward?
4. **License** — is there a priced, one-click `licensing.html` package per
   track (social, indie film, trailer, game, brand)?

The named framework is the lever: everything downstream of "Signal ≥ 80" is a
repeatable pipeline, which is the thing that makes OCD a *product* and not a
job.

---

## 3 Product Formats (scored 1–10)

| Format | What it is | Leverage (sells w/o you) | Feasibility (≤30 days) | Margin (≥70%) | Score |
|---|---|---|---|---|---|
| **A. The Obsession Brief** — paid PDF + Notion template bundle: the full OCD Signal Scorecard, 12 submission teardowns, and the catalog-ready one-sheet template | 9 | 10 | 10 (≈95%) | **29** |
| **B. OCD Filter** — self-serve web tool at `/filter` where an artist uploads a track + metadata, gets a Signal Score, an auto-generated one-sheet PDF, and a "Submit to OCD" button | 10 | 7 (needs one build sprint) | 9 (≈85% after hosting) | **26** |
| **C. OCD Operator Cohort** — 6-week group program with live calls to walk artists through Submit → License | 3 (needs you live) | 6 | 7 (≈70% after your time) | **16 — REJECTED** (violates "no live presence" rule) |

**Winner: A. The Obsession Brief** — ships fastest, sells overnight, and
*doubles as the top-of-funnel lead magnet for B when you build it in month 2.*

---

## Winning Product Structure

- **Name:** **The Obsession Brief: The OCD Signal Method™ for Getting Catalogued, Not Ghosted**
- **Proprietary mechanism:** the 10-axis **OCD Signal Scorecard** (Intention,
  Texture, Decay, Space, Tension, Hook, Mix Floor, Mastering Headroom,
  Metadata Hygiene, Visual Coherence) — scored out of 100, with 80 as the
  catalog threshold.
- **Contents:**
  1. The OCD Signal Method™ manifesto (12 pages, print-ready)
  2. The Signal Scorecard (interactive Notion + a flat PDF)
  3. 12 anonymised teardowns of real submissions (6 accepted, 6 rejected,
     scored and annotated against the Scorecard)
  4. The **Catalog-Ready One-Sheet** template (Notion + Figma + PDF export)
  5. Metadata hygiene checklist (ISRC, ISWC, stem split spec, mood/tempo tag
     dictionary pulled from `catalog.html`)
  6. The **Sync Readiness Pack** — email templates + a pre-priced tier card
     keyed to `licensing.html` (social / indie film / trailer / brand)
  7. Bonus: a one-click "Apply to OCD Records" path that deep-links into the
     existing `submit.html` form with the Scorecard attached
- **Delivery (no live presence):** Gumroad or Lemon Squeezy digital download,
  auto-fulfilled. Notion duplicate link, Figma template link, PDF download.
  Zero human in the loop.
- **Price point:** **$79** launch → **$129** list after the first 100 sales.
  Rationale: more than an ebook (because of the templates + teardowns), less
  than a course (because it's self-serve), priced at the "I'll charge it to
  the music budget" threshold for serious bedroom producers.
- **What makes it irreplaceable:** the Scorecard is OCD's own private taste
  function, exposed as a spec. Nobody else can publish an "OCD Signal Score"
  because nobody else *is* the label. Every competitor can write a submission
  guide; only OCD can score to OCD's bar.

---

## Distribution Channel (matched to current platform)

**The OCD Records website itself** — specifically a new `/brief` landing page,
plus a persistent CTA in the existing `submit.html` footer that reads:

> **Scoring below 80? Read The Obsession Brief before you resubmit.**

Why this and not a new channel:

- The submission form is already a qualified intent funnel — people land there
  because they *want* to get signed. That is the exact buyer.
- Rejection emails (which otherwise burn goodwill) become the highest-converting
  distribution moment in the business: "Here's why — and here's the Brief that
  teaches you how to hit 80 next time."
- Zero platform risk, zero new account needed, zero algorithm dependency.

Secondary: the artist profile pages (`artist.html`, `04-neural-ghost…`) get a
"How this artist cleared the Signal bar" annotation that soft-sells the Brief
as the explainer.

---

## Launch Positioning Statement

> **The Obsession Brief is the scorecard OCD Records uses on every submission
> — now in your hands, so your next upload isn't a cold email, it's a
> catalog-ready release.**

---

## Week 1 Build Roadmap

1. **Day 1–2 — Write the Scorecard.** Lock the 10 axes, the 0–10 rubric per
   axis, and the 80-point catalog threshold. This is the irreplaceable asset;
   everything else is packaging. Pull the vocabulary from `catalog.html`
   mood/tempo tags and `licensing.html` tier names so the Brief is wired to
   the site, not parallel to it.
2. **Day 3–5 — Ship 12 teardowns.** Six accepted, six rejected, anonymised,
   each scored on all 10 axes with a two-sentence annotation per axis. These
   are the proof. Without them the Scorecard is theory.
3. **Day 6–7 — Build the funnel.** New `/brief` page (reuse the existing
   Tailwind + petite-vue system from `index.html`), Gumroad/Lemon Squeezy
   product live, two CTAs installed: one in `submit.html`'s rejection path,
   one in the site footer. Smoke-test the end-to-end purchase → download →
   Notion duplicate → one-sheet export.

---

## Guardrails (from the brief's rules)

- ✅ No live presence required to deliver — PDF + Notion + Figma, auto-fulfilled.
- ✅ Named framework / proprietary methodology — the OCD Signal Method™ and
  the 10-axis Signal Scorecard.
- ✅ Distribution matches existing platform — the OCD Records site, not a new
  channel.

---

## What the operator should fill in next

Once the three unfilled fields from the source prompt land:

- **Expertise / transformation** — confirm or re-aim the Scorecard axes. If
  the real expertise is sync licensing rather than A&R, axis weights shift
  toward Mastering Headroom, Stem Split Spec, and Mood Tagging, and the
  product renames to *The Sync Brief*.
- **Current platforms** — if there's an active newsletter, Instagram, or
  TikTok with >1k followers, add it as a secondary distribution lane; the
  primary stays the site.
- **Hours/week** — if <5 hr/week, drop the teardowns from 12 to 6 and ship
  the rest as a v1.1 free update to buyers (also a great re-engagement
  trigger).
