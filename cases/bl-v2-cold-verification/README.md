# Case: pre-release adversarial verification

Before the mathematics release went public, the papers and the verification
code were handed to an isolated session with no access to my working context
and a written contract instructing it to attack the claims rather than
confirm them.

## What happened

The reviewer verified every theorem line by line, reproduced both
verification scripts bit-identically across two runs, and ran an overreading
attack looking for claims stated more broadly than their evidence supports.

It found a real error. One theorem described a geometric region incorrectly.
Every formula, count, and conclusion in the theorem was right, and the proof
was valid, but the region was described as a square when it is a
parallelogram. It had survived my own review because I had been reasoning in
a coordinate system I never stated I was using, which is the kind of error a
reviewer who shares your context cannot see.

It also found three smaller mismatches, including a script that checked six
values of a parameter where the paper claimed the full range, and two
unstated hypotheses.

Verdict: release-ready with corrections.

## What was done with it

Every discrepancy was fixed, including the ones that were only about wording,
and the corrections are recorded in the papers themselves rather than applied
silently. The script was changed to check the range the paper claims. The
debrief is published unedited, here and in the companion repository, with the
section where it caught me intact.

## Why it is published

A claim to have been reviewed is worth nothing without the review. Publishing
the contract alongside the debrief also lets you check whether the reviewer
was actually pointed at the hard parts or was set up to succeed, which is the
usual way an adversarial review gets quietly defanged.

## Files

| Document | What it is |
|---|---|
| `BL-V2-COLD-VERIFICATION-CONTRACT.md` | The instructions the reviewer was given |
| `DEBRIEF-blv2-cold.md` | Its report, verbatim and unedited |

## A limitation worth stating

The reviewer was a language model, as was the session that produced the work
under review. Two systems from the same model family can share a blind spot,
which means this control is weaker than it looks against errors that both
would find natural. A second pass under a different model family is planned
for exactly that reason, and independent human review has not yet happened at
all.

The corrected papers are published at
https://github.com/cerberusxops360/ball-lens.
