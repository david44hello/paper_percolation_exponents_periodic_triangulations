# Site Percolation Needs No Symmetry for Universal Critical Exponents on Periodic Planar Triangulations

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-25)  
**Permanent record:** https://mathpreprints.org/QMZHG.NWCZX  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25641133  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25641132

## Abstract

We prove conformal invariance, an unconditional microscopic localization of conformal charts, and full-sequence universal critical exponents for critical and near-critical site percolation on periodic planar triangulations T = (V, E, F) embedded with straight edges in ℂ, building on the all-scales Euclidean RSW theory and anisotropic bulk transport theorem established in Companion Papers I and II. First, whenever T is invariant under a Euclidean rotation of order m ∈ {3, 4, 6} (no reflection symmetry required), we prove full-sequence convergence of critical site percolation to Cardy's crossing formula in arbitrary bounded Jordan domains, chordal SLE₆, the Schramm–Smirnov continuum percolation limit, and CLE₆. Second, for every periodic planar triangulation without any rotational or reflection symmetry, we construct compactly bounded, slowly varying linear charts M_{μ_ε}(z) = z + μ_ε z̄ (μ_{2ε} - μ_ε → 0) yielding subsequential Cardy, SLE₆, Schramm–Smirnov, and CLE₆ limits, establish the sharp dilatation bound |μ*| ≤ √(A_q/A_p) < 1, and localize every subsequential chart unconditionally inside an explicit purely microscopic disk |μ̃*| ≤ c_T / (c_T + √3) < 1 around a canonical intrinsic chart z₀ = M_{μ₀}(z)—yielding full-sequence single-chart conformal invariance whenever c_T = 0, including non-symmetric off-center degree-3 (stellated) subdivisions of the triangular lattice. Third, using compactness of the chart disk and Euclidean quasi-multiplicativity, we upgrade subsequential CLE₆ convergence to full-sequence universal critical exponents for every periodic planar triangulation in the original Euclidean coordinates: bulk and half-plane arm exponents (ξ_arm(1) = 5/48, ξ_arm(σ) = (k² - 1)/12 for k ≥ 2 polychromatic, ξ_arm⁺(k) = k(k+1)/6 for k ≥ 1), critical cluster exponents (η = 5/24, δ = 91/5, d_f = 91/48), near-critical RSW and arm stability up to L*(p) = |p - 1/2|^{-4/3 + o(1)}, the exact two-sided exponent ν = 4/3 for the two-color first-drop correlation length L_drop(p; τ), and exact one-sided bounds on ξ_u(p), θ(p), and χ(p). Finally, whenever T is invariant under a dihedral point group D₄ or D₆ fixing a common center z_c ∈ ℂ, we obtain the full two-sided near-critical exponents ν = 4/3 for ξ_u(p) (p ↑ 1/2), β = 5/36 for θ(p) (p ↓ 1/2), and γ = 43/18 for χ(p) (p ↑ 1/2).

## Contents

- `paper/percolation_exponents_periodic_triangulations.pdf`: the paper (v1, 36 pages).
- `paper/percolation_exponents_periodic_triangulations.tex`: its LaTeX source.
- `paper/sec5_1_2_body.tex, paper/sec5_3_body.tex, paper/sec6_body.tex`: the figures.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-25 21:28:21 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981603** (`2026-12-25 22:10:54 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
