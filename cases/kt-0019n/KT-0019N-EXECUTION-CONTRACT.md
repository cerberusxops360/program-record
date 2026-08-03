# KT-0019.N EXECUTION CONTRACT
**Longest-Chain Coefficient and Reconstruction Round-Trip Test**

Fingerprint: fp-docu-kt0019n-contract-v1
Version: 1.0
Issued: 2026-08-01
Classification: Execution phase, Track 1 (Simulation)
Firewall notice: This document is intentionally self-contained. The executing session must NOT be given any other document from the Foundation corpus, any prior conversation, or any summary of the theory this test belongs to. If such material appears in context, halt and report a firewall breach. The reason: this test exists to falsify a derivation, and an implementer who has seen the derivation can unconsciously rationalize toward it. You implement only what is written here.

---

## 1. Mission

Implement a discrete substrate model, extract a dimensionless coefficient from maximal-chain statistics, and verify a round-trip consistency requirement. Pass and fail conditions are declared in Section 6 before any code is written. Your job is to report what the numbers say, not to make the test pass.

## 2. Definitions (complete; use nothing outside this section)

**Substrate.** An undirected, connected, locally finite graph G = (V, E). Vertices are called configurations. The graph metric d(a, b) is the minimum number of edges on a path from a to b.

**Comparison pair.** An ordered pair of distinct vertices (x, y).

**Potential.** For a comparison pair (x, y), define phi(q) = d(x, q) - d(q, y) for every vertex q.

**Admissible chain.** A path q_0 = x, q_1, ..., q_m = y along edges such that phi(q_{i+1}) > phi(q_i) at every step (strict increase). The set of admissible chains for (x, y) is written R(x, y).

**Hop types.** Along an admissible chain, a hop is TYPE-2 if phi increases by exactly 2 (d(x, .) rose by 1 AND d(., y) fell by 1) and TYPE-1 if phi increases by exactly 1. No other increments can occur on an admissible hop; verify this as a runtime assertion.

**Chain length.** The number of hops m. Structural facts you must verify as assertions, not assume: every admissible chain satisfies d(x, y) <= m <= 2 d(x, y), and 2 n2 + n1 = 2 d(x, y) where n2, n1 count hop types.

**Maximal chain count.** L(x, y) = the maximum of m over R(x, y). Computing L exactly is required; note that because phi strictly increases along admissible chains, the admissible structure is a DAG layered by phi, and longest paths in a DAG are computable in linear time in its size.

**Coefficient.** For a substrate family at growing separation, c_hat(x, y) = L(x, y) / d(x, y). The quantity under study is the large-separation limit of c_hat.

## 3. Substrate families

Implement all three. Family A is a control expected to be degenerate; do not skip it.

- **Family A (control): hypercubic lattice Z^n**, n = 2 and 3, nearest-neighbor edges only. This graph is bipartite; the contract predicts every admissible chain is a geodesic and c_hat = 1 exactly. Confirming this validates the implementation.
- **Family B: Z^n with diagonals**, n = 2 and 3. Edges: nearest neighbors plus all diagonal neighbors (king-move adjacency). Non-bipartite.
- **Family C: triangular lattice**, n = 2. Non-bipartite.

Sizes: finite boxes large enough that boundary effects do not reach the chain ensemble; verify by doubling the box and checking L(x, y) is unchanged for the same embedded pair. Separations: d(x, y) from 8 up to the largest feasible under a 10-minute-per-datapoint budget, at minimum five distinct separations per family, geometrically spaced.

## 4. Measurements

**M1: Coefficient extraction.** For each family and dimension, compute c_hat across separations and fit the large-separation limit c_n with an uncertainty estimate (report the fit form used; a + b/d is the default). Report per-family, per-dimension tables.

**M2: Direction dependence.** For Families B and C, repeat M1 with pair axes along at least three inequivalent lattice directions (axis, face diagonal, and one irrational-slope approximant such as displacement (5, 3) or (5, 3, 2)). Report the spread of c_n across directions as max minus min over the mean.

**M3: Round-trip idempotence.** For a fixed pair (x, y) in Family B, n = 2:
1. Compute tau_hat(x, y) = L(x, y) / c_n using the fitted c_n from M1.
2. Select an intermediate vertex z on some maximal chain, roughly midway by phi.
3. Verify additivity: |L(x, z)/c_n + L(z, y)/c_n - tau_hat(x, y)| divided by tau_hat(x, y) must be small (tolerance in Section 6).
4. Verify order recovery: for 200 randomly sampled vertex pairs (a, b) inside the region between x and y, the relation "R(a, b) is nonempty" must agree with the relation "phi_{x,y}(b) - phi_{x,y}(a) >= d(a, b)" in at least the fraction stated in Section 6. Record every disagreement verbatim with coordinates.

**M4 (literature check, separate step).** After M1 through M3 are complete and written up, and only then, search the published literature on longest chains in Poisson sprinklings of Minkowski space (keywords: longest chain, causal set, Poisson sprinkling, box space constant) and report the known bounds for the analogous constant in 1+1 and 2+1 dimensions. State plainly whether the lattice c_n values are or are not comparable objects to the sprinkling constant, and do not force a comparison if the objects differ. This ordering prevents the known values from anchoring the measurement.

## 5. Guardrails and hard stops

- HALT and report if any runtime assertion in Section 2 fails even once. That is a finding, not a bug to code around.
- HALT and report if Family A yields anything other than c_hat = 1 exactly.
- No stochastic substrates, no approximate longest-path heuristics, no pruning of R(x, y). Exact computation only; reduce problem size before reducing rigor.
- Report anomalies verbatim before interpreting them. Interpretation goes in a clearly separated section of the debrief.
- Do not modify this contract. If the contract is ambiguous or infeasible at any point, stop and ask rather than choosing silently.
- All work in a fresh directory; commit code and raw outputs; no writes outside it.

## 6. Pass and fail conditions (declared in advance)

- **PASS-1 (existence):** for Families B and C, c_n converges (fit residuals small, monotone trend in separation) to a value strictly greater than 1 and at most 2.
- **PASS-2 (isotropy):** M2 direction spread of c_n at most 5 percent. Spread between 5 and 15 percent: MARGINAL, report as such. Above 15 percent: FAIL-2.
- **PASS-3 (additivity):** M3 step 3 discrepancy at most 3 percent.
- **PASS-4 (order recovery):** M3 step 4 agreement at least 99 percent.
- **FAIL on any assertion breach, Family A anomaly, non-convergence of c_hat, or breach of PASS-3/PASS-4 thresholds.**
- A FAIL is a successful execution of this contract. Do not soften it, rerun it selectively, or search for parameter regions that pass. One full honest run, then the debrief.

## 7. Debrief format (required)

1. Executive result: PASS / MARGINAL / FAIL per condition, one line each.
2. Tables: c_hat by family, dimension, separation, direction; fitted c_n with uncertainties.
3. M3 results with every disagreement listed.
4. M4 literature summary with citations, kept separate.
5. Anomaly log, verbatim.
6. Interpretation, clearly labeled as interpretation.
7. Environment: exact commands, runtimes, commit hash.

## 8. Environment

Target: oracle-prime, fresh directory under /opt/, Python 3 with numpy only (no graph libraries; the layered-DAG longest path is short to write and must be auditable). Budget: one working session. If the compute budget forces smaller separations than Section 3 asks, report the achieved range honestly rather than extrapolating.

*End of contract. The theory this tests is deliberately not described here. Whatever you find is the finding.*
