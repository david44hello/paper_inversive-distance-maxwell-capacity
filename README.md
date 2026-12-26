# Inversive Distance Governs 3D Maxwell Capacity, and Passive Relays Amplify It Arbitrarily

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v4` (2026-12-23)  
**Permanent record:** https://mathpreprints.org/SGXOC.NZFHS  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25567422  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25162744  
**Hexagon Math:** https://hexagonmath.org/2612.01783

## Abstract

We establish exact fixed-frequency singular-value asymptotics and high-SNR Shannon capacity of scalar Helmholtz (p=1) and full vector Maxwell (p=2) channels between separated 3D apertures, derive a near-contact curvature law for volume apertures, prove arbitrarily large passive reciprocal nonlocal relay amplification, and determine two-term Newtonian gravitational communication capacity. For disjoint balls or spheres of radii a,b at separation d>a+b with inversive distance h=arccosh((d^2-a^2-b^2)/(2ab)) and any k>0, transfer singular values obey -ln s_n/sqrt(n) -> h/sqrt(p) for volume, full surface, and purely tangential currents (including cavity resonances), giving C(P) ~ p(ln P)^3/(12h^2) and tightening concentric bounds by an asymptotic factor 4a/g for equal radii a as g -> 0+. Smooth near-contact volumes obey the iterated Derjaguin law p/(24 sqrt(det H)). Three collinear unit balls with equal adjacent gaps g and a fixed strictly passive reciprocal nonlocal middle relay achieve c_1/c_0 ~ arccosh(7)^2/(16g) -> infinity despite direct interference and mutual reflections. Positive-source Newtonian gravitational capacity obeys C_r = sum_{j<=r} [L - h l_j - kappa ln L]_+ + O(L^2) nats (kappa=1,2) with optimal array fraction 3t - 2t^(3/2).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/tree/v4/lean (checked with lake comparator using nanoda 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000029&version=2). All 20 checked statements (Theorems 1, 2, 3, 4, 5 and 6, Lemma 5.1, Proposition 6.1, the comparison of coefficients in Remark 3.2, Remark 4.1 with square flat faces, and four supporting statements on the integral operators, the tangential fields, the self-operator and the water-filling formula) are proved unconditionally using only Lean's three standard axioms. The auxiliary differential-operator identification for the self-operator (`selfOp_eq_dyadic_operator`) is stated on smooth currents compactly supported in the interior of the body (Lemma 5.1's norm bound, reciprocity and nonnegative radiated power hold on the full space), and Theorem 3 uses globally defined nonnegative C² graph functions (equivalent locally by a cutoff). Lemma 2.1 is not stated on its own in Lean. The concentric bound of [9] itself, Lemma 3.1, the prism formula in the proof of Theorem 3, the examples with numbers in Remark 3.2 and Section 5.1, and Section 7 are not formalized in Lean.

## Contents

- `paper/inversive_distance_maxwell_capacity_v4.pdf`: the paper (v4, 26 pages).
- `paper/inversive_distance_maxwell_capacity_v4.tex`: its LaTeX source.
- `lean/`: the Lean 4 formalization.
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.
- The Lean 4 files and the documentation of this repository: Copyright (C) Dave Goel 2026–now, and for the files of other public libraries in `lean/` their authors, see `NOTICE`. Apache License, Version 2.0.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/blob/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/blob/main/timestamps/v3/SHA256SUMS.txt) (28 files: PDF, source archive, lean/) | RFC 3161 (DigiCert): `2026-12-20 13:27:26 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980933** (`2026-12-20 13:53:16 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/blob/main/timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/blob/main/timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 20:55:18 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981347** (`2026-12-23 21:18:57 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
