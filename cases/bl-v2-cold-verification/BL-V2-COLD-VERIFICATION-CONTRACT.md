# BL-V2 COLD VERIFICATION CONTRACT
**Release gate for the ball-lens v2 external packet**

Fingerprint: fp-docu-blv2-cold-contract-v1
Version: 1.0 | Issued: 2026-08-03
Firewall notice: this document is intentionally self-contained. The
executing session receives ONLY the accompanying bundle (listed in
section 2) and this contract. It must NOT receive any research ledger,
roadmap, stake record, prior conclusion, or conversation history about
the program these documents come from. If such material appears in
context, halt and report a firewall breach. Your job is to report what
the mathematics and the code actually establish, not to make the papers
pass.

## 1. Mission

Independently verify, adversarially, a two-paper mathematics packet
before its public release. The packet's value depends on surviving
exactly this kind of reading. A FAIL on any item is a successful
execution of this contract.

## 2. Inputs (the complete bundle; nothing else)

- EXACT-INTERFACE-FORMS.md (verification target)
- WINDING-IDENTIFIABILITY.md (verification target)
- BALL-LENS-LEMMA.md (background only: an earlier released note whose
  lemma the first paper assumes; verify its two-line proof as a
  dependency but it is not a primary target)
- interface_forms.py, winding_identifiability.py (the packet's
  verification scripts)
- MANIFEST.json (claim-by-claim map of statements to checks)
- PARAMETERS.md (grid definition and seeds)

## 3. Required deliverables (all of them; format in section 5)

1. THEOREM-BY-THEOREM VERIFICATION STATUS. For every claim in
   MANIFEST.json: VERIFIED (proof read and sound, computation
   reproduced), VERIFIED-COMPUTATIONAL (computation reproduced, proof
   absent by design and correctly labeled), FAILED (with the exact
   defect), or NOT-VERIFIABLE (with what is missing). Check every proof
   line by line, including the arithmetic in the vertex-class tables.
2. REPRODUCTION HASHES AND RAW OUTPUTS. Run both scripts from a clean
   environment. Record: script SHA-256, full stdout, exit codes, and
   any nondeterminism observed across two runs.
3. PROSE-IMPLEMENTATION MISMATCHES. Every place where a paper's claim
   and the script's actual check differ in scope, range, object, or
   strength: list them all, however small. This includes ranges (a
   claim "for every D" checked only at sampled D), objects (a claim
   about one quantity checked via another), and search classes.
4. HIDDEN ASSUMPTIONS. Every assumption a proof uses without stating:
   regularity, connectivity, parity, nonemptiness, genericity, or
   anything else you detect. State where it is used and whether the
   statement survives without it.
5. EXHAUSTIVENESS AUDIT. For every search the papers call complete
   (the faithful-class enumeration, the fold enumeration): verify
   completeness from the code, not from the paper's assertion. For
   every search called existence-only (the witness construction):
   verify the papers do not silently treat it as complete anywhere.
6. COUNTEREXAMPLES TO THE STRONGEST PLAUSIBLE OVERREADING. For each
   paper, state the strongest claim a hasty reader might take away,
   and attempt to refute THAT claim with a concrete counterexample or
   argument. In particular: attempt small counterexamples to the
   winding papers' theorems outside their stated hypotheses (N = 3,
   N = 4, relaxed class, degenerate embeddings) and confirm the papers
   already fence every case you find.

## 4. Guardrails

- One full honest pass; no selective reruns after seeing outcomes.
- Report anomalies verbatim before interpreting them.
- Do not modify the bundle; if a script fails to run, diagnose and
  report without repairing the packet.
- Every verdict must be reproducible from the bundle alone by a third
  party following your report.

## 5. Debrief format

1. Executive verdict: RELEASE-READY, RELEASE-BLOCKED (with the blocking
   list), or RELEASE-READY-WITH-CORRECTIONS (with the exact corrections).
2. The claim-by-claim table (deliverable 1).
3. Reproduction record (deliverable 2).
4. Mismatch list (deliverable 3), each with a suggested one-line fix.
5. Hidden-assumption list (deliverable 4).
6. Exhaustiveness audit (deliverable 5).
7. Overreading attack (deliverable 6).
8. Anomaly log, verbatim.

*End of contract. Whatever you find is the finding.*
