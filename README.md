# Pre-Launch Stack — The Orchestrator for Launching a New Meta Campaign

**Run the complete pre-launch creative workflow in one command. Composes 5 Baweja Media skills in sequence: Audience Pain Point Miner → Ad Angle Generator → Ad Hook Generator → Ad Copy Writer → Offer Stack Engineer.**

This is part of the v2 layer of the AI Skills for Media Buyers series — orchestrators that compose the primitive skills into complete workflows. Pre-Launch Stack is the "starting a new thing" workflow. Its sibling, [Mid-Campaign Pivot](https://github.com/the-baweja/mid-campaign-pivot), is the "fixing the running thing" workflow.

## Install

**Claude Desktop (Cowork):** download [`pre-launch-stack.skill`](https://github.com/the-baweja/pre-launch-stack/releases/latest) → Settings → Skills → drop it in.

**Claude Code:**

```
git clone https://github.com/the-baweja/pre-launch-stack.git ~/.claude/skills/pre-launch-stack
```

**Manual:** clone this repo into any skills directory your Claude setup reads from.

## Why this skill exists

Launching a new Meta campaign without doing the upstream work — pain points, angle, hook, copy, offer — is how most new launches fail in the first 14 days. The 5 sub-skills each solve one piece. Run independently, you get 5 disconnected outputs and have to manually carry context between them. Run as a stack, the outputs compose into a single launch package where every piece reinforces the others.

The composability rule: **each step's output is the next step's primary input.** Pain points feed the Angle Generator. Angles feed the Hook Generator. Hooks feed the Copy Writer. The offer is engineered against the audience the pain points surfaced.

## The 5-step orchestration

1. **Audience Pain Point Mining** → Pain Point Library
2. **Ad Angle Generation** → Angle Bank (20+ ranked angles)
3. **Hook Generation** → Hook Library (30+ scored hooks)
4. **Ad Copy Writing** → Copy Set (8-12 packages)
5. **Offer Stack Engineering** → Offer Architecture (Grand Slam Offer)

Then a unified **Launch Brief** assembles the cascade with a 14-day launch sequence.

## Sub-skill dependencies (the orchestrator pattern)

Pre-Launch Stack detects which sub-skills are installed at runtime. For each one that's missing, you get three options:

| Option | When to choose |
|---|---|
| Install it now | For full-quality output (recommended) |
| Proceed in degraded mode | Manual inputs at the missing step. Output quality at that step is 40-60% of the full skill. |
| Skip this step | If you only need a subset of the launch package |

This is the core architectural principle: **primitives are independent, orchestrators compose them**. Each missing sub-skill triggers an explicit choice — never silent fallback.

## What you get

A branded Baweja Media Launch Brief DOCX containing:

- The cascade output (Pain Points → Angles → Hooks → Copy → Offer)
- Cross-referenced links (Hook #3 was generated from Angle #7 which addresses Pain Point #2)
- The 14-day Launch Sequence (Wave 1 / Wave 2 / Wave 3)
- Quality flags for any sub-skill that ran in degraded mode
- Series handoffs for day 7, 14, 30 (when to route to Performance Audit, Fatigue Detector, Landing Page Audit)

Plus the 5 individual sub-skill DOCXs as source files (the deep output from each step).

## Customize Your Branding

Edit `references/branding.md` with your own colors, typography, and document structure.

## Example

```
Run Pre-Launch Stack for [Brand X]'s new product launch.
Target audience: women 35-55, post-menopause, dealing with hair thinning.
Funnel: direct-sales VSL.
Price: $89/month subscription.
```

Output: Pre-Launch Stack detected 4 of 5 sub-skills installed (missing: Offer Stack Engineer). Asked: install or degraded mode? Proceeded in degraded mode for Step 5. Ran Steps 1-4 in full. Step 5 used a 5-element offer brief. Unified Launch Brief flags Step 5 with a yellow warning. Wave 1 plan: 3 ad sets, $50/day each, top 3 hooks tested against the locked angle (post-menopause hair-thinning specific). Day 7 handoff to Creative Performance Audit. Day 14 handoff to Ad Fatigue Detector.

## Who this is for

Operators launching new Meta campaigns who want the full pre-launch creative workflow done in one orchestrated run, not 5 separate skill invocations they have to mentally cross-reference.

This is one of two orchestrators in the **AI Skills for Media Buyers — v2** layer by [Baweja Media](https://bawejamedia.com). The original 10 primitive skills sit at v1.0 — orchestrators compose them.

---

## Want Baweja Media to audit your ad account and explore opportunities to work together?

[→ Book a strategy call](https://webinar.sannidhyabaweja.com/vsl-lp-ind)

---

Built by [Baweja Media](https://bawejamedia.com) · MIT License
