# KFE-040: The Tritium Breeding Ladder for a Compact Spherical-Tokamak Breeder: Per-Unit Inventory, Doubling Time and the Fleet Path to Tritium Self-Sufficiency

- **Paper:** [10.5281/zenodo.24546844](https://doi.org/10.5281/zenodo.24546844)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The fuel-cycle anchor for Hyperion, a compact negative-triangularity spherical-tokamak breeder. A fusion breeder's product is tritium, and its credibility rests on an honest mass balance rather than a single optimistic breeding number. The tritium fuel cycle is written as a coupled inventory problem and reduced to three quantities: the per-unit burn rate fixed by the fusion power at 4.769 kg-T/fpy (BR-L1-A6), the surplus law S = (TBR - 1) times the burn rate, and a self-sufficiency condition set by non-recoverable losses, radioactive decay of the standing inventory, and the doubling seed for new plants. Three-dimensional Monte-Carlo neutronics with OpenMC on ENDF/B-VIII.0 (CAD-faithful DAGMC geometry) place the breeding on a confirmed ladder: net TBR 1.062 (literal frozen recipe, surplus 0.30 kg-T/yr), 1.190 (a dedicated 5 cm solid-beryllium multiplier, 0.91) and 1.419 (void-reduced advanced blanket, about 2.0), the last the confirmed per-unit ceiling across twelve blanket configurations, above which the ST centrepost caps the inboard breeding coverage (BR-L2-A7). The surplus law is exact on the register anchors (1.6215 kg-T/yr at TBR 1.34; 3.8152 at TBR 1.80). The required breeding ratio is 1.28 for a fleet-growing plant and 1.08 for a self-sustaining one (BR-L1-A8), placing the solid-beryllium rung above self-sustaining break-even and the advanced rung in the growth regime. The start-up charge is 2.38 / 4.77 / 9.54 kg-T for effective fill times of 0.5 / 1 / 2 yr, and the tritium-limited fleet doubling time T2 = I_0 ln2 / S is 11.2, 3.6 and 1.7 yr across the ladder (BR-OUT-1). A national-scale 4 kg-T/yr tritium supply is a fleet property, two advanced units or four to five solid-beryllium units, never a single-unit claim; banked surplus matures to about 0.9 kg-T/yr of helium-3 per unit (BR-OUT-2). Design point I_p 9.66 MA, B_0 8.0 T, centrepost 16.84 T, Q 3.076, P_fus 85.04 MW. The single honest gate (H-G1) is that the advanced-blanket ceiling requires that blanket to be built and qualified, and the standing in-vessel inventory that sets the safety basis is computed by the accountancy companion, not asserted here. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`the-tritium-breeding-ladder-for-a-compact-spherical-tokamak.pdf`](the-tritium-breeding-ladder-for-a-compact-spherical-tokamak.pdf) | The paper, print-clean PDF |
| [`the-tritium-breeding-ladder-for-a-compact-spherical-tokamak.html`](the-tritium-breeding-ladder-for-a-compact-spherical-tokamak.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-040%20%E2%80%94%20tritium-fuel-cycle-and-breeding-ladder/the-tritium-breeding-ladder-for-a-compact-spherical-tokamak.html)) |
| [`KFE-040_package/`](KFE-040_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-040_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-040_LICENSE-DATA`](KFE-040_package/KFE-040_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-040_package
sh KFE-040_verify.sh       # check every file against its SHA-256 checksum
sh KFE-040_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-040_REPRODUCE.md`](KFE-040_package/KFE-040_REPRODUCE.md).
Provenance and validation: [`KFE-040_PROVENANCE.md`](KFE-040_package/KFE-040_PROVENANCE.md).
Field definitions: [`KFE-040_DATA_DICTIONARY.md`](KFE-040_package/KFE-040_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *The Tritium Breeding Ladder for a Compact Spherical-Tokamak Breeder: Per-Unit Inventory, Doubling Time and the Fleet Path to Tritium Self-Sufficiency*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546844

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
