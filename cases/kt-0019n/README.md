# Case KT-0019.N: a test declared void

This is a complete test cycle, from contract to closure, in which the test
was thrown away after it had already run and produced results.

## What happened

A test was written to attack the program's primary falsifier: whether
geometric structure can be reconstructed from order plus counting alone. The
contract specified the measurement, the scoring sheet fixed the pass and fail
criteria, and both were filed before any computation existed. An isolated
session executed the test and reported back.

The execution was mechanically flawless and honestly reported. The results
were scored, and the scoring credited the run with the program's first
numerical confirmation of one of its own theorems.

Then review found that the contract had specified the wrong object. It
measured a raw path length where the theory's own locked result places that
quantity outside the region the benchmark applies to. The test could not have
tested what it was written to test, no matter how well it ran.

Run 1 was declared **void**. The validation credit was struck, including the
confirmation that had already been recorded. The failure was classified as an
authoring failure and charged to the author of the contract. A successor
contract was written, the objectives transferred to it to be earned again,
and the second run closed the cycle with independent verification.

## Why it is published

Two reasons.

A test that executes perfectly and is discarded anyway is the clearest
possible demonstration that the rule is real. Rules that only bind when they
are cheap are not rules.

And the decision is genuinely attackable. Two findings were carved out of the
void run as surviving on their own independent proofs. That carve-out was
made by the person it benefited. `../../AUDIT.md` names it as the single most
attackable decision in this repository, and that is not false modesty; it is
where I would look first.

## The rule this produced

> A test is valid only if it was both written and executed properly. A
> defective contract voids the test for its target regardless of execution
> quality. Authoring failures are recorded. Data from a void test is omitted.
> Findings exit a void test only via independent derivation, cited to the
> derivation alone. Absorbed objectives transfer to the successor contract to
> be re-earned.

It entered the program's standing governance immediately afterward and has
bound every test since.

## Reading order

| Order | Document | What it is |
|---|---|---|
| 1 | `KT-0019N-EXECUTION-CONTRACT.md` | The test as specified |
| 2 | `KT-0019N-SCORING-SHEET.md` | Criteria, filed before results existed |
| 3 | `DEBRIEF-run1.md` | Executing session's raw report |
| 4 | `KT-0019N-RUN1-SCORED-RESULT.md` | The run scored as valid |
| 5 | `KT-0019N-RUN1-SCORED-RESULT-v1_1.md` | **The void ruling** |
| 6 | `KT-0019N-R2-EXECUTION-CONTRACT.md` | Successor contract |
| 7 | `KT-0019N-R2-SCORING-SHEET.md` | Criteria, again filed in advance |
| 8 | `DEBRIEF-run2.md` | Second session's raw report |
| 9 | `KT-0019N-R2-SCORED-RESULT.md` | The valid run, scored |
| 10 | `KT-0019N-GROUNDTRUTH-LOG.md` | Independent verification and countersign |
| 11 | `LESSONS-run2.md` | What the cycle changed |

Documents 4 and 5 are the pair to read together. Document 4 was not edited
when document 5 superseded it, which is the append-only discipline the
program claims and which you can check directly by comparing them.

## Provenance

Every document is byte-identical to the internal record. Nothing was
rewritten for publication, which is why they read as internal documents and
cite identifiers from a corpus that is not yet public. See the note on
internal references in the top-level README.

The mathematics this cycle was testing is published in the companion
repository at https://github.com/cerberusxops360/ball-lens, which is what
made this case publishable under the publication rule.
