# Risk and mitigation framework

The standard risk table for a stress-tested thesis. Use this in phase 3 and again in phase 4 (it goes in the strategy doc as section 8).

## Severity tags

Four severity levels, used as colored pills in the strategy doc:

- **High** (rust pale), Will materially shape the business if it lands
- **Medium** (gold pale), Real but manageable
- **Low** (moss pale), Worth flagging, not worth losing sleep
- **Existential** (ink black), Could kill the company outright

## The canonical risk set

Almost every consumer-or-prosumer thesis has some version of these 8–9 risks. Adapt to the specific idea, but most of them will fire in some form.

### 1. Platform absorption
The big-platform players (Anthropic, OpenAI, Google, Apple, Microsoft, Amazon) ship the feature natively, eroding the standalone market.
- Likelihood: High for any feature a single lab could plausibly add
- Fatality: Existential
- Mitigation: Sit across competing platforms, not on top of one
- Kill criterion: If a lab ships true cross-vendor governance, the consumer wedge is gone

### 2. Pain is agreeable, not top of mind
Users nod when the problem is described but don't actively seek solutions or pay.
- Likelihood: High for any "would be nice to have" idea
- Fatality: Existential
- Mitigation: Behavioral signals only (installs, deposits, returns), never survey results
- Kill criterion: Crawl-phase OSS skill gets <X installs in 90 days, OR gets installs but no specific feature requests for the defensible primitive

### 3. Commoditization of the underlying capability
The technical capability becomes a free commodity, leaving only UX as moat.
- Likelihood: High when the capability is built on an open protocol
- Fatality: High
- Mitigation: Build defensibility above the protocol (governance, UX, admin surface), not in it

### 4. Founder-fit mismatch
The founder lacks the skills the product requires.
- Likelihood: High for solo founders building technical products outside their expertise
- Fatality: High
- Mitigation: Phase the build so non-engineering validation comes first; the engineering-heavy phase requires a co-founder or strong contractor
- Gate: Recruitment is the explicit gate between phase 1 and phase 2

### 5. Lifestyle business ceiling
Strong wedge PMF but no expansion path → caps at $1–3M ARR
- Likelihood: Medium for niche-defined wedges
- Fatality: High to the venture path (not to the business)
- Mitigation: Define stage-two expansion at the start; observable evangelism into the expansion segment becomes a year-1 success criterion

### 6. Enterprise sale difficulty (if relevant)
The expansion path is enterprise but the team isn't ready to sell there.
- Likelihood: Medium
- Fatality: High
- Mitigation: Don't start in enterprise; let design partners surface from late-stage wedge distribution; add enterprise-readiness (audit, SSO) only when a paying or near-paying design partner pulls you there

### 7. Two-sided market trap
Drifting into a model where two unrelated parties must both adopt before either is satisfied.
- Likelihood: Medium when the founder is tempted by adjacency
- Fatality: Existential
- Mitigation: Hard rule, single payer in years 1–2; never bend it

### 8. Category collapse
The underlying trend the idea depends on reverses.
- Likelihood: Low-Medium
- Fatality: High
- Mitigation: Watch the actual signal (tool sprawl, multi-vendor usage, etc.). If reversing, 18+ months of warning is typical

### 9. Standard-setting risk
Protocols underlying the product get steered by giants, removing leverage.
- Likelihood: Low for established protocols, Medium for emerging ones
- Fatality: High
- Mitigation: Stay close to protocol communities. Build product value on top, not in the protocol itself

## Kill criteria: how to write them

A real kill criterion is:

- **Quantitative**: "<500 installs", not "few installs"
- **Time-bounded**: "in 90 days", not "eventually"
- **Behavioral**: "no feature requests for X", not "people didn't seem interested"
- **Pre-committed**: The founder writes it down before the experiment runs, so they can't move the goalposts

Bad kill criterion: "If the market doesn't seem ready, we'll reconsider."
Good kill criterion: "If by month 3 we have under 500 OSS installs and zero unsolicited governance feature requests, we shut down."

Every phase of the crawl-walk-run should have one kill criterion of this quality.
