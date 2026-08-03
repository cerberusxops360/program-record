# KT-0019.N-R2 Debrief
Cone-Order Interval Reconstruction Test — executed against `KT-0019N-R2-EXECUTION-CONTRACT.md` v1.0

## 1. Executive result per condition

- **PASS-0 (controls):** PASS. Both M0 controls exact across all tested separations; zero assertion failures.
- **PASS-1 (dimension recovery):** **FAIL.** 6 of 9 configurations show local-slope drift exceeding 0.1 (monotone in all 10 configurations measured); one configuration (`B-n3-facediag`) also breaches `|n_hat-n|<=0.15` outright.
- **PASS-2 (isotropy):** **FAIL-2** for Family B at both n=2 and n=3 (constant spread 59.4% and 61.2%, both far above the 25% FAIL-2 threshold). **MARGINAL** for Family C n=2 (constant spread 15.0%, in the 10-25% band). Slope spread is well within tolerance for all three groups (<=0.034 absolute, vs. 0.1 threshold).
- **PASS-3 (additivity):** PASS. Discrepancy 0.56% (axis) and 0.74% (face-diagonal), both well under 5%.
- **Overall contract verdict: FAIL** (triggered by the PASS-1 breach; Section 6 lists PASS-1 breach as an explicit FAIL condition regardless of PASS-2/PASS-3 status). No HALT occurred, no control deviated. One full honest run; no reruns of the core M1-M4 measurement methodology after seeing outcomes (see Section 6 of this debrief for what *was* rerun, and why).

## 2. M1 / M2 tables

### M1 raw data (N vs D) and per-configuration fits

| Config | n | Direction | D values | N values | s (n_hat) | intercept | const = N/D^s |
|---|---|---|---|---|---|---|---|
| B-n2-axis | 2 | (1,0) | 8,13,21,34,55 | 153,378,946,2415,6216 | 1.9230 | 1.0139 | 2.7562 |
| B-n2-facediag | 2 | (1,1) | 8,13,21,34,55 | 81,196,484,1225,3136 | 1.8984 | 0.4235 | 1.5273 |
| B-n2-irr | 2 | (5,3) | 10,15,25,40,65 | 165,352,936,2337,6072 | 1.9274 | 0.6524 | 1.9201 |
| B-n3-axis | 3 | (1,0,0) | 8,12,18,22,27 | 2601,8125,26011,46575,84700 | 2.8637 | 1.8981 | 6.6731 |
| B-n3-facediag | 3 | (1,1,0) | 8,12,18,22,27 | 1377,4225,13357,23805,43120 | 2.8315 | 1.3266 | 3.7683 |
| B-n3-irr | 3 | (5,3,2) | 10,15,20,25,30 | 2805,8800,20097,38376,65317 | 2.8654 | 1.3324 | 3.7903 |
| C-n2-axis | 2 | (1,0) | 8,13,21,34,55 | 81,196,484,1225,3136 | 1.8984 | 0.4235 | 1.5273 |
| C-n2-facediag | 2 | (1,1) | 8,13,21,34,55 | 81,196,484,1225,3136 | 1.8984 | 0.4235 | 1.5273 |
| C-n2-facediag2\* | 2 | (2,1) | 8,12,20,32,52 | 97,205,541,1345,3485 | 1.9148 | 0.5746 | 1.7765 |
| C-n2-irr | 2 | (5,3) | 10,15,25,40,65 | 145,310,826,2065,5370 | 1.9308 | 0.5159 | 1.6752 |

\*`C-n2-facediag2` = supplementary direction (2,1) added to replace the degenerate `C-n2-facediag` in isotropy analysis; see Anomaly Log (Section 6).

### Residuals (log N - fit, in fit order by increasing D)

| Config | Residuals |
|---|---|
| B-n2-axis | 0.0179, -0.0113, -0.0161, -0.0055, 0.0150 |
| B-n2-facediag | 0.0233, -0.0147, -0.0211, -0.0072, 0.0197 |
| B-n2-irr | 0.0155, -0.0083, -0.0149, -0.0057, 0.0133 |
| B-n3-axis | 0.0107, -0.0114, -0.0089, -0.0010, 0.0106 |
| B-n3-facediag | 0.0131, -0.0139, -0.0109, -0.0013, 0.0130 |
| B-n3-irr | 0.0090, -0.0095, -0.0080, -0.0005, 0.0089 |
| C-n2-axis / C-n2-facediag | 0.0233, -0.0147, -0.0211, -0.0072, 0.0197 |
| C-n2-facediag2 | 0.0183, -0.0098, -0.0175, -0.0067, 0.0157 |
| C-n2-irr | 0.0150, -0.0080, -0.0143, -0.0055, 0.0128 |

