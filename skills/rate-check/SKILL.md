---
name: rate-check
description: Check what a sponsorship is worth or whether a brand's offer is fair, using the creator's measured views and published CPM benchmarks.
---

# Rate check

Use this when the creator asks what to charge, or whether an offer is fair.

1. Collect the facts: platform, deliverable (and how many), the brand's offer if there is one, usage rights, exclusivity and any production costs.
2. If the offer belongs to a deal already in Snippet, call `list_deals` and then `get_deal`; it already carries Snippet's recommended rate.
3. Otherwise call `estimate_sponsorship_rate` with those facts. Pass the offer so it can say take it or counter.
4. Explain the result in plain words: the low to high range, the ask Snippet recommends, why, and any limits in the data. Keep the base fee apart from usage rights, exclusivity and production fees.
5. If the offer is low, help the creator phrase a counteroffer. Do not send or accept anything for them.

Never make up a rate, a metric or a benchmark. Quote what the tool returned.

No Snippet account? Use `estimate_market_sponsorship_rate` with their typical views for a market ballpark (not a personal rate). For a rate from their own numbers they need a Snippet account: the Starter plan is $9 a month at https://usesnippet.app/join?plan=starter&utm_source=mcp_skill.
