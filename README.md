# PURE — registry snapshots

Signed, self-contained snapshots of the **PURE** authenticity registry.

PURE certifies the authorship of books, journalism and cultural works. A
certificate's URL gets printed inside a physical book, so it has to outlive the
company that issued it. This repository is how.

Each snapshot contains every certificate PURE has ever issued, the complete
hash-chained event ledger, the key directory and the Bitcoin timestamps, signed
with the registry's Ed25519 key. Given one snapshot and the public key below,
**any certificate can be verified with no server, no API and no code from PURE.**

## Verify a certificate

```bash
pip install cryptography
python3 verify-snapshot.py snapshots/pure-registry-snapshot-YYYY-MM.json \
    --pubkey "XoijtNntB92TxwafXtx3q+0smWz+t5YGQIrGDg90l5c=" \
    --cert PS-XXXXXXXX
```

`verify-snapshot.py` is **committed in this repository**, not linked. A link into
PURE's own infrastructure would die with PURE, which is the situation this
repository exists for. It depends on `cryptography` and the Python standard
library and nothing else, contacts no network, and imports nothing from PURE.

## Public key

```
issuer:     PURE Siegel
key_id:     pure-key-v2
algorithm:  Ed25519
public key: XoijtNntB92TxwafXtx3q+0smWz+t5YGQIrGDg90l5c=
```

The key is published here and in the registry's key directory at
`https://api.pure-certification.com/.well-known/pure-keys` while the registry exists.

### Every key, including retired ones

Each snapshot names the key that signed it in `signature_key_id`. Use the public key with that `key_id` from this table, never the one printed inside the file. A retired key is never removed from this list.

| key_id | status | valid from | valid until | public key |
|---|---|---|---|---|
| `pure-key-v1` | retired | 2026-06-19T00:00:00Z | 2027-01-01T21:30:00Z | `gyjrZudUezo/+G0rpfZvKyY1eazV3I8yU15IU//Tlwo=` |
| `pure-key-v2` | active | 2027-01-01T21:30:00Z | – | `XoijtNntB92TxwafXtx3q+0smWz+t5YGQIrGDg90l5c=` |

**The verifier refuses the key carried inside a snapshot file, and you should
too.** Verifying a file against a key taken from that same file proves only that
whoever wrote the file also signed it — which is precisely what a forger does. Take
the key from a source the file cannot control.

## What the rules were

`rules/` carries the versioned Authenticity Standard, the Mark Usage Licence and
the governance documents, each with a `.sha256` sidecar. A certificate records the
version it was issued under; the checksum bound into its attestation matches the
text here. Without these, "verifiable" would mean checking a signature over claims
you can no longer read.

## Trial phase and restart

PURE ran a **trial phase** on the production registry from September 2026. On
2027-01-01 the trial's certificates were withdrawn and the ledger restarted at
sequence 1 (reset run `3eb49fdd7d4a174ea586d056b5153e84`, performed once, after an encrypted
off-site backup). A certificate ID from the trial now answers as a withdrawn trial
certificate on the verify page.

- Files named up to and including `2027-01` belong to the **trial chain**. They
  stay here unchanged: they are signed, dated witnesses of what the registry held
  on that day.
- Files named after `2027-01` belong to the **new chain**, which starts at
  sequence 1.
- Rule 3 below holds within each chain. Across the restart it does not, by design:
  the new chain does not contain the trial chain's head.

## Completeness — how to tell if something is missing

1. **One file per month.** `snapshots/` is named `pure-registry-snapshot-YYYY-MM`,
   so a gap is visible from the directory listing alone. No index is published,
   because a listing cannot lie and an index can.
2. **Every snapshot carries the whole chain from seq 1.** Deleting a file removes a
   dated witness, never an event — any later snapshot still contains everything the
   deleted one did.
3. **A later snapshot must extend an earlier one.** Take any two files: the later
   file's ledger must contain the earlier file's head hash at the same `seq`. If it
   does not, one of them has been tampered with. This is checkable with two
   downloads and no server.

Git history is the record. Files are amended in place, never rewritten; the branch
blocks force-pushes and deletion.

## Where this came from

Published automatically by the PURE registry — <https://verify.pure-certification.com> — repository
`patrick-jaritz/pure-registry-snapshots`. Issued certificates are also verifiable at `https://verify.pure-certification.com/v/<id>` for as long as
the registry exists. That is a convenience, not the authority; this repository is.
