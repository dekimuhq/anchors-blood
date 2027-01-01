# anchors-blood (experimental)

> **Experimental. Do not use this in production.** Blood is in early pre-alpha, its
> standard-library cryptography is unaudited, and this verifier comes with no compatibility or
> maintenance promise. For real verification use the reference TypeScript packages in
> [dekimuhq/anchors](https://github.com/dekimuhq/anchors).

A [Blood](https://github.com/anomalyco/blood) verifier for
[Anchors](https://github.com/dekimuhq/anchors) receipts (`ar.*`, envelope v2). It checks one
thing: the Ed25519 envelope signature.

## What it does not check

Per-family rules, predicates, expiry, revocation status, timestamps, transparency proofs,
field commitments, post-quantum (`ML-DSA`) or hybrid signatures, and legacy v1 receipts.
It also accepts unknown fields, claim types and field values that the reference pipeline
rejects, as long as they are correctly signed.

`anchor`, `countersig`, `tsa`, `incl` and `sig2` are outside the envelope signature: anyone
can change them and the result stays `valid`. A `valid` result means only that the signed
bytes match the key you supplied.

## Verdicts

| Verdict | Exit | Meaning |
|---|---|---|
| `valid` | 0 | the signature matches |
| `invalid` | 1 | it does not |
| `refused` | 2 | it cannot judge: unsupported algorithm, input it cannot canonicalize exactly, or unreadable |

It refuses rather than guesses. Refused inputs include: any non-ASCII string (there is no
Unicode NFC normalization in Blood's standard library), non-integers and integers of 16 or
more digits, duplicate keys, all-digit keys, `__proto__`, nesting deeper than 32 and files
over 1 MiB. Receipts with a `sig_min_alg` other than `ed25519` are refused too.

## Use

Needs Blood 0.0.30 and Clang 16 or newer.

```sh
blood build -o anchors-verify
./anchors-verify <issuer-public-key-base64url> receipt.json
```

You choose which public key to trust. The receipt's own `iss_key` field is not trusted.

## Tests

```sh
blood test
```

Without Clang, `blood test --engine vm` runs the same tests.

`vectors_tests.blood` is generated from the Anchors test vectors, each also run with five
changes (altered id, added fields, reordered keys and so on). The expected verdicts come from
the reference TypeScript verifier, except that non-ASCII receipts are expected to be refused.
`edges_tests.blood` holds hostile inputs. To regenerate, with a built clone of `anchors`:

```sh
node tools/gen-vectors.mjs ../anchors
python3 -I tools/gen-edges.py ../anchors
```

## Status

A spike we chose to share. No compatibility or maintenance promise while Blood itself keeps
changing. Licensed under Apache-2.0.
