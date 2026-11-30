# QCAI Audit Stage 2 — Triage: DCA Guardian (GuardianVault)

- **Audit:** QoreChain AI Security Audit, dashboard.qorechain.io/audit
- **Run:** 30 Nov 2026, 07:15–07:23 WIB — FREE daily run (quota reset 00:00 UTC
  = 07:00 WIB). No on-chain deduction: dashboard wallet balance verified
  200,965 QOR before and after the run (see QCAI_RUN_LOG.md).
- **Result:** Security Score **82/100**, Risk Level **MEDIUM**, Quantum Readiness
  **QUANTUM-SAFE**, 5 findings (1 HIGH, 2 MEDIUM, 1 LOW, 1 INFO).
- **Report:** `docs/QCAI-audit-stage2.pdf` (generated 11/30/2026 7:22:29 AM,
  Contract Name: GuardianVault, Blockchain: qorechain).
- **Source audited:** `flattened/GuardianVault.flattened.sol` (1,302 lines,
  53,213 bytes, byte-identical to the repo copy; fetched fresh from raw
  GitHub before the run). Triage below is against
  `contracts/GuardianVault.sol` (468 lines).
- **Verdict: 0 real issues — 2 false positives, 1 accepted by design,
  1 accepted risk, 1 informational (positive confirmation).**
  No code changes made.

## Method note — line numbers

