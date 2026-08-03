# program-record

**The governance record of an ongoing research program, published so the method can be audited instead of asserted.**

Author: **Adam Bishop** (ORCID: 0009-0000-4569-3726)
Text: CC BY 4.0
Companion repository (the mathematics): https://github.com/cerberusxops360/ball-lens

## Read this before the evidence

This repository contains records of my own work failing.

A test I designed was declared void after it executed flawlessly. Predictions
I filed in advance were scored against me. A claim I had already recorded was
narrowed of record after review showed it was broader than its evidence. An
external reviewer found a geometric error in a theorem I had checked myself.

None of that is here by accident or by leak. It is here because the program
that produced it keeps append-only records by design, and because a
methodology claim that cannot be checked is not a methodology claim, it is an
advertisement.

Most research programs fail the same way, and it is not by arithmetic error.
They fail because an assumption enters quietly, nobody writes it down, and
later a result that was true of a narrow case is treated as though it were
true generally. Nobody lies. The claim drifts, and no part of the system is
watching the boundary. Everything in this repository is machinery built to
watch that boundary, plus the record of the machinery catching its author.

If you want to quote from this, the honest quote is that the record exists.

## What is in here

### The charter

`charter/` holds the research charter and its lock. The charter states what
the program may not assume, which is the constraint the rest of the machinery
enforces.

### Case: KT-0019.N, a test declared void

`cases/kt-0019n/` is a complete cycle, from contract to closure, of a test
that was thrown away.

Reading order:

1. `KT-0019N-EXECUTION-CONTRACT.md`, the test as specified.
2. `KT-0019N-SCORING-SHEET.md`, the scoring criteria, filed before any
   result existed.
3. `DEBRIEF-run1.md`, the executing session's raw report.
4. `KT-0019N-RUN1-SCORED-RESULT.md`, the run scored as valid.
5. `KT-0019N-RUN1-SCORED-RESULT-v1_1.md`, **the void ruling.** The contract
   specified the wrong measurement. Execution was mechanically flawless and
   honestly reported. The test is void anyway, the validation credit is
   struck, and the failure is charged to the author of the contract, who is
   me. This document is the reason the repository exists.
6. `KT-0019N-R2-EXECUTION-CONTRACT.md`, the successor written to earn the
   same objectives again.
7. `KT-0019N-R2-SCORING-SHEET.md`, criteria again filed in advance.
8. `DEBRIEF-run2.md`, the second executing session's raw report.
9. `KT-0019N-R2-SCORED-RESULT.md`, the valid run, scored.
10. `KT-0019N-GROUNDTRUTH-LOG.md`, the independent verification and
    countersign that closed the cycle.
11. `LESSONS-run2.md`, what the cycle changed.

The rule that voided run 1 became standing law afterward: a test is valid
only if it was both written correctly and executed correctly, so a defective
contract voids a test regardless of how well it ran, and its data is
discarded rather than salvaged.

### Case: pre-release adversarial verification

`cases/bl-v2-cold-verification/` holds the contract and the verbatim debrief
of the review that gated the mathematics release. The reviewing session had
no access to my working context and was instructed to attack rather than
confirm. It found an error. The error is corrected in the published papers
with the correction left in the record, and the debrief is published here and
in the companion repository unedited.

## The publication rule

A governance record becomes publishable when the work it governs is
published. See `PUBLICATION-RULE.md` for what that means and what it
currently excludes.

This is why the repository is partial and will grow. It is not a curated
highlight reel; it is everything that has cleared the rule.

## A note on internal references

These documents were written for internal use and were not rewritten for
publication, because rewriting them would defeat the purpose. They therefore
cite internal identifiers: claim numbers of the form C-nnn, question and
falsifier numbers of the form Q-nn, F-nnn and RT-nn, and numbered theorems
and propositions from a corpus that is not yet public.

Those are references, not statements. Where a document states a mathematical
result in full rather than citing one, it is here because it belongs to the
record of the decision, and its appearance here is a first publication with a
timestamp attached, not a summary of something published elsewhere. The
underlying corpus publishes as it reaches release quality, at which point the
governance records that reference it become publishable under the rule above.

A smaller note in the same spirit. This program's writing standards forbid
some punctuation and phrasing in authored prose, and the documents I wrote
here comply. The verification debriefs do not, because they were written by
other sessions and normalizing them to my house style would mean editing
documents whose entire value is that they are unedited. A style gate that
rewrites your evidence is not a style gate worth having.

## Auditing this

`AUDIT.md` states what to check and how to report a discrepancy. The
invitation is specific: do not audit whether the rules are good rules, audit
whether I followed them. Discrepancies will be recorded here with credit,
whether or not they are flattering.

## Provenance

`provenance/` holds an OpenTimestamps proof anchoring the release commit in
the Bitcoin blockchain, verifiable independently of GitHub and of me.
