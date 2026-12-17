# Inversive Distance Governs 3D Maxwell Capacity, and Passive Relays Amplify It Arbitrarily

**Author:** Dave Goel (ORCID: 0009-0008-7568-1943)  
**Version:** `v2` (December 17, 2026; first version December 13, 2026)  
**Zenodo (latest version):** https://doi.org/10.5281/zenodo.25162744

## Abstract

We establish exact fixed-frequency singular-value asymptotics and high-SNR Shannon capacity of scalar Helmholtz ($p=1$) and full vector Maxwell ($p=2$) channels between separated 3D apertures, derive a near-contact curvature law for volume apertures, prove arbitrarily large passive reciprocal nonlocal relay amplification, and determine two-term Newtonian gravitational communication capacity. For disjoint balls or spheres of radii $a,b$ at separation $d>a+b$ with inversive distance $h=\operatorname{arccosh}((d^2-a^2-b^2)/(2ab))$ and any $k>0$, transfer singular values obey $-\ln s_n/\sqrt{n}\to h/\sqrt{p}$ for volume, full surface, and purely tangential currents (including cavity resonances), giving $C(P)\sim p(\ln P)^3/(12h^2)$ and tightening concentric bounds by an asymptotic factor $4a/g$ for equal radii $a$ as $g\downarrow 0$. Smooth near-contact volumes obey the iterated Derjaguin law $p/(24\sqrt{\det H})$. Three collinear unit balls with equal adjacent gaps $g$ and a fixed strictly passive reciprocal nonlocal middle relay achieve $c_1/c_0\sim\operatorname{arccosh}(7)^2/(16g)\to\infty$ despite direct interference and mutual reflections. Positive-source Newtonian gravitational capacity obeys $C_r=\sum_{j\le r}[L-hl_j-\kappa\ln L]_++O(L^2)$ nats ($\kappa=1,2$) with optimal array fraction $3t-2t^{3/2}$. Key steps of the proofs are verified in Lean.

## Lean 4 formalization

The Lean 4 formalization (zero custom axioms; checked with `lake comparator` using `nanoda 0.4.32`) is published at tag `v2.01`:
https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/tree/v2.01/lean

## Files

- `inversive_distance_maxwell_capacity_v2.pdf` — Preprint PDF (`26` pages, `v2`)
- `inversive_distance_maxwell_capacity_v2.tex` — Self-contained LaTeX source (`v2`)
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