The PDF's cited line numbers are approximate and do not match
`contracts/GuardianVault.sol` exactly (same behaviour as the stage 1 report
and the other projects' reports). This triage cites the ACTUAL line numbers
from the repo contract, verified by reading the file.

## Score note — stage 2 (82) vs stage 1 (65)

The source did NOT change between stage 1 and stage 2 — the same flattened
file (1,302 lines / 53,213 bytes, byte-identical) was audited both times.
The score difference reflects a different finding set from the analyzer
(stage 1: 6 findings including a CRITICAL about a TODO that does not exist;
stage 2: 5 findings, none of them the stage 1 set). Scores are not directly
comparable across runs; the analyzer's finding set varies run to run. The
score is recorded as-is on the report; the triage is the authoritative
reading of the code.

## Finding 1 — HIGH: "ML-DSA-87 Implementation Dependency" (PDF: GuardianVault.sol:105)

Report claim: "The contract relies on QoreChain's native ML-DSA-87 precompile
for quantum-safe signature verification. This introduces a dependency on the
specific implementation quality and security of the precompile, which could be
a single point of failure if not properly audited."

**Verdict: ACCEPTED BY DESIGN.**

Evidence (`contracts/GuardianVault.sol:389-421`, `:66`, `:134-135`):

- The dependency is the design itself, not an oversight: this vault's entire
  purpose is PQ-gated owner control on QoreChain Diana. The EVM cannot
  verify ML-DSA-87 signatures natively, so the chain-native precompiles are
  the only way to do it — `pqcVerify` (Diana: 0x0A01) and `pqcKeyStatus`
  (Diana: 0x0A02), passed as immutable constructor arguments and documented
  in the NatSpec (`:134-135`).
- `_verifyPqc` fails closed on any precompile problem: a `false` from
  `pqcVerify` reverts `PqcBadSignature()` (`:420`); an unregistered key,
  unproven possession, wrong algorithm ID, or pubkey mismatch each revert
  (`:406-411`). A broken precompile can deny owner actions; it cannot
  authorise a forged one.
- A Solidity fallback implementation of ML-DSA-87 is not feasible or
  desirable — it would be unaudited, gas-prohibitive, and strictly weaker
  than the chain-native implementation the fest is built around. There is
  nothing in the contract to change; the residual is a chain-layer trust
  assumption shared by every PQC entry on the platform.

## Finding 2 — MEDIUM: "Reentrancy Risk in Non-Reentrant Functions" (PDF: GuardianVault.sol:144)

Report claim: "While the contract uses ReentrancyGuard, some functions like
executeDca() and withdraw() have complex interactions with external contracts
(AMM, ERC20 tokens) that could potentially introduce reentrancy
vulnerabilities if those contracts are malicious or compromised."

**Verdict: FALSE POSITIVE.**

Evidence (`contracts/GuardianVault.sol:204-245`, `:338-360`):

- `executeDca` is `nonReentrant` (`:204`) and follows
  checks-effects-interactions strictly: ALL guard state is updated BEFORE
  any state-changing external call — `spentDayBucket`, `spentInDay`,
  `lastExecutionAt`, `lastPrice`, `executionCount`, `totalSpent` (`:232-237`)
  — and only then do `spendToken.forceApprove(...)` (`:239`) and
  `amm.swapExactIn(amountIn)` (`:240`) run. The single write after the swap,
  `totalAcquired += amountOut` (`:242`), is a pure accounting accumulator
  read only by the `getState()` view; it cannot be leveraged for reentrancy.
  The only external call before the state updates is `amm.spotPrice()`
  (`:223`), a view read that changes no state, and re-entry is blocked by
  the guard anyway. (Same conclusion as stage 1 finding 2, which triaged
  the identical code.)
- `withdraw` is `nonReentrant` (`:344`), allowlists the token to the vault's
  own two tokens (`:348-350`), verifies the PQ signature first (`:356`),
  increments `pqcNonce` (`:355`) BEFORE `safeTransfer` (`:358`) — so even a
  re-entered call would carry a consumed nonce and a spent signature.
- Note the report's own recommendation is inverted: it asks to "ensure all
  external calls are made before state updates", which is the opposite of
  the checks-effects-interactions pattern — the code already updates state
  before external calls, which is the correct order.

## Finding 3 — MEDIUM: "Insufficient Validation of AMM Price" (PDF: GuardianVault.sol:163)

Report claim: "The circuit breaker logic relies on AMM spotPrice() returning
a valid value. However, there's no validation that the price is within
reasonable bounds or that the AMM is functioning correctly."

**Verdict: ACCEPTED RISK.**

Evidence (`contracts/GuardianVault.sol:223-224`, `:249-267`):

- The claim "no validation" overstates the case — the price IS validated,
  in two layers. First, a zero price is rejected outright:
  `uint256 price = amm.spotPrice(); if (price == 0) revert InvalidPrice();`
  (`:223-224`). Second, `_enforceBreaker` enforces a relative bound: the
  anchor is the first price observed in the current window, and any move of
  more than `breakerThresholdBps` from the anchor reverts the execution
  (`:253-267`). A violently manipulated price trips the breaker and the buy
  does not happen — the design fails closed, as the NatSpec documents
  (`:249-252`: "a violent move INSIDE one window is the attack/manipulation
  scenario we refuse").
- What genuinely does not exist is an ABSOLUTE bounds check against an
  external reference price. That is a deliberate architectural choice, not
  an omission: the AMM is the single immutable allowlisted venue (set once
  in the constructor), and there is no second oracle on Diana to compare
  against. Adding one would be a different architecture, out of scope for
  this vault.
- Residual exposure is bounded by design: a manipulated price that stays
  within the threshold band of the anchor can only move at most one
  `perTxCap`-sized buy per call, capped per UTC day by `dailyCap`
  (`:208-214`), and every buy still lands the target token in the vault.
  The risk is accepted as stated; no code change.

## Finding 4 — LOW: "Missing Input Validation for Large Values" (PDF: GuardianVault.sol:119)

Report claim: "The contract doesn't validate that input parameters like
dailyCap, perTxCap, and breakerThresholdBps don't exceed maximum safe values
that could cause integer overflow issues."

**Verdict: FALSE POSITIVE.**

Evidence (`contracts/GuardianVault.sol:2`, `:148-181`):

- The claimed overflow vector does not exist. The contract compiles with
  `pragma solidity ^0.8.24` (`:2`), where arithmetic is checked by default:
  any overflow in `spent + amountIn`, `totalSpent += amountIn`, or the
  deviation math reverts instead of wrapping. Overflow fails closed; it
  cannot silently corrupt a cap.
- The constructor already validates the three named parameters:
  `perTxCap_ == 0` reverts, `dailyCap_ < perTxCap_` reverts, and
  `breakerThresholdBps_ == 0 || breakerThresholdBps_ > BPS_DENOMINATOR`
  (10,000) reverts (`:163-166`). All three are `immutable`, set once at
  deploy by the owner. A large `dailyCap` is a deployment-time policy choice
  (how much the agent may spend per day), not an overflow hazard — and the
  daily cap can only ever LIMIT spending, never create funds.

## Finding 5 — INFO: "Nonce Management" (PDF: GuardianVault.sol:186)

Report claim: "The contract correctly implements nonce management for PQ
signatures, ensuring each signature is single-use. This is a good practice
for preventing replay attacks."

**Verdict: INFORMATIONAL (positive confirmation).**

Evidence (`contracts/GuardianVault.sol:76`, `:303`, `:328`, `:355`, `:387`,
`:413`):

- Confirmed in the code. The current `pqcNonce` is bound into the signed
  domain message (`:413`, `actionMessage(action, extra, pqcNonce,
  deadline)`), and every owner action increments it after verification —
  `killSwitch` (`:303`), `setAgent` (`:328`), `withdraw` (`:355`) — so each
  signature authorises exactly one execution of exactly one action. The
  report's recommendation ("maintain this approach") is already the
  implemented behaviour. No action needed.

## Summary

| # | Severity | Finding | Verdict |
|---|----------|---------|---------|
| 1 | HIGH | ML-DSA-87 Implementation Dependency | Accepted by design |
| 2 | MEDIUM | Reentrancy Risk in Non-Reentrant Functions | False positive |
| 3 | MEDIUM | Insufficient Validation of AMM Price | Accepted risk |
| 4 | LOW | Missing Input Validation for Large Values | False positive |
| 5 | INFO | Nonce Management | Informational (positive) |

**0 real issues. No code changes.** The 82/100 score reflects the analyzer's
finding set for this run (a chain-trust assumption counted as HIGH, a
reentrancy premise contradicted by the code, and a relative-breaker design
read as missing validation) rather than defects in the contract.
