# VeriMarket — Concept Document

**Status:** Initial concept, December 2026
**Working name:** VeriMarket (domain: verimarket.com is taken; unsealed.market appears likely free on registry but unconfirmed)
**Core thesis:** A present-tense claim verification market with bonded checker pools, sealed whistleblower disclosure, and split chain-of-custody evidence handling — built to make deception expensive and verifiable truth cheap.

---

## 1. The Spine

Someone posts a claim about something happening *right now*, with a bond and a settlement rule a machine can check. If it can't be checked mechanically, it enters the checker pool where bonded, reputation-weighted humans vote, and their accuracy history is the only thing that gives their vote weight. Dangerous claims — the ones where the evidence would get someone hurt — go in sealed. The hash is public, the documents are encrypted, and release fires only when a threshold of independent authorities acknowledge receipt on-chain, which itself becomes the public timestamp that starts the race for who responds. Evidence that needs physical proof follows a split chain of custody — sampler, transporter, blind randomized lab — every hand a transaction, every seal a hash. The person with the truth but no money files free, earns a score, gets backed by capital that wants first access to contrarian claims, and climbs toward checker status on demonstrated accuracy alone. The brokerage is a non-custodial contract taking a cut of resolutions, not trades. Polygon runs the market, Ethereum anchors the hashes, and the whole thing can be forked if any pool captures.

---

## 2. Layer 1 — The Market (Present-Tense Claims)

### What it is
Polymarket pays you for predicting the future. VeriMarket pays you for proving the present.

### Mechanics
- Anyone posts a claim: a clear statement, a settlement rule a computer can verify, a minimum bond.
- Opposing party posts the counter-stake. The spread is the uncertainty gauge.
- Settlement is mechanical: the link either resolves or it doesn't, the price either matches the feed or it doesn't, the sample hash either matches or it doesn't.
- Fee structure: a small percentage of the *winning pot at resolution*, not per trade. This aligns the broker's incentive with volume of settled claims, not with any particular outcome.

### The critical design flip
A two-sided bet on facts a computer can check won't fill. If the link is dead, nobody rational takes the other side. The fix is flipping from betting to **optimistic assertion**: you assert, post bond, and anyone can challenge within a window. This turns it into a claim-and-challenge system — which is exactly what the contrarian mechanic needs anyway.

### What doesn't transfer from Polymarket/Kalshi
- Their resolution layer (outsourced to oracles/committees) — replaced by bonded rotating auditors.
- No evidence rail attached to trades — VeriMarket requires the evidence trail as a first-class object.

---

## 3. Layer 2 — The Checker Pool

### Entry
- Post enough correct claims or disputes → accumulate a score.
- High scorers get invited into the pool.
- Pool votes on claims that can't be machine-settled (context, independence of sources, etc.).
- Vote weight is proportional to demonstrated accuracy history, not credentials, capital, or followers.
- New members have near-zero weight until they build a record.

### Anti-capture
- Fork threat: if rulings drift from verifiable reality, anyone exits, takes the bond mechanics, and starts a competing pool. The market decides which pool was honest.
- Bonded participation: checkers lock collateral, earn from settlement fees, forfeit on proven error.

### Sequencing risk (from gap analysis)
Open the checker pool *before* the free-assertion queue has volume and the pool starves — no analysts to back, no claims to vote. Queue first, backers second, pool third.

---

## 4. Layer 3 — Sealed Whistleblower Disclosure

### Bonded anonymity
- Whistleblower hashes documents, posts hash + timestamp + nominal bond. Identity never revealed.
- Prover (someone with capital and conviction) posts a larger bond underneath: "I have independent reason to believe this is real."
- If the claim verifies, prover collects from bounty pool or counterparty. Whistleblower's sealed hash proves priority.
- Neither side knows the other's identity.

### The payload split
- **Public layer:** claim statement + hash. Enough to price the market and prove priority.
- **Evidentiary layer:** actual documents, encrypted to a key that releases only under a pre-agreed trigger.