Residual pattern is the same U/inverted-shape in every configuration (+, -, -, -, +): this is the signature of the local-slope drift in M2/PASS-1 below, not fit noise — a single power law is a systematically imperfect description of N(D) at these separations.

### Local-slope drift (PASS-1's second clause)

| Config | Local slopes (successive D pairs) | Max drift | Monotone? | Drift > 0.1? |
|---|---|---|---|---|
| B-n2-axis | 1.8629, 1.9128, 1.9451, 1.9657 | 0.1027 | yes | **yes** |
| B-n2-facediag | 1.8201, 1.8849, 1.9272, 1.9544 | 0.1343 | yes | **yes** |
| B-n2-irr | 1.8687, 1.9145, 1.9468, 1.9666 | 0.0980 | yes | no |
| B-n3-axis | 2.8092, 2.8697, 2.9030, 2.9203 | 0.1110 | yes | **yes** |
| B-n3-facediag | 2.7650, 2.8388, 2.8796, 2.9009 | 0.1359 | yes | **yes** |
| B-n3-irr | 2.8198, 2.8706, 2.8989, 2.9169 | 0.0971 | yes | no |
| C-n2-axis / facediag | 1.8201, 1.8849, 1.9272, 1.9544 | 0.1343 | yes | **yes** |
| C-n2-facediag2 | 1.8455, 1.8997, 1.9377, 1.9610 | 0.1155 | yes | **yes** |
| C-n2-irr | 1.8740, 1.9185, 1.9495, 1.9684 | 0.0945 | yes | no |

Every configuration's local slope rises monotonically toward (but never reaches, within the tested range) the nominal dimension n as D grows — a finite-size/lattice-cutoff effect. Only the three irrational-direction configurations stay under the 0.1 drift threshold; all six axis/face-diagonal configurations breach it.

### M2 isotropy (family/dimension groups)

| Group | Directions used | s values | s spread | Constants | Constant spread (max-min)/mean | Verdict |
|---|---|---|---|---|---|---|
| B-n2 | axis, facediag, irr | 1.9230, 1.8984, 1.9274 | 0.0290 | 2.7562, 1.5273, 1.9201 | 59.43% | **FAIL-2** |
| B-n3 | axis, facediag, irr | 2.8637, 2.8315, 2.8654 | 0.0339 | 6.6731, 3.7683, 3.7903 | 61.23% | **FAIL-2** |
| C-n2 | axis, facediag2, irr | 1.8984, 1.9148, 1.9308 | 0.0324 | 1.5273, 1.7765, 1.6752 | 15.01% | MARGINAL |

## 3. M3 additivity (Family B, n=2, D=34, the largest even converged separation)

| Direction | n_hat used | N(x,y) | N(x,z) | N(z,y) | tau(x,y) | tau(x,z) | tau(z,y) | translation check (N(x,z)==N(z,y)) | Discrepancy |
|---|---|---|---|---|---|---|---|---|---|
| axis (1,0), z=(17,0) | 1.922969 | 2415 | 630 | 630 | 57.4401 | 28.5587 | 28.5587 | exact match | **0.562%** |
| face-diagonal (1,1), z=(17,17) | 1.898391 | 1225 | 324 | 324 | 42.3363 | 21.0116 | 21.0116 | exact match | **0.739%** |

Both discrepancies are well under the 5% PASS-3 threshold. All three boxes (x-y, x-z, z-y) independently padded and doubling-converged with no boundary hits. N(x,z)=N(z,y) exactly in both directions, as required by translation invariance of the lattice — reported as an explicit check, not assumed.

## 4. M4 ordering fraction

| Family/dim | D | N(interval) | Mode | Ordering fraction |
|---|---|---|---|---|
| B, n=2 | 8 | 153 | sampled (100 vertices, 4950 pairs) | 0.3038 |
| B, n=2 | 21 | 946 | sampled | 0.2792 |
| B, n=2 | 55 | 6216 | sampled | 0.2586 |
| B, n=3 | 8 | 2601 | sampled | 0.0794 |
| B, n=3 | 10 | 4851 | sampled | 0.0800 |
| B, n=3 | 12 | 8125 | sampled | 0.0533 |
| C, n=2 | 8 | 81 | exact (all 3240 pairs) | 0.6000 |
| C, n=2 | 21 | 484 | sampled | 0.5176 |
| C, n=2 | 55 | 3136 | sampled | 0.5602 |

