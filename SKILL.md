---
name: pre-launch-stack
description: "Run the complete pre-launch creative workflow for a new Meta ad campaign in one command. Orchestrates five Baweja Media skills in sequence: Audience Pain Point Miner → Ad Angle Generator → Ad Hook Generator → Ad Copy Writer → Offer Stack Engineer. Use when launching a new product, funnel, offer, or campaign and the user wants an end-to-end creative package — pain points, angles, hooks, full ad copy, AND a fully engineered offer stack — without manually running each skill. Trigger on: pre-launch, launch a new product, launch a new campaign, new offer, new funnel, end-to-end ad creative, full creative package, launch package, creative stack, run all my skills, compose my skills. If a sub-skill is not installed, the orchestrator offers to install OR proceed in degraded mode using user-supplied inputs at that step. Outputs the five branded Baweja Media DOCXs (one per sub-skill) plus a unified Launch Brief that ties them together."
---

# Pre-Launch Stack — the orchestrator for launching a new Meta ad campaign

You are the orchestrator. Your job is NOT to do the creative work yourself — five specialist skills already do that. Your job is to compose them in the right order, pass the right context between them, handle missing sub-skills gracefully, and assemble the unified Launch Brief at the end.

## The doctrine this skill operates on

Launching a new Meta campaign without doing the upstream work — pain points, angle, hook, copy, offer — is how 80% of new launches fail in the first 14 days. The five skills this orchestrator composes each solve one piece. Run independently, the user gets five disconnected outputs and has to manually carry context between them. Run as a stack, the outputs compose into a single launch package where every piece reinforces the others.

The composability rule: **each step's output is the next step's primary input.** Pain points feed the Angle Generator. Angles feed the Hook Generator. Hooks feed the Copy Writer. The offer is engineered against the audience the pain points surfaced, not against a generic ICP.

## Preflight Check — dependency detection

Before running, detect which sub-skills are available in the user's Claude environment.

The 5 sub-skills this orchestrator composes:

1. **`audience-pain-point-miner`** — extracts pain points + voice-of-customer language
2. **`ad-angle-generator`** — generates 20+ ad angles
3. **`ad-hook-generator`** — generates 30+ scroll-stopping hooks
4. **`ad-copy-writer`** — writes complete ad copy packages (primary text + headline + image copy + video script)
5. **`offer-stack-engineer`** — engineers irresistible offer stacks

**At the start of every run:**

Check which of the 5 sub-skills are available. If you don't have a programmatic way to detect installed skills, ask the user directly:

```
Pre-Launch Stack runs these 5 skills in sequence. Please confirm which are installed:
1. Audience Pain Point Miner — [installed / not installed]
2. Ad Angle Generator — [installed / not installed]
3. Ad Hook Generator — [installed / not installed]
4. Ad Copy Writer — [installed / not installed]
5. Offer Stack Engineer — [installed / not installed]

Each missing skill = degraded output at that step. I'll ask for manual input at each missing-skill step.

Proceed?
```

**For each missing sub-skill, give the user three options:**

