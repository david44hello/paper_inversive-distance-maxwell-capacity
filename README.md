# Inversive Distance Governs 3D Maxwell Capacity, and Passive Relays Amplify It Arbitrarily

**Author:** Dave Goel (ORCID: 0009-0008-7568-1943)  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026 UTC; mathematics unchanged since `v2`, Palomar registry link added)
**Zenodo (latest version):** https://doi.org/10.5281/zenodo.25162744

## Abstract

We establish exact fixed-frequency singular-value asymptotics and high-SNR Shannon capacity of scalar Helmholtz (`p = 1`) and full vector Maxwell (`p = 2`) channels between separated 3D apertures, derive a near-contact curvature law for volume apertures, prove arbitrarily large passive reciprocal nonlocal relay amplification, and determine two-term Newtonian gravitational communication capacity. For disjoint balls or spheres of radii `a, b` at separation `d > a + b` with inversive distance `h = arccosh((d² − a² − b²)/(2ab))` and any `k > 0`, transfer singular values obey `−ln(s_n)/√n → h/√p` for volume, full surface, and purely tangential currents (including cavity resonances), giving `C(P) ~ p (ln P)³ / (12 h²)` and tightening concentric bounds by an asymptotic factor `4a/g` for equal radii `a` as `g ↓ 0`. Smooth near-contact volumes obey the iterated Derjaguin law `p / (24 √(det H))`. Three collinear unit balls with equal adjacent gaps `g` and a fixed strictly passive reciprocal nonlocal middle relay achieve `c₁/c₀ ~ arccosh(7)² / (16g) → ∞` despite direct interference and mutual reflections. Positive-source Newtonian gravitational capacity obeys `C_r = ∑_{j ≤ r} [L − h l_j − κ ln L]_+ + O(L²)` nats (`κ = 1, 2`) with optimal array fraction `3t − 2t^{3/2}`. Key deductions and supporting results are verified in Lean.

## Lean 4 formalization

Key deductions and supporting results are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/tree/v2.01/lean) (Apache-2.0). The single theorem compared with `lake comparator` using `nanoda 0.4.32` and registered on Palomar at [`PALOMAR-2026-12-18-000029`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000029&version=1) (December 18, 2026) covers only the fixed passive reciprocal relay determinant lower-bound theorem; supporting declarations at `v2.01` remain separate from that single registered comparison.

## Files

- `inversive_distance_maxwell_capacity_v3.pdf` — Manuscript (`v3`, 26 pages; MD5 `6c08d519a0488389f47f0e2451d7a7d8`)
- `inversive_distance_maxwell_capacity_v3.tex` — Public LaTeX source (MD5 `c2a619e8cc28ce644e86793b6250c943`)
- `maxwell-spatial-capacity-replay-v1.tar.gz` (`maxwell-spatial-capacity-replay-v1.tar.gz.sha256`) — Self-contained verification and numerical replay archive (`20` checksummed files, SHA-256 `169d587e00854e26d204037b76e6f0465c76b66564d55b9c09d2d7693b0e3aa6`)
- `replay/` — Unpacked copy of the `maxwell-spatial-capacity-replay-v1` supplement

The first version (`v1.06`) remains available at tag `v1.06`.

## Reproducing the Numerical & Interval Checks

```bash
cd replay
sha256sum -c SHA256SUMS
python3 replay_verify.py
python3 replay_verify.py --arb   # optional: requires python-flint 0.9.0
python3 export_tables.py --out /tmp/rebuilt
```

The standalone CPU suite (`replay_verify.py`) requires only Python 3.10+, NumPy, and SciPy, runs offline in a few seconds, and finishes with `ALL PASS`.

## Rights

All rights reserved for the paper, its LaTeX source, and the replay supplement on this branch. The Lean 4 code at tag `v2.01` is licensed under the Apache License 2.0 (see `LICENSE` at that tag).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (28 files: PDF, source archive, lean/) | RFC 3161 (DigiCert): `2026-12-20 13:27:26 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980933** (`2026-12-20 13:53:16 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
