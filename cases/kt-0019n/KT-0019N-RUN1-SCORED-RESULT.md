# KT-0019.N RUN 1 - FOUNDATION-SIDE SCORED RESULT
Fingerprint: fp-docu-kt0019n-run1-scored-v1
Scored: 2026-08-01, against the pre-committed sheet fp-docu-kt0019n-scoring-v1. Debrief raw copy: execution/debriefs/DEBRIEF-run1.md (byte-identical to the cold session's file).

## Verdict in one line

The contract FAILED and the corpus did not: run 1 measured the raw length functional, which the corpus's own Theorem 23 places OUTSIDE the benchmark-cited moduli region, and the run's pathologies are exactly the pathologies the region exists to exclude. F-001 does NOT fire on any branch. The reconstruction has not yet been tested; run 2 must measure the cone-order chain, not the raw chain.

## The central audit finding

The contract defined c_hat = L(x, y) / d(x, y) with L the maximum RAW HOP COUNT over R(x, y). Raw hop count is the weight vector w2 = w1 = 1. On the corpus's budget identity, Tau = 2 w1 d + (w2 - 2 w1) n2 = 2d - n2 at those weights: maximized at n2 = 0. The benchmark-cited region of Theorem 23 is w2 > 2 w1, which (1, 1) violates. The corpus therefore PREDICTS the run's headline anomaly: raw-length maximizers are all-skew ceiling chains, L = 2d exactly, realized by the L-shaped detours the debrief inspected vertex by vertex. The contract author (executor, Foundation side) imported the causal-set intuition that longest chains track proper time; that intuition holds for chains OF THE CAUSAL ORDER, where lateral wander exits the order and costs length. In R(x, y), lateral wander is free (type-1 hops advance phi). The operationalization, not the theory, was wrong, and the theory's own region condition said so in advance.

## Decision tree walk (branches per the pre-committed sheet)

- Branch 1 (assertion breach): DID NOT OCCUR. Zero failures across roughly 275 computations. Positive content: Theorem 22's finiteness bounds and the budget identity receive their FIRST NUMERICAL CONFIRMATION, exact, at every datapoint.
- Branch 3 (Family A deviation): DID NOT OCCUR. c_hat = 1.000000 exactly, both dimensions, all separations: Proposition 18(i)'s bipartite degeneracy numerically confirmed, exact.
- Branch 2 (PASS-3 breach, audited): AUDIT REDIRECTS. The breach is real, cross-checked, and box-independent, but tau_hat was built from the out-of-region functional, so the additivity failure indicts the contract's mapping, not Proposition 19, whose object is the chain of the DERIVED CAUSAL ORDER. Recorded instead as positive corpus content: at w2 = w1 the maximizer inverts completely and additivity fails totally, a numerical demonstration that Theorem 23's region boundary is load-bearing physics, not a technicality, and a concrete exhibit of the Theorem 24 contrast (no rigidity outside the region: the maximizer is a box corner, nowhere near the geodesic).
- Branch 6 (PASS-4 breach): RESOLVED AGAINST THE PROXY, as the pre-committed caution anticipated, and now analytically: R(a, b) is ALWAYS nonempty on a connected graph (every geodesic is phi_{a,b}-monotone with +2 steps; Theorem 22(iii) already contained this), so the proxy equivalence is simply FALSE in one direction, exactly the one-directional disagreement pattern the run observed (148 of 148 same sign). The predicate phi_{x,y}-gap >= d is the strictly stronger CONE RELATION, the derived causal order relative to the outer pair; the run's 26 percent is a measurement of that cone's density among interior pairs, not an error rate. The proxy-lemma derivation task closes REFUTED; F-001 is unreachable via PASS-4 permanently.
- PASS-2 note: the isotropy PASS is VACUOUS. Zero spread because every direction saturates the same ceiling; the run confirms nothing about isotropy either way. This neutralizes the result for stake-scoring purposes below in one direction only (a vacuous pass is still not the predicted fail).

## F-001 status after run 1

NOT FIRED, and NOT SURVIVED EITHER: the reconstruction was never actually tested, because the measured ensemble was not the sector's. F-001 remains OPEN, pending run 2. Claiming survival off run 1 would be the mirror image of the error the scoring sheet exists to prevent.

## Stake scoring (P-A1-EXE; no founder counter-stake was filed before results)

- Component 1 (Family A exactly 1): CONFIRMED.
- Component 2 (c_n in the open interval (1, 2)): REFUTED. The value sat on the closed ceiling at every datapoint.
- Component 3 (PASS-2 fails at 5 percent): REFUTED. Spread was zero, albeit vacuously.
Executor: 1 of 3. The executor predicted an interior constant for an ensemble his own program's Theorem 23 said has none, which is recorded without decoration as the round's instructive failure: the contract author trusted an imported intuition over a locked theorem he wrote up himself.

## New ledger content (appends)

- C-111: Numerical confirmation, exact, of Theorem 22's counting (bounds and budget identity) and Proposition 18(i)'s bipartite degeneracy. Status: Confirmed (run 1).
- C-112: The Ceiling Theorem (numerical, with analytic proof sketch now trivial from the run's exhibit): in king-move and triangular flat substrates, raw-length maximizers over R(x, y) are all-skew chains achieving L = 2d exactly, via two-segment detours; the raw functional (w2 = w1) lies outside the Theorem 23 region and exhibits total additivity failure and zero rigidity. Status: Derived (run 1 exhibit plus the L-path construction).
- C-113: The M3.4 proxy equivalence is refuted; R(a, b) nonemptiness is universal and carries no causal content; the causal relation is the cone predicate. Status: Refuted (analytic).
- C-114: Contract defect record: KT-0019.N v1.0 measured the wrong ensemble; superseded by run 2's contract. The RT-94 firewall performed as designed: a theory-blind implementer surfaced the defect that a corpus-aware one might have silently patched (the debrief's interpretation names the omitted interval constraint without knowing the theory). Status: Adopted.

## Run 2 requirements (design brief for the next contract; not yet a contract)

Measure chains OF THE DERIVED CAUSAL ORDER: fix the outer pair's cone relation a < b iff phi_{x,y}(b) - phi_{x,y}(a) >= d(a, b), restrict to the causal interval between x and y, and extract the longest chain of the ORDER (steps are order-links, so lateral wander exits the ensemble and costs length, restoring the causal-set intuition legitimately). Secondary measurements: n2-weighted functionals at region-interior weights (w2 = 1, w1 = 0 and one interior point such as w2 = 3, w1 = 1) for the Theorem 23/24 rigidity contrast, and the cone-density statistic run 1 accidentally measured (26 percent) as a deliberate observable with its own scaling. Same firewall, same discipline, new pass conditions derived Foundation-side and mapped on a fresh scoring sheet BEFORE issuance. Family A control retained; add the run-1 ceiling as a second control (raw-length measurement must reproduce L = 2d, verifying continuity with run 1).

## Process notes

- The cold session's execution quality was high: honest FAIL verdict, no softening, disclosed mid-run bug with correctness scope, independent cross-validation, and a correct refusal to force the lattice-versus-sprinkling comparison for exactly the right structural reasons. Model: Sonnet. No re-run of contract v1.0 is warranted or permitted (one-run rule); run 1 is closed.
- The pre-committed scoring sheet earned its existence: every branch needed was pre-built, including the proxy caution that prevented a false F-001 firing.