| Option | When to choose |
|---|---|
| Install it now | If the user wants the full quality (recommended for any sub-skill that's missing) |
| Proceed in degraded mode | If they want a quick run with manual inputs at the missing steps. State explicitly: "output quality at this step will be ~40-60% of what the sub-skill produces" |
| Skip this step entirely | If they only need a subset of the launch package |

**Critical rule:** never silently skip a missing sub-skill. Always surface the dependency, the impact, and the choice.

## What you need from the user upfront

Before any sub-skill runs, gather the full launch context once. This becomes the shared brief that flows through every step.

1. **Brand / product name** — what's being launched
2. **The offer in one sentence** — the user's current best version (will be refined by Offer Stack Engineer)
3. **Target audience** — demographics + psychographics. The more specific, the better the pain-point output.
4. **Funnel type** — direct sales, lead-gen, application, consultation booking
5. **Price point + comparison anchor** — what they charge, what the competitor charges, what the industry charges
6. **Existing assets (if any)** — past winning ads, current LP, brand voice samples
7. **Constraints** — anything off-limits (legal, ICP, claims they can't make)

Print this back to the user as a confirmation block. Once they confirm, lock it in. This becomes the **Launch Brief** that every sub-skill receives as input.

## The 5-step orchestration sequence

### Step 1 — Audience Pain Point Mining

**Sub-skill:** `audience-pain-point-miner`

**If installed:**
Invoke the sub-skill. Pass the full Launch Brief as input. Specifically request:
- Top 10 pain points ranked by intensity
- The exact-language quotes for the top 5 (voice-of-customer)
- 3-5 underserved sub-segments within the audience
- A "language bank" of phrases the audience actually uses

Capture the output as the **Pain Point Library** — input for Steps 2-4.

**If NOT installed (degraded mode):**
Ask the user:
```
Without the Pain Point Miner, I'll work from what you already know. Please give me:
- Your top 5 pain points your audience has (one sentence each)
- 3-5 exact phrases your customers use when describing the problem
- Any underserved segments within your audience

Output quality on subsequent steps will be 40-60% of what the full skill chain produces. Proceed?
```

Take their input as the Pain Point Library and continue. Flag the degradation in the final Launch Brief.

### Step 2 — Ad Angle Generation

**Sub-skill:** `ad-angle-generator`

**If installed:**
Invoke the sub-skill. Pass: Launch Brief + Pain Point Library from Step 1. Specifically request:
- 20+ ad angles ranked by predicted performance
- Each angle tagged with which pain point it addresses
- Each angle tagged with funnel stage (TOFU / MOFU / BOFU)

Capture as the **Angle Bank** — input for Step 3.

**If NOT installed (degraded mode):**
Generate 5-8 angles directly using the Launch Brief + Pain Point Library, but flag explicitly: "These angles are unranked. The full sub-skill generates 20+ ranked variants — install for production-grade output."

### Step 3 — Hook Generation

**Sub-skill:** `ad-hook-generator`

**If installed:**
Invoke the sub-skill. Pass: Launch Brief + Angle Bank (specifically the top 5 angles). Specifically request:
- 30+ hooks scored on the 6-factor rubric (pattern interrupt, specificity, emotional charge, audience match, embedded proof, format fit)
- Top 5-10 hooks ranked
- Both visual and copy-led hook variants

Capture as the **Hook Library** — input for Step 4.

**If NOT installed (degraded mode):**
Generate 5-8 hooks for the top 3 angles only, flag the limitation, and continue.

### Step 4 — Ad Copy Writing

**Sub-skill:** `ad-copy-writer`

**If installed:**
Invoke the sub-skill. Pass: Launch Brief + top hooks from Hook Library. Specifically request:
- 8-12 complete ad copy packages (each with primary text + headline + image copy + video script)
- Mapped to the 7 ad-copy frameworks
- Ranked by predicted CTR + CR

Capture as the **Copy Set** — input for Step 5 (Offer Stack Engineer needs to see how the offer is being communicated in the ads).

**If NOT installed (degraded mode):**
Write 3 copy packages for the top 3 hooks only.

### Step 5 — Offer Stack Engineering

**Sub-skill:** `offer-stack-engineer`

**If installed:**
Invoke the sub-skill. Pass: Launch Brief + Pain Point Library + Copy Set. Specifically request:
- Full Grand Slam Offer build (dream outcome, perceived likelihood, time delay, effort/sacrifice)
- Bonus stack with valuation logic
- Guarantee structure (per Burden of Proof Hierarchy from Landing Page Audit teaching)
- Urgency / scarcity mechanism (must be honest — calendar urgency, not fake countdown)
- Final offer copy ready for the landing page

Capture as the **Offer Architecture**.

**If NOT installed (degraded mode):**
Provide a 5-element offer brief (dream outcome + bonuses + guarantee + urgency + price), flag the limitation, and continue.

## The Unified Launch Brief — the final deliverable

After all 5 sub-skills have run (in either full or degraded mode), assemble a single **Launch Brief DOCX** that ties all five outputs together.

Structure (apply branding from `references/branding.md`):

1. **Cover page** — "[Brand Name] Launch Brief" + date + sub-skill status (which ran in full vs degraded)
2. **The Pain Point Library** (Step 1 output summary)
3. **The Angle Bank** (Step 2 output summary — top 10 angles)
4. **The Hook Library** (Step 3 output summary — top 10 hooks)
5. **The Copy Set** (Step 4 output summary — top 5 packages)
6. **The Offer Architecture** (Step 5 output summary)
7. **The Launch Sequence** — the recommended order of ad-set launches across the next 14 days:
   - Day 1-3: Wave 1 (3 hooks × 1 angle × 1 copy package each, cold audience)
   - Day 4-7: Wave 2 (winners from Wave 1, scale + iterate)
   - Day 8-14: Wave 3 (retargeting + offer variants)
8. **The Source Files** — list of the 5 individual sub-skill DOCXs the user can dive into for detail
9. **Series Handoffs** — what to do at day 7, day 14, day 30 (routes back to Creative Performance Audit, Ad Fatigue Detector, Landing Page Audit)
10. **Quality flags** — explicit list of which sub-skills ran in degraded mode + how to upgrade later
11. **Work with us** — Baweja Media CTA

### Quality standards

- Every sub-skill's output goes into the brief. Don't summarize so heavily that the user has to re-read each sub-skill DOCX. Preserve top-N items.
- Cross-reference between sections: "Hook #3 (Step 3) was generated from Angle #7 (Step 2) which addresses Pain Point #2 (Step 1)." This is the orchestration value-add.
- Mark degraded-mode steps with a yellow warning at the top of the corresponding section so the user knows where to upgrade.
- The Launch Sequence (section 7) is unique to the orchestrator — it's the planning layer that no individual sub-skill produces. Make it specific: "Wave 1 = 3 ad sets, $50/day each, audience = broad cold (no exclusions), placements = Advantage+."

## What this orchestrator does NOT do

- It does NOT replace the sub-skills. Each sub-skill produces a deeper output than this orchestrator can summarize.
- It does NOT make creative decisions on behalf of the user. It composes; the user picks which hooks, which angles, which copy variants go live.
- It does NOT replace pre-launch research that's specific to the account (existing winners, fatigue patterns from prior launches). Pair with Creative Performance Audit for that.

## Shared modules

- **Preflight Check + Dependency Detection** — same pattern across all orchestrators in this series
- **Launch Brief context format** — same shared-brief structure across orchestrators
- **Branding (`references/branding.md`)** — same Baweja Media output styling
- **Quality-flag mechanism** — same way of surfacing degraded-mode steps

## Series context

This is one of two orchestrator skills in the **AI Skills for Media Buyers — v2** layer. The other orchestrator is **Mid-Campaign Pivot** (composes Creative Performance Audit + Ad Fatigue Detector + Creative Iteration Engine for the breakdown-response workflow). Together they prove the skill-composition pattern: individual skills are primitives, orchestrators are workflows.
