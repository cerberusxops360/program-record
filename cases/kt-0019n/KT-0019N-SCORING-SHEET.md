# KT-0019.N FOUNDATION-SIDE SCORING SHEET
Fingerprint: fp-docu-kt0019n-scoring-v1
Status: PRE-COMMITTED 2026-08-01, before any results existed. This file must not be revised after the debrief lands; discrepancies between this sheet and the wish to score leniently are themselves findings.

## Purpose

The contract declared pass conditions blind to the theory. This sheet declares, equally in advance, what each outcome MEANS against the corpus: which claims each result confirms or falsifies, which combinations fire Failure Ledger F-001, and which outcomes indict the test rather than the theory. Written Foundation-side; the cold session never sees it.

## Mapping: contract condition to corpus claim

| Contract item | Corpus claim under test | Notes |
|---|---|---|
| Runtime assertions (d <= m <= 2d; budget identity 2n2 + n1 = 2d) | Theorem 22(i) (C-077), the finiteness counting | A single assertion breach on a verified-correct implementation falsifies Theorem 22 directly. Highest-severity outcome in the run. |
| Family A control (bipartite, c_hat = 1 exactly) | Proposition 18(i) (C-081), bipartite degeneracy | A deviation here means EITHER implementation error OR Prop 18(i) false. Protocol: full code audit BEFORE any scoring; only an audited deviation scores against the corpus. |
| PASS-1 (1 < c_n <= 2, convergent, Families B/C) | Theorem 22(iii) nontriviality; Prop 18(i) non-bipartite richness; S-2 limit behavior | Non-convergence at accessible sizes is first treated as finite-size; genuine non-convergence escalates toward F-006 territory, not F-001. |
| PASS-2 (direction spread <= 5%) | Prop 17's cone-field isotropy expectation in the limit; RT-50 approximability lineage | See pre-registered stake below. Anisotropy at finite separation is expected on lattices; the corpus question is the TREND with separation, which the contract does not directly measure. A FAIL-2 therefore triggers ANALYSIS (trend extraction from the tables), not automatic F-001. |
| PASS-3 (additivity <= 3%) | Proposition 19 (C-099), counting calibration; Prop 19's Brightwell-Gregory shape | A clean breach on audited code is an F-001 candidate: the reconstruction's own metric fails additivity. |
| PASS-4 (order recovery >= 99%) | See the caution below before scoring anything. | |

## Caution, recorded in advance: M3.4 tests an UNPROVEN lemma

The contract's order-recovery criterion equates "R(a, b) nonempty" with "phi_{x,y}(b) - phi_{x,y}(a) >= d(a, b)". That equivalence is NOT a locked theorem of the corpus; it is a plausible reachability lemma the contract's author used as an operational proxy. Consequence, pre-committed: a PASS-4 failure is scored FIRST against the proxy lemma, not against the reconstruction. If disagreement cases (which the contract requires verbatim with coordinates) show a systematic pattern, the correct outcome may be a NEW derivation task (prove or refute the proxy) rather than an F-001 firing. Scoring a corpus falsification off an unproven test criterion would be exactly the kind of error this program exists to avoid, in either direction.

## F-001 decision tree (pre-committed)

1. Assertion breach, code audited correct: F-001 FIRES at maximum severity. Errata process opens on 0014. All Track C preparation suspends.
2. PASS-3 breach, code audited correct, finite-size effects excluded (discrepancy stable under box doubling): F-001 FIRES.
3. Family A deviation, code audited correct: F-001 FIRES via Prop 18(i).
4. PASS-1 non-convergence: DOES NOT fire F-001; opens an S-2/F-006 analysis item.
5. FAIL-2 (anisotropy > 15%): DOES NOT fire F-001; opens the trend analysis; escalates to founder decision with the analysis attached.
6. PASS-4 breach: DOES NOT fire F-001 directly; opens the proxy-lemma derivation task; F-001 reachable only if the proxy is subsequently PROVEN and the breach survives.
7. Any HALT the cold session executed per its Section 5: treated as a successful contract execution; the halt reason is the finding.

## Pre-registered executor stake (per the standing per-project procedure, Track A campaign block 1)

P-A1-EXE, staked before results: (1) Family A returns exactly 1 and validates the implementation. (2) PASS-1 holds for Families B and C with c_n in the open interval (1, 2). (3) PASS-2 does NOT hold at the 5 percent threshold: direction spread lands in the MARGINAL band or worse, because lattice anisotropy is real at accessible separations and the contract's isotropy threshold was set optimistically. Component (3) is the adversarial component; a clean PASS-2 refutes it. Founder counter-stake invited at review, before reading the debrief if possible.

## Scoring protocol when the debrief lands

1. Copy the debrief raw into execution/debriefs/. No edits, including typo fixes.
2. Code audit FIRST for any negative result (assertion breach, Family A deviation, PASS-3/PASS-4 breach). Audit is Foundation-side, reading the cold session's committed code.
3. Walk the decision tree above; record which branch fired and why, citing debrief tables by section.
4. Score P-A1-EXE and any founder counter-stake under the stake-quality rule.
5. Write the scored result to execution/results/, update ledger/wagers.md and the Failure Ledger status, and record the run in the ADAM manifest.
6. Only then: decide run 2 (parameter extensions, additional families) as a NEW contract, never as a rerun of this one.