**Trend:** Family B (both n=2 and n=3) shows ordering fraction *decreasing* with separation (2D: 0.304→0.259; 3D: 0.079→0.053, non-monotone at the middle point but net decreasing). Family C (n=2) is roughly flat within sampling noise (0.60→0.52→0.56, no clear trend, plausibly consistent with a constant). Family B n=2's fraction sits well below Family C n=2's despite both configurations fitting to n_hat≈1.9 in M1 — the two families have visibly different internal ordering density at matched (nominal) dimension. n=3 (Family B) is far sparser than either 2D case, consistent with higher-dimensional intervals having proportionally fewer pairwise-comparable vertices.

Sampling methodology: pairs are formed from all C(k,2) pairs among k=100 vertices drawn uniformly without replacement from I(x,y) (k reduced to |I| when |I|<=100), rather than 5000 independently-drawn pairs directly from the full pair population — the latter would need thousands of distinct BFS sources at these interval sizes, infeasible under the numpy-only / 10-minute-per-datapoint constraints. This is noted here as a methodological deviation from a literal reading of "5000 uniformly sampled pairs," not hidden.

## 5. M5 — literature check (performed only after M0-M4 above were fully computed and written to disk)

Searched (web search, August 2026): ordering fraction, dimension estimator, causal set, interval cardinality, Myrheim, Meyer.

**Myrheim-Meyer estimator.** Myrheim (1978) showed that for a causal set that faithfully embeds (via Poisson sprinkling) into d-dimensional Minkowski spacetime, the *ordering fraction* r = 2R/(n(n-1)) of an order-interval with n elements and R related pairs depends, in the large-n limit, only on d:

  r(d) = 2 * Γ(d+1)Γ(d/2) / (4Γ(3d/2))

giving reference values r(2) = 0.5 exactly and r(3) ≈ 0.2286 (computed here from the closed form). This is the estimator later formalized and used throughout causal set quantum gravity (Meyer, Bombelli, Sorkin, and successors); it is known to degrade in curved spacetime and to have large single-realization fluctuations (requires ensemble averaging).

**Interval/diamond-abundance scaling.** A structurally closer analogue to this contract's M1 method (interval cardinality vs. separation, dimension via log-log slope) is the causal-diamond volume/abundance scaling used in Roy, Sinha & Surya, "The Discrete Geometry of a Small Causal Diamond," Phys. Rev. D 87, 044046 (2013), arXiv:1212.0631 — which extends the flat-spacetime Myrheim-Meyer estimator to curved spacetime using chain-abundance expansions and derives a proper-time/volume-based dimension estimator from interval abundances directly, rather than from the internal ordering density.

**Is this contract's construction the same object?** No — stated plainly, not forced. The Myrheim-Meyer and diamond-abundance estimators are built from a genuine Lorentzian causal order arising from Poisson-sprinkling points into a Minkowski (or curved) manifold: the relation is a light-cone order, and R/N-scaling reference values like r(2)=0.5 are derived under that random-sprinkling, continuum-embedding assumption. This contract's cone relation is built instead from a **positive-definite graph metric difference**, phi(q)=d(x,q)-d(q,y), on a **deterministic, discrete lattice** (hypercubic, king-move, or triangular) with no sprinkling and no Lorentzian structure. Both constructions produce "an order relation with an interval, an interval cardinality, and an ordering fraction," and both show ordering fraction decreasing with nominal dimension — but that qualitative similarity is a generic feature of many interval-based partial orders on growing metric neighborhoods, not evidence of a shared underlying geometry. Numerically: this contract's Family C (n=2) ordering fractions (0.52-0.60) sit near Myrheim-Meyer's r(2)=0.5, while Family B n=2 (0.26-0.30) and Family B n=3 (0.05-0.08) sit well below the corresponding r(2)/r(3) references — a mixed, inconclusive pattern that does not support treating these lattice constructions as causal-set analogues.

