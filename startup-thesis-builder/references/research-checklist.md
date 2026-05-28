# Research checklist

Before claiming any number, name, or market figure in the strategy doc, run the appropriate searches. Memory drifts and markets move fast, never quote from training data alone.

## Phase 1 research (persona)

Search to map who is actually building and complaining in the space:

- "[category] startups 2026" → who's recently raised
- "[category] Reddit complaints" → real pain in user voice
- "[adjacent tool] users want [X]" → unmet demand signals
- "how people use [tool] for [job]" → workflow patterns
- "[persona] AI stack" → what tools they actually run

Read 5–10 sources. Look for unprompted pain, not survey results.

## Phase 1.5 research (behavioral demand evidence)

This is the strongest pain signal short of running your own experiment. People paying real money to fix the problem right now, on freelance marketplaces. Do this for every thesis where the persona is plausibly hiring outside help.

**Search Upwork (and similar marketplaces) for paid job posts matching the pain:**
- "Upwork [category] freelance jobs"
- "Upwork [tool] workflow projects"
- "Upwork [problem] hire" (e.g., "Upwork AI workflow automation jobs")
- For each significant active post, capture: title, date posted, budget, what the operator wants done, link

**Search Upwork's freelancer directories for the persona's stack:**
- "Upwork [tool] experts" → median freelancer rate, range, count of profiles
- "Upwork [adjacent role]" → what tools freelancers list as the operator-paid stack

Pull at least 3-5 concrete examples with budgets and dates. Include them in the strategy doc as a dedicated "Real demand, in real money" section, and put the full sample in an appendix with direct links.

**What this evidence proves:**
- Operators are paying cash today to make the problem go away (strongest possible pain signal)
- The tool combinations match (or contradict) the persona stack you described
- The median freelancer rate suggests the price ceiling for the SaaS replacement

**What this evidence does not prove:**
- That operators would pay your SaaS price (different purchase model)
- The exact ARR conversion ratio from freelance spend to SaaS subscription

If the strategy doc cites freelance evidence, the section must explicitly call out both. Don't pretend freelance spend = SaaS demand. Flag the conversion ratio as the load-bearing assumption to validate in the crawl phase.

## Phase 2 research (competitive + graveyard)

Comprehensive scan in three buckets:

**Funded competitors:**
- "[category] startup funding 2025 2026"
- "[category] Series A B"
- Crunchbase / PitchBook equivalents if accessible

**Failed competitors:**
- "[category] shutdown"
- "[category] acquired"
- "[category] pivoted"
- "[category] startups that failed"

**Adjacent products and big-platform features:**
- "Claude memory feature 2026"
- "ChatGPT [category] feature"
- "Apple [category] launch"
- "Amazon [category] integration"

For each significant player found, capture:
- One-line description (no marketing copy, what does it actually do)
- Funding stage if known
- Link to vendor site
- Why they got traction or didn't

## Phase 3 research (sizing)

**TAM sources to look for:**
- Gartner forecasts
- Mordor Intelligence reports
- ABI Research
- McKinsey market sizing
- IDC

If you can't find a credible third-party TAM number, say so and build bottom-up.

**Bottom-up SAM** formula:
- Estimated total addressable population (e.g., Obsidian users globally)
- × estimated subset that fits the persona (e.g., 5–10% who use multi-AI)
- × pricing tier ($/month) × 12

Always show your work. Never quote a SAM number without explaining how it was constructed.

## Phase 4 research (verification before output)

Final fact-check pass before producing the strategy doc:

- Every funding round mentioned → verified via news source from the round date
- Every shutdown/acquisition → verified via primary news
- Every TAM number → linked to source in Appendix B
- Every competitor description → matches their current vendor site
- Every "as of [date]" claim → checked against current state

## What NOT to do

- Never quote training-data stats without re-verification
- Never use a number without a date attached
- Never give a precise figure (e.g., "85%") when only a range can be defended ("roughly 80–90%")
- Never cite a "study" without naming who conducted it
- Never reproduce more than 15 verbatim words from any source

## Format for references

Every cited fact appears in Appendix B in this format:

> **[label].** [Description of source]. [Publisher], [date]. [URL]. [Optional context on what was confirmed.]

If the source is approximate or anecdotal, label it inline:
> *(Working estimate, to be tightened in validation interviews.)*
> *(Approximate; widely cited in community sources without primary publication.)*
