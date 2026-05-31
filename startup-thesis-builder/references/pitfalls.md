# Recurring traps in startup ideas (and the graveyards that prove them)

These are pattern-matched failures. When stress-testing an idea in phase 2, scan against this list. If the idea is repeating a known pattern, call it out by name and show the graveyard.

## The merchant-pays / two-sided marketplace trap

**Pattern:** "Users own their data, businesses pay to access it with consent."

**Why it fails:** Two-sided market cold-start. Users won't set up the vault until businesses use it. Businesses won't integrate until users have vaults. Neither side moves first.

**Graveyard:**
- Digi.me (raised $40M+, ran from 2009)
- Personal.com (merged with Digi.me)
- Datacoup
- Meeco
- Cozy Cloud
- People.io
- Killi

**Tell:** If the founder is excited about "businesses paying for opt-in user data," this is probably the trap. Merchants overwhelmingly prefer first-party data they own to third-party data brokered through a neutral layer (71% of publishers call first-party data central to strategy as of 2025–2026).

**What to do:** Ask "who is the single payer in years 1 and 2?" If the answer is "both sides," it's the trap. Pivot to single-sided wedge.

---

## Platform absorption

**Pattern:** A useful feature that one of the big platforms can ship for free, eliminating the standalone market.

**Why it fails:** When Anthropic, OpenAI, Google, Apple, or Microsoft adds the feature natively, the standalone product becomes a paid version of a free default.

**Examples:**
- Anthropic shipped free cross-AI memory import in March 2026, eroded the "cross-platform memory portability" pitch overnight
- Apple Notes added AI summarization, squeezed several note-taking AI startups
- ChatGPT canvas, Claude artifacts, Gemini code execution, collapsed several "AI sandbox" startups

**What to do:**
1. Ask whether the value can be commoditized by a single lab. If yes, that's the existential risk.
2. Position deliberately *across* competing labs, they structurally won't connect to each other, so a neutral layer is the defense.
3. Have an enterprise-pivot plan ready in case the consumer wedge gets absorbed.

---

## The lifestyle business ceiling

**Pattern:** Strong PMF in a small niche caps at $1–3M ARR. A real business, a poor venture outcome.

**Why it matters:** VCs need an expansion path. A solid niche product is great for a founder but not investible at venture scale unless there's a credible expansion.

**Tell:** If the SAM is under $200M and there's no clear adjacent market that uses the same product primitives, it's a lifestyle business.

**What to do:** Define the stage-two market explicitly. Show why the same primitives are valuable to a larger or higher-ACV audience. Common bridge: prosumer → enterprise, where governance/audit/compliance features become high-value.

---

## Consumer privacy as the primary hook

**Pattern:** "We help users control their personal data."

**Why it fails:** People say they care about data control. They don't pay for it. A 15-year graveyard of PIMS (Personal Information Management Services) proves this.

**What to do:** Privacy and control are *trust enablers*, not hooks. The hook is the felt outcome (saving time, solving a workflow). Privacy is the reason they trust the solution enough to adopt.

---

## "We're the AI memory layer" (developer infrastructure already taken)

**Pattern:** A new startup pitching memory infrastructure to developers.

**Why it fails:** This category is well-funded with strong incumbents.

**Incumbents (as of 2026):**
- Mem0 ($24M Series A, Oct 2025)
- Letta (formerly MemGPT, Felicis-backed)
- Zep
- Supermemory ($2.6–3M seed)
- AWS AgentCore Memory

**What to do:** Don't compete with these unless there's a genuine differentiation a senior investor will recognize in 30 seconds. Otherwise, the developer-API space is closed. Move sideways into a different buyer (operator, enterprise, etc).

---

## The "agentic commerce broker"

**Pattern:** "Your AI agent transacts on your behalf; we broker the trust/identity/payment layer."

**Why it's risky:** Visa, Mastercard, Stripe, OpenAI, and Google are all building the rails. ACP (OpenAI+Stripe), UCP/AP2 (Google), x402 (Coinbase) are real protocols.

