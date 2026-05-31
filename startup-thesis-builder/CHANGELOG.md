# Changelog

Track changes to this skill here. Re-zip and re-upload to Claude.ai after each meaningful change.

## v1.2: May 2026

### What changed
- Added a new pitfall pattern, "A funded competitor enters: validate-but-not-occupy," to references/pitfalls.md
- Promoted the Governor concept in the example strategy doc: the product architecture now centers on a Governor (edge model, rule-based + ML) that projects scoped memory slices per agent, rather than a flat three-layer diagram
- Updated the example's competitive landscape to put funded sync products (Memory Store, YC P26) in the broad-access-sync quadrant, distinct from our governance-first slot
- Sharpened the negation list and risk #1 in the example to name the funded competitor directly

### Why
- A real funded competitor (Memory Store) launched into the cross-tool memory space. Working through how to respond produced a reusable pattern worth encoding: a funded entrant usually validates the market and occupies one slice, so the move is to position against them, not to panic
- The architecture conversation with a collaborator sharpened the product story: the Governor is the defensible centerpiece, not one of three equal layers. The skill's example now reflects that

## v1.1: May 2026

### What changed
- Added a new strategy-doc section, "Real demand, in real money" (section 4), backed by Upwork job posts and freelancer-rate data
- Added a new Phase 1.5 to the research checklist: Upwork behavioral-demand search
- Added a third appendix to the strategy doc: Appendix B for Upwork evidence with linked job posts (renumbered References to Appendix C)
- Added a visible appendix divider between the main brief and the appendices, so the transition is unambiguous
- Renamed "The short of it" to "Executive summary"
- Banned "honest" and "honestly" in all output. A VC doc is honest by default; flagging honesty undermines it
- Refreshed the example strategy doc to reflect all of the above

### Why
- Stated interest is weak evidence; people paying real money on freelance marketplaces is the strongest possible behavioral signal. Upwork data upgrades the doc from "the pain might be real" to "here's the daily cash flow that proves it"
- Appendix transitions were too subtle; readers couldn't tell where the brief ended and the supporting material began
- "The short of it" was casual for a VC-facing doc; "Executive summary" is the convention readers expect
- The doc was using "honest" in 6 places, which is performative and self-undermining

## v1.0: May 2026

Initial version. Distilled from a long working session on the "Context Layer" startup idea.

Includes:
- Four-phase flow: persona research → stress-test → sharpen wedge → produce docs
- Brutality toggle (brutal / balanced / encouraging)
- Style rules (no em dashes, sentence-level variation, hedge honesty)
- Pitfalls reference covering: merchant-pays trap, platform absorption, PIMS graveyard, lifestyle business ceiling, two-sided market trap, "be the protocol" trap, consumer hardware graveyard
- Risk framework with severity pills (High / Medium / Low / Existential) and kill criteria
- Design system (Fraunces + Newsreader + JetBrains Mono, rust/moss/plum/gold palette, offset-hard-shadow aesthetic)
- Worked example: the Context Layer thesis as both strategy doc and pitch deck

---

## Template for future changes

```
## vX.Y: [Month Year]

### What changed
- [bullet]

### Why
- [the lesson that drove the change]
```
