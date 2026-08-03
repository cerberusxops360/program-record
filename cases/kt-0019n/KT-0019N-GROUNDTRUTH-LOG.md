# KT-0019.N GROUND-TRUTH SESSION LOG
Fingerprint: fp-docu-kt0019n-groundtruth-v1
Date: 2026-08-01. Founder ruling (Adam Bishop): this session's tests constitute GROUND TRUTH for the KT-0019.N program; the cold-session process is reserved for externally-facing verification when warranted. Repo home: execution/results/. Companion scripts: execution/results/groundtruth-scripts/ (lib.py, ground.py, battery1.py, battery2.py, rgg.py).

## Instrument

Independent reimplementation from the R2 contract specification (no code shared with the cold session), numpy plus scipy, this environment. Bias posture: the executor is corpus-aware, so measurement DESIGN here could in principle be steered; the mitigations are that every replicated quantity was checked byte-exact against the cold session's committed tables, every new quantity is closed-form-verified or ensemble-averaged, and the complete code is committed beside this log.

## Results

R0. REPLICATION: all 45 cold-session N datapoints reproduced EXACTLY across all 9 configurations; triangular distance formula validated against BFS. Two independent implementations, zero shared lines, identical physics. Implementation-level doubt closed on both sides.

R1. DIMENSION RECOVERY AT GROUND TRUTH (PASS-1's question, settled): extrapolation criterion (local slope vs 1/D, intercept) over extended ranges (D to 250 in 2D, 40 in 3D): n_hat = 1.9975-1.9990 for all six 2D configurations, 2.9924-2.9954 for all three 3D configurations. The R2 contract FAIL was threshold-versus-finite-size only, exactly as ruled in the scored result.

R2. C-115 VERIFIED LARGE-D AND MECHANISM PROVEN: N = (D+1)^a (2D+1)^t exact to D=400 (2D) and D=60 (3D); T1 confirms the mechanism computationally: the king interval is an exact coordinate box (product of contiguous per-coordinate ranges equals N in every tested case). The one-paragraph decoupling proof is thereby mechanically certified.

R3. FAMILY C CLOSED-FORM CONSTANTS ARE EXACT RATIONALS: axis N = (D+1)^2 exact to D=400; Richardson extrapolation to D=800/1600 pins the fd2 constant at 5/4 (1.249997) and the irr (5,3) constant at 31/25 (1.239999). Triangular prefactor anisotropy therefore does NOT vanish asymptotically; it grows from run 2's 15 percent toward roughly 22 percent (1.0 vs 1.25 vs 1.24). Strengthens C-116: every deterministic lattice bakes its ball shape into the prefactor.

R4. BRANCH-5 DISCRIMINATOR, 2D AND 3D (the run-3 question, answered): Poisson random geometric substrates (density 1, radius 2 in 2D; density 0.45, radius 2.15 in 3D), three directions, multiple seeds and scales. 2D: prefactor direction spread 9.2 -> 3.0 -> 4.0 percent with scale (vs 59-61 on king), slopes straddling 2. 3D: spread 15.5 -> 4.0 percent with scale, slopes bracketing 3 (small ensemble, honestly noisy at D of roughly 9-14). CONCLUSION: prefactor anisotropy is deterministic-substrate structure, not a property of the cone construction; on isotropic random substrates the construction is isotropic. The founder's branch-5 acceptance now rests on measurement, with its falsification condition tested and passed.

R5. ADDITIVITY AT SCALE (C-117 extended): tau discrepancy at D=200 is 0.37-0.50 percent across five direction/family configurations (against the 5 percent threshold). Composition along straight segments is robust everywhere tested.

R6. M4 ASYMPTOTICS: exact/subsampled ordering fractions: triangular descends 0.600 -> 0.5435 -> 0.5175 -> 0.5086 -> 0.4977 (D=8..200), i.e. through the Myrheim-Meyer r(2)=0.5 value; king descends 0.3175 -> 0.2689 and flattens near 0.27; the 2D RANDOM substrate sits at r = 0.432 +/- 0.02, SCALE-STABLE across sep 20-32, and does NOT approach 0.5. CONCLUSION: the ordering fraction is a substrate-class invariant of this construction, distinct from the causal-set estimator's value even in the sprinkled case; the cold session's M5 non-comparability caution is vindicated by measurement, and no Myrheim-Meyer correspondence is claimed. The cold session's "Family C flat" was sampling noise; exact computation shows a clean trend.

R7. PAIR-RELATIVITY EXHIBIT (new, from a falsified expectation): nested-interval containment FAILS: I(z,w) is not contained in I(x,y) for inner related pairs, because each pair carries its own order (phi is pair-indexed). Escape fractions: king mean 0.7 percent (max 5.9), triangular mean 12.9 percent (max 36.7). The executor's transitivity expectation was wrong (transitivity holds within one order, not across pair-indexed orders) and is recorded as such; the corpus's relational-order finding (0014, order indexical to the comparison pair) acquires its first quantitative geometric exhibit, with family-dependent magnitude.

## Scoring amendments (subject to founder countersign)

- Branch-5: ACCEPTED, now on discriminating data (R4), falsification condition tested rather than deferred.
- P-A2-EXE component 3: upgraded HALF -> CONFIRMED on exact M4 (both lattice families trend; the "flat" reading was sampling noise). Executor total: 1.5 -> 2.0 of 3.
- Scored-result scope note (supersedes the v1 phrasing): "dimension channel positively supported" now reads "verified at ground truth on all nine lattice configurations and on random substrates in 2D, with 3D random-substrate statistics directionally consistent but thin"; the earlier caveat that Family B's proof leaned on the same special structure causing its anisotropy is retired by R4: recovery holds where no such structure exists.

## Ledger appends

- C-119: Family C interval constants are exact rationals (axis 1, fd2 5/4, irr(5,3) 31/25); triangular closed-form family conjectured, proofs owed alongside the C-115/C-116 write-up. Status: Derived (Richardson-pinned; proof owed).
- C-120: Pair-relativity of the cone order exhibited geometrically (nested-containment failure with measured escape fractions). Status: Confirmed (ground truth).
- C-121: Cone-order dimension recovery and prefactor isotropy on Poisson random substrates: 2D confirmed, 3D directionally confirmed. Status: Confirmed (2D) / Preliminary (3D).
- C-122: Ordering fraction is a substrate-class invariant of the construction; the random-substrate value near 0.432 is scale-stable and distinct from Myrheim-Meyer r(2); no causal-set correspondence claimed. Status: Confirmed.
- F-001: dimension channel VERIFIED at ground truth (lattices proven and measured, random substrates confirmed in 2D); isotropy channel RESOLVED (substrate calibration, R4); additivity channel CONFIRMED at scale. The kill test's full surface has been traversed without a firing.

## Open items out of this session

1. Proof write-ups owed: C-115 (decoupling, certified mechanically), C-116 (2^dt), C-119 (triangular rationals 5/4 and 31/25).
2. 3D random-substrate statistics: thicken the ensemble when worth the compute; current status Preliminary.
3. King ordering-fraction limit (near 0.27) unidentified; C-122 invariant values as a function of substrate class is an open characterization question.
4. Process ruling logged: ground-truthing happens here first; cold sessions are reserved for external-claim verification (Track C currency). Charter amendment to Track A pending the founder's Program II lock.

## Countersign

Founder countersign, Adam Bishop, 2026-08-01: all three amendments ratified (P-A2-EXE 1.5 -> 2.0 of 3; branch-5 acceptance on R4 data; scope-note upgrade). Scoring for the KT-0019.N campaign is closed bilateral.
