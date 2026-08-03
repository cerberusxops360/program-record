# KT-0019.N-R2 EXECUTION CONTRACT
**Cone-Order Interval Reconstruction Test**

Fingerprint: fp-docu-kt0019n-r2-contract-v1
Version: 1.0 | Issued: 2026-08-01 | Supersedes: fp-docu-kt0019n-contract-v1 (retired)
Firewall notice: This document is intentionally self-contained. The executing session must NOT receive any other document about the theory this test belongs to, including any prior run's contract, code, or debrief. If such material appears in context, halt and report a firewall breach. Implement only what is written here. Your job is to report what the numbers say, not to make the test pass.

## 1. Mission

On discrete lattice substrates, build a partial order from a potential function, measure how the CARDINALITY of order intervals scales with separation, and test whether that scaling recovers the substrate's dimension and behaves additively. Pass and fail conditions are declared in Section 6 in advance.

## 2. Definitions (complete; use nothing outside this section)

**Substrate.** An undirected, connected, locally finite graph G = (V, E). The graph metric d(a, b) is the minimum edge count of a path from a to b.

**Reference pair.** An ordered pair of distinct vertices (x, y). **Potential:** phi(q) = d(x, q) - d(q, y).

**Admissible chain (for the assertion suite only).** A path from x to y along edges with phi strictly increasing at every hop. Runtime assertions, checked on every admissible chain any computation touches: each hop changes phi by exactly 1 or 2; every admissible chain's hop count m satisfies d(x, y) <= m <= 2 d(x, y); and 2 n2 + n1 = 2 d(x, y), where n2 and n1 count the hops with phi-increment 2 and 1. Any assertion failure is a HALT (Section 5).

**Cone relation.** For vertices a, b: a PRECEDES b (written a < b) iff phi(b) - phi(a) >= d(a, b). Note this relation depends on the reference pair through phi. It is transitive (you may verify once and cite your verification).

**Interval.** I(x, y) = the set of vertices q with x < q and q < y, including x and y themselves. **Cardinality:** N(x, y) = |I(x, y)|.

**Ordering fraction.** Within I(x, y), the fraction of unordered vertex pairs {a, b} that are related by < (in either direction).

## 3. Substrate families

- **Family A (control): hypercubic lattice Z^n**, n = 2, 3, nearest-neighbor edges. Bipartite. Control prediction: the longest admissible chain equals d(x, y) exactly (every admissible chain is a geodesic). Confirming this validates the implementation.
- **Family B: Z^n plus all diagonal neighbors** (king-move adjacency), n = 2, 3. Non-bipartite.
- **Family C: triangular lattice**, n = 2. Non-bipartite.

Boxes: pad the region around the pair; verify convergence by doubling the padding and requiring N(x, y) unchanged. Separations: at least five values, geometrically spaced, from 8 up to the largest feasible under a 10-minute-per-datapoint budget. Directions (Families B, C): axis, face-diagonal, and one irrational-slope approximant such as (5, 3) or (5, 3, 2).

## 4. Measurements

- **M0 (controls).** (a) Family A: verify longest admissible chain = d exactly across separations, both n. (b) Family B, n = 2, one axis pair per separation: verify the longest admissible chain equals 2 d exactly (a known combinatorial ceiling of this definition set; it is a continuity control, not the object of study). Run the full assertion suite throughout M0.
- **M1 (primary: dimension recovery).** For each family (B, C), dimension, and direction: compute N(x, y) across separations. Fit log N against log d(x, y) by least squares; report the slope s and intercept per configuration, with residuals. The recovered dimension is n_hat = s.
- **M2 (isotropy of the interval).** For each family and dimension, report the spread of the fitted constant N / d^s across the three directions (max minus min over mean), and the spread of s itself.
- **M3 (additivity).** Family B, n = 2, axis pair at the largest converged separation D (even). Let z be the GEOMETRIC midpoint: the vertex halfway along the straight axis segment from x to y. Define tau(a, b) = N(a, b)^(1 / n_hat) using M1's fitted n_hat for that configuration, computing each N in its own independently padded, doubling-verified box. Report the relative discrepancy |tau(x, z) + tau(z, y) - tau(x, y)| / tau(x, y). Repeat for the face-diagonal direction with the diagonal midpoint.
- **M4 (ordering fraction).** For each family/dimension at three separations: compute the ordering fraction within I(x, y) (exact if |I| <= 3000 pairs feasible, else on 5000 uniformly sampled pairs, stating which). Report its value and its trend with separation. This is characterization, not a pass condition.
- **M5 (literature check, only after M0 through M4 are computed and written).** Search the literature on dimension estimation from partial orders (keywords: ordering fraction, dimension estimator, causal set, interval cardinality, Myrheim, Meyer). Report what the analogous estimators are and their reference values, then state plainly whether this contract's lattice quantities are comparable objects; do not force a comparison.

## 5. Guardrails and hard stops

- HALT on any assertion failure; that is a finding.
- HALT if M0(a) or M0(b) deviates from its stated exact value.
- Exact computation for d (BFS) and N (exact enumeration within converged boxes); sampling permitted only where Section 4 explicitly says so.
- Report anomalies verbatim before interpreting; interpretation only in the debrief's labeled section.
- Do not modify this contract; if ambiguous or infeasible, stop and ask.
- Fresh directory, git init, commit code and raw outputs, no writes outside it.

## 6. Pass and fail conditions (declared in advance)

- **PASS-0:** both M0 controls exact; zero assertion failures.
- **PASS-1 (dimension recovery):** for every Family B/C configuration, |n_hat - n| <= 0.15, with fit residuals reported and no monotone drift of the local slope with separation exceeding 0.1 across the tested range.
- **PASS-2 (isotropy):** direction spread of n_hat at most 0.1 absolute; spread of the constant at most 10 percent. Constant spread 10 to 25 percent: MARGINAL. Above 25 percent: FAIL-2.
- **PASS-3 (additivity):** M3 discrepancy at most 5 percent in both tested directions.
- **FAIL on: any HALT, any control deviation, PASS-1 breach, or PASS-3 breach.**
- A FAIL is a successful execution of this contract. One full honest run, then the debrief. No selective reruns.

## 7. Debrief format (required)

1. Executive result per condition, one line each. 2. M1/M2 tables (N, s, constants, residuals, spreads). 3. M3 results with all component values. 4. M4 table and trend. 5. M5 summary, kept separate, with citations. 6. Anomaly log, verbatim. 7. Interpretation, labeled. 8. Environment: commands, runtimes, commit hash, achieved ranges reported honestly without extrapolation.

## 8. Environment

oracle-prime, this directory, Python 3 with numpy only. Budget: one working session; 10 minutes per datapoint including its doubling check.

*End of contract. The theory this tests is deliberately not described here. Whatever you find is the finding.*