Sources:
- [Causal Set Approach to Quantum Gravity](https://www.emergentmind.com/topics/causal-set-approach-to-quantum-gravity)
- [Simple indicators for Lorentzian causets](https://arxiv.org/pdf/1407.1649)
- [The Discrete Geometry of a Small Causal Diamond (arXiv:1212.0631)](https://arxiv.org/abs/1212.0631)
- [Dimensionally Restricted Causal Set Quantum Gravity](https://arxiv.org/pdf/1908.11647)
- [Dimension and Dimensional Reduction in Quantum Gravity](https://arxiv.org/pdf/1705.05417)

## 6. Anomaly log (verbatim, in the order encountered)

1. **M0(b) false deviation from a padding bug (self-caught and fixed before recording any result as final).** First M0 pass used a fixed small perpendicular padding (PAD=6) for the admissible-chain longest-path computation. Family B (king-move) admissible zigzag chains can wander perpendicular to the axis — unlike Family A, where phi is provably independent of the perpendicular coordinate for an axis-aligned pair (derivable directly from the Manhattan-distance definition of phi when x and y share all but one coordinate). At D=13 this produced longest=25 instead of the true 2d=26, which would have been a false HALT under Section 5. Root cause identified as box truncation (perpendicular padding too small relative to admissible-chain wander), not a genuine control deviation. Fixed by applying the same padding-doubling convergence discipline Section 3 mandates for N(x,y) to the longest-admissible-chain computation as well, with padding scaled to D from the start. Rerun: all M0(a)/M0(b) controls exact across all separations, zero assertion failures. No contract text was altered; the fix was to my box-construction code, made before any result was reported as final.
2. **M1 feasibility correction (Family B, n=3): planned D up to 40 exceeded the 10-minute-per-datapoint budget.** Original plan used the same D range (up to 40, matching n=2) for all Family B n=3 directions. Mid-run, D=27 (axis direction) measured at 369.8s (later re-verified at 358.8s on rerun) — within budget but with the empirical D=18->27 scaling (31.6s->369.8s) making D=40 very likely to run 30-50+ minutes. Killed the run before attempting D=40 (Section 3 explicitly permits capping at "the largest feasible under a 10-minute-per-datapoint budget"). Directly measured face-diagonal at D=27 (405.1s, also within budget) and D=18 (48.9s) to confirm the scaling before finalizing. Capped axis/face-diagonal n=3 separations at D<=27 (5 points: 8,12,18,22,27); the irrational direction (5,3,2) measured cheaper (D=30 at 25.1s) and was kept at a comparable range (D<=30) for cross-direction comparability rather than pushed independently higher. This is a feasibility cap, explicitly anticipated by Section 3's own wording, not a selective rerun of a completed measurement.
3. **Family C: (1,0) and (1,1) directions are provably identical, not independent.** `C-n2-axis` and `C-n2-facediag` produced byte-identical N(x,y) sequences across all 5 separations (81, 196, 484, 1225, 3136). Verified this is a genuine graph automorphism, not a bug: M(a,b)=(a, a-b) is unimodular (det=-1), maps the triangular-lattice offset set {(±1,0),(0,±1),(±1,±1)} onto itself exactly, and sends (1,0) to (1,1). Empirically confirmed the map preserves BFS graph distance over 2000 random point-pairs (all matched). This reflects the triangular lattice's genuine 6-fold bond symmetry: all six primitive nearest-neighbor directions are crystallographically equivalent, so "axis" and "the (1,1) diagonal" are the same direction under the lattice's own symmetry group, not two independent samples. Both results are kept in the record (Section 2 table). A supplementary direction, (2,1) (graph distance 2 from the origin — not a primitive bond, and not reachable from (1,0) by any automorphism of this offset set, since automorphisms only permute the six unit-distance primitive vectors), was added as `C-n2-facediag2` and substituted into the M2 isotropy triad in its place so the isotropy test has three genuinely independent directions. This is a resolution of a genuine ambiguity in the contract's undefined term "face-diagonal" for a lattice family that has no literal faces — not a modification of the contract text, and not chosen after seeing whether it would help or hurt any pass condition (the degenerate (1,1) result was already fully known and recorded before this substitution was made).
4. **M4 crash on small intervals (implementation bug, fixed before any M4 result was finalized).** `ordering_fraction_for_box`'s branch selection compared *total possible pairs* (Ntot*(Ntot-1)/2) against the 3000-pair exact-vs-sample threshold, but did not guard against Ntot itself being smaller than the K_SAMPLE=100 sampling target — at Family C, D=8 (N=81 interval vertices), total pairs = 3240 > 3000 routed to the sampled branch, which then tried to draw 100 vertices without replacement from a population of 81 and crashed. Fixed by also treating Ntot<=K_SAMPLE as an exact case. No results were computed incorrectly under the old code; it crashed rather than silently producing wrong numbers.
5. **Every M1 configuration's local slope drifts monotonically upward with separation, exceeding the 0.1 PASS-1 threshold in 6 of 9 official configurations.** This is the substantive finding driving the overall FAIL and is reported here as data, with interpretation deferred to Section 7.

## 7. Interpretation

*(Interpretation only — all raw findings are reported as data above and in the linked result JSON files.)*

The recovered dimension (mean fitted slope s over the tested range) is close to the true dimension in every configuration — within 0.077-0.169 absolute, i.e. the power law N ~ D^s is approximately right. The contract's PASS-1 condition is nonetheless failed for most configurations, and for a specific, structural reason visible directly in the residual and local-slope tables (Section 2): the local slope rises monotonically toward n as D grows and has not converged within the tested range (D up to 27-65 depending on configuration). This is the classic signature of a *finite lattice-cutoff / small-separation correction* to the leading power law — N(D) behaves like D^n(1 - c/D + ...) rather than a pure D^n, so a single global log-log fit systematically underestimates s at small D and the local slope creeps upward. The three irrational-slope-direction configurations are the only ones that stay under the drift threshold, plausibly because their D values are shifted to somewhat larger absolute separations by construction (D=5j scaling) even at the same rank-index in the separation list, giving the correction term less room to show up — this is an observation about *this specific data*, not a claim I have independently verified by, e.g., refitting with a correction term (out of scope for a one-run contract).

The isotropy failure (PASS-2, Family B both dimensions) is a different and, on the evidence here, a *real geometric* effect rather than a fit artifact: the slope spread is small (well within tolerance) in all three groups, but the amplitude/constant spread is large specifically for the king-move family (59-61%) and much smaller for the triangular family (15%, marginal). King-move (Chebyshev) balls are exact squares/cubes aligned with the axes — a strongly anisotropic shape — while the triangular lattice has genuine 6-fold rotational symmetry among its primitive bonds (see Anomaly 3). It is a coherent, physically sensible finding that a lattice with less intrinsic rotational symmetry produces a more anisotropic interval-cardinality prefactor even when the scaling exponent (dimension) is recovered isotropically.

M3's additivity result (both directions under 1% discrepancy, PASS-3 satisfied cleanly) indicates that whatever is driving the PASS-1/PASS-2 failures, it is not a breakdown of the basic tau-additivity relation along a straight segment — that composition law holds to high precision even in a regime (Family B, n=2) where the isotropy test fails outright. This decouples the two failure modes: additivity along a single direction is robust; comparison *across* directions is where the construction's anisotropy shows up.

## 8. Environment

- **Host:** oracle-prime, directory `/opt/tb-exec/kt0019n-run2` (fresh git repository, initialized at the start of this run).
- **Runtime:** Python 3.12.3, numpy 2.4.4 only (stdlib `itertools`, `collections.deque` used for the independent reference-BFS validator in `tests/`, not in the measurement path). Linux 6.8.0-134-generic x86_64.
- **Commands (in order):** `git init`; `python3 tests/test_lattice.py`; `python3 tests/test_coneorder.py`; `python3 scripts/run_m0.py`; `python3 scripts/run_m1.py` (run twice — killed and resumed once, see Anomaly 2); `python3 scripts/run_m2.py` (run twice, see Anomaly 3); `python3 scripts/run_m3.py`; `python3 scripts/run_m4.py` (run twice, see Anomaly 4).
- **Runtimes (measured, summed from recorded per-datapoint timings):** M0 = 153.8s total (A n=2: 2.1s, A n=3: 151.0s, B n=2 axis: 0.7s). M1 = 1221.9s total across all 10 configurations (dominated by Family B n=3: axis 549.6s, facediag 625.3s, irr 39.2s; all Family A / n=2 configurations combined: well under 10s). M3 negligible (<1s, reused fast Family B n=2 boxes). M4: B-n2 72.4s, B-n3 309.1s, C-n2 75.4s. Total measurement wall-clock across all phases: 153.8+1221.9+456.9 ≈ 1833s ≈ 30.5 minutes, well inside the "one working session" budget; every individual datapoint stayed under the 10-minute-per-datapoint budget (largest single datapoint: 405.1s [directly-measured recheck of M1 B-n3-facediag D=27], 404.9s in the final saved run).
- **Achieved separation ranges (honestly, without extrapolation):** Family A (control): D up to 89 (n=2), 40 (n=3). Family B n=2: D up to 55 (axis/facediag), 65 (irrational, via j=13 primitive steps). Family B n=3: D up to 27 (axis/facediag, feasibility-capped, see Anomaly 2), 30 (irrational). Family C n=2: D up to 55 (axis/facediag), 65 (irrational), 52 (supplementary facediag2 direction).
- **Commit hash:** this debrief is committed together with all code and raw result JSON in the same repository; see `git log` in this directory for the final commit hash (this file is part of that commit, so it cannot self-reference its own hash — the commit immediately prior, `1057f28`, contains all M0-M4 raw data referenced throughout this debrief).
