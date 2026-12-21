# VeriMarket Gamification Mechanics — Anti-Corruption Design Directions

Brainstormed extensions to the core spine. Each mechanic changes what intent can buy rather than trying to remove intent. The shared principle: promote good behavior and meritocracy by making bad behavior more expensive or less lucrative.

---

## 1. Reputation Decay

Accuracy scores lose value over time unless you keep earning them. A checker who was excellent two years ago but hasn't voted since carries near-zero weight today.

**Why it matters:** Most captured systems start with someone building reputation early and coasting on it. Decay kills the moat that accumulated status creates. Power has to be continuously re-earned, not inherited from a past self.

**Design parameters to resolve:**
- Decay curve shape (linear, exponential, step function)
- Whether decay is global or per-claim-type (a checker great at link verification may be stale on source-independence judgments)
- Whether decay can be paused by active low-stakes participation (micro-votes that maintain currency without granting full weight)

---

## 2. Adversarial Collaboration

Instead of betting against each other, opposing parties are forced to jointly produce the evidence. Each side can veto the other's framing but must contribute to a shared document. You can't just attack — you have to build.

**Why it matters:** Turns the fight from destruction into construction. The output is something neither side could have produced alone, and both sides are invested in its quality because both shaped it.

**Design parameters to resolve:**
- What happens when collaboration deadlocks (mutual veto)
- Whether the shared document itself becomes the settlement artifact
- How to prevent one side from sandbagging contributions to stall the other
- Incentive split: does each contributor earn from the final artifact's acceptance, or from the process itself?

---

## 3. The Mirror Mechanic

Instead of punishing bad behavior directly, make it visible and expensive to hide. Every vote, every bond, every challenge is public and attributable. Corruption doesn't get banned — it gets a spotlight with a price tag.

**Why it matters:** Sunlight plus cost beats prohibition plus enforcement, because enforcement requires trusted enforcers (a new capture point) while sunlight requires only a public ledger.

**Design parameters to resolve:**
- Attribution granularity — full identity, pseudonymous handle, or wallet-only?
- Whether visibility is real-time or batched (real-time enables counter-strategies; batched enables pattern analysis but delays accountability)
- The cost layer: is the price tag the bond at risk, reputational, or both?

---

## 4. Quadratic Funding for Belief

The number of unique backers matters more than the size of any single backer's stake. A thousand people putting in a dollar each outweighs one whale putting in a thousand. This structurally punishes capture by concentrated capital and rewards distributed belief.

**Why it matters:** This is meritocracy in its purest form — the signal is breadth of conviction, not depth of wallet. A claim believed by many small participants outranks one believed by one rich participant.

**Design parameters to resolve:**
- Matching pool funding source (platform treasury, protocol fees, external grants)
- Sybil resistance — how to prevent one actor from splitting into many wallets to fake breadth
- Whether quadratic weighting applies to claims, to checkers, or to both layers
- Cap on maximum match per claim to prevent whale-matching-pool gaming

---

## The Connecting Thread

All four mechanics share one instinct: don't try to remove intent, change what intent can buy. Reputation decay makes past glory non-transferable. Adversarial collaboration makes destruction unprofitable relative to construction. The mirror makes hiding costlier than revealing. Quadratic funding makes concentration worth less than distribution.

None of these are in CONCEPT.md yet. They are candidate extensions pending evaluation against the sequencing map in Section 9 — which layer each belongs to, and whether any should enter before the bootstrap is stable.