**What to do:** A non-technical solo founder cannot win an infrastructure-and-trust race against payment networks and AI labs. If the idea is this, redirect to the consumer-control surface that sits on top of whatever rails win.

---

## "We'll be the protocol" (standard-setting trap)

**Pattern:** A small team pitches itself as the open standard / protocol others build on.

**Why it fails for early founders:** Standards get set by giants with distribution. MCP was set by Anthropic. Payment protocols by Visa/Stripe. A two-person team rarely sets a standard that competing giants adopt.

**What to do:** Build product value *on top* of whatever standard wins. Don't try to be the standard unless you have the distribution to enforce it.

---

## Consumer hardware AI wearables

**Pattern:** "An AI device on your body that always knows context."

**Recent graveyard:**
- Humane Pin (shipped, refunded, exited 2024–2025)
- Rabbit R1 (panned at launch)
- Limitless Pendant (acquired by Meta Dec 2025, hardware sales stopped)
- Friend (mixed reception)

**What to do:** If hardware, be specific about why it's not a phone app. If the answer isn't a sharp clinical need (eldercare, accessibility) or a sharp environment need (no-phone workflow), it's probably a phone app.

---

## "Enterprise is the future" without earning it

**Pattern:** Founder pivots from consumer to enterprise mid-thesis because the consumer TAM is small.

**Why it's a trap if not phased carefully:** Enterprise sale is a different product (admin, SSO, audit, SOC 2) and a different motion (9–18 month cycles, security review, procurement). A founder who can't ship the consumer product cannot ship the enterprise version.

**What to do:** Treat enterprise as a *phased expansion*, not a pivot. The consumer wedge must build the primitives and the team before the enterprise sale becomes credible. Stage-one wedge → stage-three enterprise is fine. Year-one enterprise pivot is almost always premature.

---

## Stated interest ≠ behavioral signal

**Pattern:** Founder shows survey results: "85% of respondents would use this."

**Why it's worthless:** People lie politely about products they would never pay for. The personal-data-vault graveyard is full of high survey-interest scores.

**What to do:** Only count behavioral signals. Installs that get returned to. Deposits or pre-orders with real money. Free-skill installs followed by feature requests. Convert every "would you" question into "have you" or "will you put down $5 right now."

---

## "It's a feature, not a company"

**Pattern:** The differentiator is a single feature that any incumbent could ship.

**Tell:** If the founder can't name the *system-level* defensibility, distribution, network effects, data flywheel, switching costs, regulatory moat, vendor neutrality, governance primitives, the idea is a feature.

**What to do:** Push hard. "What stops the incumbent from shipping this in 90 days?" If the answer is "nothing," it's a feature.

---

## A funded competitor enters: validate-but-not-occupy

**Pattern:** Mid-exploration, a well-funded startup (often YC-backed) launches into the same broad space. The founder panics that the idea is dead.

**Why it's usually not fatal, and sometimes good:** A funded competitor in the *broad* category often validates the market while occupying only one slice of it. The two questions that matter:
- Are they targeting the *same persona* (your specific wedge) or an adjacent one (e.g., teams vs. solo operators)?
- Are they building the *same defensible primitive* (e.g., governance) or just the commodity layer (e.g., sync)?

If they're sync-first and you're governance-first, they've proven demand and handed you a foil to position against. If they're attacking your exact wedge with your exact primitive, that's serious and you need a sharper differentiator or a new wedge.

**Example:** Imagine you're building a governance-first, user-owned memory product, and a well-funded YC startup launches a cloud-hosted, team-first memory product with broad read access and no per-agent governance. That validates the category and hands you a clean negation ("we are not a cloud sync product"), while revealing a gap they left open: users who need governance the sync products don't provide. The move is to position against them, not to panic.

**What to do:** Don't panic. Run the two questions. Then update three things in the doc: the competitive landscape (place them in their actual slot), the "what we are not" negation (name them), and risk #1 (name them as a near-term funded competitor, mitigation being your differentiated position). Treat their funding as a why-now signal, evidence the market is real.
