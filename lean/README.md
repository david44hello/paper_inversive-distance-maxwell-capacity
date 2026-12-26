<!-- LIVE-LINKS-START -->
**Checked by three separate proof checkers: Lean 4, nanoda and con-ron. Statements compared with Comparator. Registered on Palomar: [PALOMAR-2026-12-18-000029](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000029&version=2).**

All main theorems of the paper are proved using only Lean's three standard axioms, with no external results assumed.

| Check | What it tells the reader | Result |
|---|---|---|
| Lean 4 | every step of the proofs is correct | passed |
| nanoda and con-ron | two other proof checkers, written independently, agree with Lean | passed |
| Comparator | the theorems that are proved are exactly the ones we state | passed |
| Palomar | a public registry of Lean proofs, which ran these checks again | registered December 23, 2026 |

Blog & proof news: https://mathpreprints.org/u/davegoel/lean/repo/paper_inversive-distance-maxwell-capacity/
<!-- LIVE-LINKS-END -->

# Lean 4 formalization: Inversive Distance Governs 3D Maxwell Capacity, and Passive Relays Amplify It Arbitrarily

This folder proves the theorems of the paper as they are stated there.

- **Theorem 1** (singular values of scalar waves between two spheres): proved, for every real wave number `k ≥ 0`.
- **Theorem 2** (Maxwell, volume and surface currents, capacity): proved in all cases.
- **Theorem 3** (bodies near contact, with positive definite second derivatives): proved, for scalar densities and for Maxwell.
- **Theorem 4** (one passive relay): proved in all three parts.
- **Theorem 5** (networks of relays): proved in both parts.
- **Theorem 6** (gravity): proved, for general masses and for bounded densities.
- **Proposition 6.1** (two symbols), **Lemma 5.1** (a bound for the norm of the self-operator, reciprocity, radiated power on the full space; the auxiliary differential-operator identification `selfOp_eq_dyadic_operator` is proved on smooth currents compactly supported in the interior of the body), **Remark 3.2** (factor `4a/g`) and the **remark after Theorem 3** (two balls, best orientation, parallel square faces): proved. Not in Lean: the last words of that remark, that positive definiteness cannot be dropped.

No step of the paper and no theorem that it cites is a hypothesis. The hypotheses are the conditions of the theorems themselves, with the auxiliary differential-operator identification for the self-operator (`selfOp_eq_dyadic_operator`) restricted to smooth currents compactly supported in the interior of the body (and Theorem 3 stated for globally defined nonnegative C² graph functions, which agrees locally by a cutoff). All proofs use only Lean's three standard axioms.

The one file with open proofs is `RegistryChallenge.lean`. It states the 20 compared theorems for an independent check with `lake comparator`. The scope of each statement is in `CLAIM_MAP.tsv` and [AUDIT_NOTES.md](AUDIT_NOTES.md). Start with [WHAT_TO_READ.md](WHAT_TO_READ.md).

## How to check it

Install Lean 4 with `elan` and run, in this folder:

```bash
./scripts/check.sh
```

The script scans the sources, builds the library and `RegistrySolution`, and compares the axiom reports of the declarations in `CLAIM_MAP.tsv` with `AUDIT.md`. It does not build `RegistryChallenge`. The comparator checks that file separately.

Copyright (C) Dave Goel 2026–now. Licensed under the Apache License 2.0; see `../LICENSE`.
