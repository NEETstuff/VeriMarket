# VeriMarket Design Questions

Tracked design questions from the gap and optimization analysis. These are the two highest-priority unresolved tensions in the current spine.

---

## Design Question 1: Shared bond currency conflict between market layer and sealed whistleblower layer

**Priority:** High | **Layer:** 3 (Sealed Disclosure)

### Problem
Market participants could short a sealed claim they know is coming, profiting from the very disclosure the system exists to enable. The gap analysis identified this as the single highest-priority unresolved tension.

### Proposed fix
Separate bond currencies per layer — market-layer bonds in one denomination, sealed-disclosure bonds in another.

### Cost
Currency fragmentation risks starving the early market of liquidity, which is fatal at bootstrap.

### Open resolution paths to evaluate
1. **Time-delayed settlement windows** — sealed claims enter a quarantine period before market pricing is visible, preventing informed shorting.
2. **Asymmetric bond requirements** — sealed claims require larger prover bonds, making shorting economically irrational relative to the stake.
3. **Reputation-gated market access** — only checkers with established accuracy records can trade on sealed-claim-adjacent markets.
4. **Hybrid currency with conversion** — single currency but sealed-layer positions carry a premium that funds a separate insurance pool.

### Success criteria
A design where shorting a sealed claim is either impossible, unprofitable, or self-defeating, without fragmenting early liquidity below critical mass.

See CONCEPT.md Section 4 (Sealed Whistleblower Disclosure) and Section 9 (Gap Analysis, attack path #2).

---

## Design Question 2: Trigger non-response path for sealed evidence release

**Priority:** High | **Layer:** 3 (Sealed Disclosure)

### Problem
The 2-of-3 (or 3-of-5) threshold trigger that prevents unilateral authority unlock also means that if authorities simply don't respond, the evidence is permanently bricked after the filer is already exposed. The trigger that protects you is the same one that can silence you. The gap analysis flagged this as the second-highest unresolved tension.

### The 1-of-3 vs 2-of-3 trap
- **1-of-3:** Any single authority can unlock early, leaking an active investigation to front-runners and the accused before public release.
- **2-of-3:** Safe from unilateral action, but authority silence = permanent seal. The filer is exposed with no release.

### Open resolution paths to evaluate
1. **Time-lock fallback** — if no threshold is met within a defined window (e.g., 72 hours), the evidence auto-releases publicly regardless.
2. **Suppression-triggered loud release** — non-acknowledgment itself becomes an on-chain event that escalates: public notification, media ping, or a secondary lower-threshold path.
3. **Escalating threshold decay** — start at 2-of-3, decay to 1-of-3 after a warning window, giving authorities a chance to act privately before the public path opens.
4. **Filer-controlled abort** — the original filer retains a kill switch that forces public release if authorities stall, at the cost of their own bond.

### Success criteria
A trigger design where authority non-response cannot permanently silence evidence, while unilateral early unlock remains visible and expensive.

See CONCEPT.md Section 4 (The core trap) and Section 9 (Gap Analysis, attack path #5).
