# OCD Records — Productize Yourself Blueprint

> Convert the label's expertise into a scalable system that works at 3am without the founder online.

Applied to the OCD Records project (the label's current offering is catalog, licensing, artist submissions, and studio bookings — most of which still route through the founder's taste and time).

---

## Your Core Transformation

**I help obsessive underground electronic producers go from *unreleased bedroom files* to *pre-cleared, licensable artifacts earning sync revenue while they sleep* — using the Obsession Index Protocol.**

The label's real expertise isn't "making records." It's a repeatable taste function: scoring a track on whether it will *actually land* in a scene (film, game, brand, club) and refining it until it does. That function is currently trapped in the founder's head. Productizing it means encoding the taste.

---

## 3 Product Formats

Scored 1–5 on three axes. Leverage = sells without founder presence. Feasibility = buildable in 30 days with existing assets. Margin = gross margin above 70% at target price.

| Format | Leverage | Feasibility | Margin | Score |
|---|---|---|---|---|
| **A. OCD Licensing Vault** — self-serve sync library, pre-cleared catalog, instant delivery, filtered by the proprietary Obsession Index | 5 | 4 | 5 | **14** |
| **B. The Obsession Protocol** — digital course + scorecard teaching the 4-stage artist-development methodology, sold to rejected submissions and other producers | 4 | 5 | 5 | 14 |
| **C. Signal Scout** — paid AI-assisted A&R tool other small labels pay to use (uses the Index to pre-screen their demos) | 5 | 2 | 5 | 12 |

Rejected formats (failed the live-presence test or the no-generic-course rule):
- Private 1:1 producer mentorship (requires founder live — **rejected**).
- "Underground production masterclass" without a proprietary system (generic course — **rejected**).
- Monthly feedback cohort with live calls (borderline; depends on founder weekly — **rejected** for v1).

**Winner: A. OCD Licensing Vault.** B is strong and ships alongside as a lead-gen funnel — rejected submissions buy the Protocol, graduates feed the Vault. C is a 90-day play once A proves the Index scales.

---

## Winning Product Structure

### Name
**OCD Vault** — a self-serve sync licensing library powered by the **Obsession Index**.

### The proprietary mechanism: the Obsession Index
Every track in the Vault is scored on 5 vectors so buyers filter by *use-case*, not genre:

1. **Tension** (0–10) — how much narrative pressure the track carries
2. **Texture** (categorical) — grain, air, grit, glass, flesh
3. **Tempo-Fit** (ranges) — picture-cut, montage, action, ambient-hold
4. **Rights Clarity** (A/B/C) — fully cleared stems, master+pub bundled, usage ceiling
5. **Scene Archetype** (tag set) — chase, reveal, grief, euphoria, product-hero, title-card

No other sync library sells on these vectors. Genre search is broken for buyers who are actually scoring a scene, not building a playlist. The Index is the moat.

### Contents
- ~80 pre-cleared tracks from the existing catalog + submissions backlog, each tagged against the Index.
- Instant stem downloads (full mix + 4 stems: drums, bass, melodic, atmosphere).
- Auto-generated license PDF (buyer email + usage ceiling + scene type).
- "Find Similar by Index" — buyer picks any track, Vault surfaces 5 near-neighbors by Index vector, not genre.
- Playlist export to Ableton/Logic session markers for editors.
- Monthly "Signal Drop" — 5 new tracks added, emailed to buyer list.

### Delivery (how it reaches buyers without the founder)
- Stripe Checkout per tier (Standard $299 / Premium $899 / Enterprise $2,499 per track, matching existing `licensing.html` tiers).
- On successful charge → webhook mints license PDF (buyer email + usage ceiling) → sends signed download links (expiring, per-track) → logs usage in a simple Airtable base for the founder to review async.
- Dispute / weird-license requests route to a single inbox — founder answers in batches, not live.
- The Index itself is scored once per track at ingestion. New catalog additions get scored in a 20-minute founder session each week.

### What makes it irreplaceable
1. The **Obsession Index is a buyer-facing taxonomy** no competitor has. Musicbed, Artlist, Soundstripe sell on genre and mood tags. OCD sells on *what the scene needs*.
2. **Rights Clarity is pre-cleared and visible before purchase** — editors routinely burn hours chasing clearances. The Vault removes that friction entirely.
3. **The catalog is already curated under the "obsession" filter** — the label's A&R is the quality moat. Generic libraries can't filter to this taste level.

### Price point + rationale
- Entry: **$299** Standard (web, podcast, social, ≤1M views) — matches current licensing page, low-friction instant purchase.
- Core: **$899** Premium (broadcast, streaming series, mid-tier commercial).
- Enterprise: **$2,499** per track, or **$12,000** annual all-you-can-license for one brand/agency — this is the real revenue anchor.
- **Why**: Artlist/Soundstripe sit at $199–$299/year subscriptions for unlimited but low-quality catalog. OCD prices *per track, per use* because the catalog is curated and the Index guarantees fit. Targeting 20 Premium licenses/month = $215K ARR with no new founder hours.

---

## Launch Positioning Statement

> **OCD Vault licenses obsessively crafted electronic music for film, game, and brand use — pre-cleared, instantly delivered, and scored by the Obsession Index so you find the exact sonic fit for your scene in under 60 seconds.**

---

## Distribution Channel

**Primary: the existing OCD Records site + the submissions inbox, repointed.**

The label already has:
- A live site at `index.html` → `catalog.html` → `licensing.html` → `release.html` (traffic exists and the funnel is wired).
- An active submissions pipeline (`submit.html`) — most submissions get rejected, and those rejected producers are the ideal buyers of Product B (the Protocol course), which funds the Vault's audience-building.
- Artist profile pages (`artist.html`) that already rank for underground electronic terms.

**Do not start from zero on a new channel.** Do this instead:
- Replace the current `licensing.html` CTA ("Request License") with "Browse the Vault" → Stripe-powered self-serve.
- Add an Index badge row to every release page (`release.html`) — buyers landing on an artist page see the 5 scores and can license from the spot.
- Repoint the submission rejection email: "Not a fit for the label this cycle — but here's the Obsession Protocol, the same methodology our signed artists use. $197."

That's leverage from assets you already own. Zero platform-building cost.

---

## Week 1 Build Roadmap (3 tasks to start immediately)

1. **Score 20 tracks against the Obsession Index by hand.** Pick the 20 most-licensed catalog tracks. Build a Google Sheet with columns: `track | tension | texture | tempo_fit | rights_class | scene_archetypes`. This is the minimum viable Index. Target: 3 hours total. Without this dataset, nothing else works.

2. **Wire Stripe Checkout into `licensing.html`.** Replace the current form with three "Buy License" buttons → Stripe Payment Links (no backend needed yet) → Stripe webhook → Zapier/Make → email buyer a signed S3 download link + license PDF generated from a template. Target: 1 day. Ship ugly; iterate on buyer feedback.

3. **Rewrite the submission rejection email.** Template a 3-paragraph response that (a) rejects warmly, (b) names the specific Index vectors the submission underperformed on, (c) sells the Obsession Protocol at $197. This is the Vault's audience-acquisition engine running on autopilot off existing inbound. Target: 2 hours.

---

## What falls out of this plan

- The founder stops being a bottleneck on licensing deals.
- Every rejected submission becomes revenue (Protocol) or a future artist (next cycle submission).
- The Obsession Index becomes a public artifact — once buyers quote it in editing rooms, competitors can't copy without rebuilding the taste function behind it.
- At 20 Premium licenses/month the label is cash-flow positive without any founder hours after setup.

The Vault is the label's obsession, encoded. That's the product.
