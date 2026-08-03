# Provenance

The manifest in this directory fixes the release commit of this repository;
the accompanying .ots file is its OpenTimestamps proof, anchored in the
Bitcoin blockchain.

| Manifest | Fixes commit | Release |
|---|---|---|
| PROGRAM-RECORD-PROVENANCE-2026-08-03.txt | 6cf074a | first release |

Verify it yourself:

```
pip install opentimestamps-client
ots verify PROGRAM-RECORD-PROVENANCE-2026-08-03.txt.ots
```

This proves the manifest, and therefore the commit it names and every byte of
the repository at that commit, existed no later than the attesting Bitcoin
block. It is independent of GitHub and of the author.

Attestation is pending for a few hours after stamping, then completes. Run
`ots upgrade` on the .ots file to fetch the completed proof.

Manifest files are never edited after stamping, since editing one would break
its own proof. Attestation details are recorded in this file instead.

## Why a governance record is timestamped

The claim this repository makes is that certain documents were written before
certain results existed. Scoring criteria filed in advance are only evidence
if the filing date is not something you have to take on faith.

A timestamp does not prove a document was written when it says it was. It
proves the document existed no later than the anchoring block, which bounds
backdating from one side only. Combined with the repository's commit history
it is a real constraint, and it is offered as such rather than as proof of
authorship or of good faith.
