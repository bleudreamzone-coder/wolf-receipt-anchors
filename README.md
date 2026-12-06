# wolf-receipt-anchors

External anchors for the **wolf-paper-desk** — a paper trading desk whose
receipts live on its own machine. A file on the machine that wrote it is
self-attested: whoever controls the machine can rewrite it. This repo is
where one small value per day is published somewhere the desk does not
control, so the record can be checked by anyone.

## What is posted here

Once a day, the desk computes a **Merkle root** over that day's receipts
(one day = the America/Chicago calendar day) and commits the day's roots
file to `roots/YYYY-MM-DD.txt`. That file contains only:

- the **date** the root covers,
- the **receipt count** for the day,
- the **leaf hashes** (one per receipt), and
- the **Merkle root** itself — a single 64-character SHA-256 hex value.

**Nothing else ever leaves the desk.** No receipt contents, no ledger, no
orders, no prices, no positions. A root is a fingerprint; it reveals
nothing about what it fingerprints.

## How the root is computed

- Leaf = SHA-256 of the receipt's exact ledger line (UTF-8, no trailing
  newline), in ledger order.
- Internal node = SHA-256(left ‖ right); an odd node is paired with
  itself.
- A single-leaf day's root is the leaf hash; an empty day's root is
  `none`.

Rewriting, inserting, or deleting any receipt from a day changes a leaf,
changes the root, and contradicts the value anchored here.

## How a third party verifies

1. Take the desk's `ledger.jsonl` and `roots/<date>.txt`, recompute each
   leaf and the Merkle root per the algorithm above. It must equal the
   root committed here for that date.
2. Read this repo's commit for that date: the root in the committed file
   must match, and GitHub's server-side commit date shows when it was
   published.
3. Independently of GitHub: each day's roots file is also stamped with
   **OpenTimestamps**; the proof (`roots/<date>.txt.ots`, kept beside the
   roots file on the desk) verifies against the Bitcoin blockchain with
   `ots verify` — an anchor that survives this repo, its owner, and the
   desk itself.

An anchor proves a receipt was not rewritten *after* anchoring. It does
not prove the receipt was honest when written — that is what each
receipt's own evidence block (snapshot digest, gate results, as-of data)
speaks to. A late post is labelled late: it proves existence by the post
date, not the receipt date.

## Anchor record — 2026-12-05 (first post)

- **Root:** `c1ac8a181e489971d8ca1e1b1b6fd5ea54820b302decde47bc3b3c89b21a325d`
- **Receipts:** 5 (the full 2026-12-05 Chicago-day set at post time)
- **Roots file:** `roots/2026-12-05.txt`
- **OpenTimestamps:** stamped — the proof file `roots/2026-12-05.txt.ots`
  exists beside the roots file on the desk (four calendar attestations;
  Bitcoin confirmation pending at post time, folded in by `ots upgrade`
  as it matures).
- **Note:** this first post was made mid-day, and is labelled as such.
  Receipts written later that evening belong to the same Chicago day, so
  a **second entry for 2026-12-05** — over the closed day's final root —
  follows the next morning. Both entries stand; nothing is ever quietly
  recomputed-and-replaced.