### The trigger
- Threshold scheme (e.g., 2-of-3 or 3-of-5) across independent authorities (local, state, federal).
- Every partial signature is an on-chain event — unilateral unlock attempts are visible.
- The authority receipt becomes the fuse: the moment the delivery transaction confirms, the public layer unlocks automatically. No human committee votes on release.
- Non-acknowledgment is itself visible on the ledger. Silence is a public fact.

### The core trap (from gap analysis)
A 1-of-3 partial signature leaks an active investigation to front-runners before release. But requiring 2-of-3 means if authorities simply don't respond, the evidence is bricked permanently after the filer is already exposed. The trigger that protects you is the same one that can silence you. Open design question: does a time-lock eventually fire anyway, or does non-acknowledgment count as suppression and trigger a louder release path?

### Shared bond currency conflict (from gap analysis)
Market participants could short a sealed claim they know is coming. Fix: separate currencies per layer. Cost: fragmentation that starves the early market of liquidity. This is the highest-priority unresolved tension.

---

## 5. Chain of Custody — Physical Evidence

Split into independent pieces that can't be quietly altered together:
1. **Sampler** draws the sample, seals it in a tamper-evident container with a unique hash printed on the seal.
2. **Transporter** (different party) moves it.
3. **Lab** — drawn randomly from a pre-committed pool of accredited labs, receives it *blind* (doesn't know whose claim it serves).

Seal hash checked on arrival against the on-chain record before the container is opened. Hash mismatch → sample void, lab flagged. Randomization means the accused can't lean on a known local lab because they don't know which lab is coming until the seal is in transit.

Sampling protocol itself committed on-chain *before* anyone dips a vial.

---

## 6. The Contrarian-Without-Money Path

### The inversion
Backer model has a trust problem: the backer must believe the analyst before the analyst has a record. So invert the sequence:
- Anyone files a **free, zero-bond assertion**. It sits in a public queue with no market attached.
- Backers browse the queue like a deal-flow feed. When one funds it, the bond posts and the clock starts.
- The analyst never risks capital they don't have. The backer never funds blind because the claim text is public before money moves.
- What the backer is really buying: first look at verified contrarian claims — itself a scarce asset.

### The three rungs
1. **File accurate free claims** → visible accuracy score, no money attached.
2. **Score unlocks micro-bond eligibility** → small bonds the platform or a liquidity pool co-signs. Skin in the game is reputation plus capped shared risk, not personal cash.
3. **Full checker pool membership** → voting weight from accumulated record.

Each rung converts demonstrated accuracy into progressively more expensive trust — the only collateral that can't be faked by someone with money but no insight.

---

## 7. The Brokerage

- Non-custodial smart contract. Nobody at the company can freeze funds or quietly edit market rules. You can't bribe or capture code the way you capture a person.
- Takes a cut of resolutions, not trades.
- Open design question: should the brokerage also route claims to the checker pool when they can't be machine-settled, or does that handoff belong to a separate contract? Routing through the same contract keeps fees clean but concentrates power. Splitting adds a trust boundary at the worst possible place.

---

## 8. Chain Architecture

| Layer | Chain | Role |
|---|---|---|
| Public market | **Polygon** | Trading engine, sub-7ms matching, proven at $4B+ World Cup volume |
| Attestation anchor | **Ethereum mainnet** | Settlement layer, institutional legibility, hash pinning that survives Polygon/XRPL forks |
| Parallel rail | **XRPL** | Native escrow for bonds, AMM, 3-5s finality, sub-cent fees — bond mechanics native rather than emulated |
| Dispute logic | Off-ledger oracle or bridge | XRPL's thin smart contract story requires this for anything beyond simple escrow |

**Long-term risk that matters:** post-quantum readiness. Ethereum targets 2027. XRPL has a hybrid signing proof of concept running. A truth market whose entire value is an immutable record cannot afford a ledger that goes soft on cryptography in ten years.

---

## 9. Gap and Optimization Analysis — Summary of Findings

### Biggest hole
Layer 3's trigger mechanism (the 1-of-3 vs 2-of-3 trap). No clean resolution exists yet.

### Attack paths identified
1. **Front-running via partial signatures** — 1-of-3 leaks investigations early.
2. **Market shorting of sealed claims** — participants bet against claims they know are coming. Mitigated by currency separation, at the cost of liquidity fragmentation.
3. **Pool capture** — faction accumulates score, votes its own interests. Mitigated by fork threat.
4. **Contaminated measurement** — company-owned local lab slow-walks or falsifies test results. Mitigated by blind randomized lab selection + on-chain protocol commitment.
5. **Bricking via non-response** — 2-of-3 threshold means authority silence permanently seals evidence. Unresolved.

### Sequencing map (recommended order)
1. Free-assertion queue (volume first)
2. Backer funding layer
3. Checker pool (only after queue has critical mass)
4. Sealed disclosure layer (only after bond mechanics are proven)
5. Physical chain of custody (enterprise/institutional tier)

### Name analysis
- **unsealed.market** — appears likely free on registry, unconfirmed at registrar level. But "unsealed" reads as judicial court language and unsealed.is / unsealed.io are occupied.
- **verimarket.com** — taken (multiple registrants).
- **truth.market / verity.market / proven.market** — all taken.
- Recommendation from analysis: drop UNSEALED as brand; consider longer compounds or action-verb names that survive as protocol terminology.
- Open: verify unsealed.market at registrar; explore alternatives.

---

## 10. Lorca Labs Tech Transfer Map

Lorca Labs (lorcalabs.io) has the evidence primitives but not the market. VeriMarket has the market but not the primitives. The transfer:

| Lorca Component | VeriMarket Layer | Transfer Quality |
|---|---|---|
| Regulatory Evidence Locker (hash-chained receipts) | Attestation anchor (Layer 1/3) | Direct — same signed, replayable receipt structure pointed at Ethereum |
| Air-Gap Courier (sealed-carrier hops) | Chain of custody (Section 5) | Direct — three hops, each a hash check |
| Ephemeral Dead Drop (one-time key) | Whistleblower envelope (Layer 3) | Direct — post hash, burn access path |
| Verifiable Redaction Vault | Authority-receipt trigger | Cousin mechanic — legal-hold/minimization |
| Watermarking/steganography engine | Provenance mark on evidence images | Bridge — works in both sovereign and public-chain worlds |

**What doesn't transfer:** Lorca's air-gap assumption. VeriMarket needs the opposite — everything visible. The inversion is the design challenge, not the borrowing.

**Strategic question:** Is VeriMarket the public-facing market sitting on Lorca's sovereign infrastructure, or is Lorca the enterprise deployment target for institutions that can't touch a public chain? Two different companies wearing one brand.

---

## 11. Open Questions (Prioritized)

1. **Bond currency separation vs. liquidity** — how to prevent market shorting of sealed claims without fragmenting early liquidity.
2. **Trigger non-response path** — time-lock fallback vs. suppression-triggered loud release.
3. **Brokerage routing** — same contract vs. separate contract for checker-pool handoff.
4. **Micro-bond co-sign structure** — how the platform/liquidity pool caps shared risk on rung-two contrarians.
5. **Domain** — registrar-level verification of unsealed.market; fallback naming.
6. **Bootstrap seeding** — who provides the first round of trusted claims before the market has history to price against.
7. **Regulatory posture** — event-contract gray areas (Polymarket/Kalshi context) applied to present-tense verification claims.

---

## 12. Value Proposition

- **Direct market:** prediction-market crowd (Polymarket + Kalshi, billions in annual volume) migrating to present-tense verification.
- **Institutional:** media, platforms, compliance teams paying for fact-checking/brand-safety — selling them citable, defensible receipts.
- **Public good premium:** forkable open-source verification infrastructure. The moat is usage — the more the trail is cited, the harder to displace.
- **Creator value:** fee stream on settlements + attestation layer as standard ("verified on VeriMarket" as a badge with SEC-filing-number weight).
- **World value (honest case):** doesn't eliminate misinformation, but raises the cost of lying in public by making falsehoods expensive to defend and cheap to disprove. A tax on bad faith — with the acknowledged side effect that contrarian truth also gets expensive to assert, which the contrarian-without-money path is specifically designed to counter.
