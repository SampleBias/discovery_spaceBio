# 5. Pericellular H₂O₂ Stoichiometry: Do Dual-Edited MSCs Require a Peroxide-Clearing Co-Edit?

## Research Question

> In irradiated bone marrow or intestinal crypts, `SOD3` protects nitric oxide bioavailability by clearing O₂•− before it forms peroxynitrite, but excess pericellular H₂O₂ can trigger Fenton chemistry, endothelial ferroptosis, and Cu-site inactivation of `SOD3` itself. Using `Gumol`'s `dose`, `ionize`, and `RadicalKinetics` workflows under `deep_space_gcr` vs `solar_maximum` presets, what local MSC packing density and `SOD3` secretion rate maximize oxidant protection before H₂O₂ accumulation requires co-expressing extracellular/peroxisomal catalase or `GPx4`?

---

## Answer & Synthesized Findings

### Bottom Line

**Neither `Gumol` preset identifies an optimal MSC packing density or `SOD3` secretion rate, nor establishes that catalase or `GPX4` co-expression is required.** `Gumol` bounds the abiotic radiolytic peroxide source rate; it does not determine local tissue H₂O₂ concentration, nitric oxide (`•NO`) preservation, biological `NOX`/inflammatory superoxide generation, or cellular peroxide clearance.

### 1. Matched `Gumol` Radiolytic Peroxide Source Bounds (`40 µM` Dissolved O₂, `50,000` Simulated `100 Å` Water-Box Tracks / Preset)

At `40 µM` dissolved O₂, `50,000` simulated `100 Å` water-box tracks per preset, energy-weighted yields normalized to each preset's schematic daily dose rate, and `1 kg` water/L (`redox_protection/results/matched-redox-sources.json`):

| Preset | Schematic Dose Rate (mGy/day) | Primary Radiolytic H₂O₂ (nM/day) | Additional H₂O₂ if 100% of Radiolytic O₂•− Dismutates (nM/day) | Total Radiolytic H₂O₂ Upper Bound (nM/day) |
| --- | ---: | ---: | ---: | ---: |
| `deep_space_gcr` | `0.5` | `0.05353` | `0.000665` | `0.05419` |
| `solar_maximum` (major SPE included) | `50.0` | `3.8103` | `1.2245` | `5.0347` |

*(Displayed values are rounded to four to five significant digits from double-precision outputs; `3.81026 + 1.22447 = 5.03474 nM/day`.)*

### 2. Critical `Gumol` Scope & Mechanistic Constraints

- **Stoichiometric upper bound vs biological increment:** The dismutation column (`0.000665` and `1.2245 nM/day`) represents the stoichiometric upper bound (`0.5` H₂O₂ per radiolytic O₂•−) for simulated abiotic water radiolysis, not the net incremental peroxide change over untreated irradiated tissue (where uncatalyzed dismutation and biological superoxide fluxes also operate).
- **Schematic preset dose rates vs mission dosimetry:** In `SampleBias/gumol-rs` (`gumol-sim/src/radiation/environment.rs` lines 446 and 522; `doc/VALIDATION.md` line 95), `deep_space_gcr` (`0.5 mGy/day`) and `solar_maximum` (`50 mGy/day`) are fixed schematic workflow presets rather than validated mission or tissue-shielded dosimetry, whereas `gumol dose compute` provides `reference-checked` stopping-power integration only for proton spectra against the pinned NIST PSTAR water table (`data/advanced/dose/tables.lock.toml`).
- **Missing H₂O₂ transfer in `RadicalKinetics::advance`:** In `gumol-sim/src/radiation/radicals.rs` (lines 451–460), `RadicalKinetics::advance` accelerates `RadicalSpecies::Superoxide` exponential decay via `sod_dismutation_rate` when `SOD` concentration is non-zero, **without** adding the stoichiometric `0.5` molar H₂O₂ product into `RadicalSpecies::HydrogenPeroxide` and without modeling `•NO`/peroxynitrite competition, Fenton iron chemistry, or `SOD3` active-site inactivation:

```rust
let extra_rate =
    if radical.species == RadicalSpecies::Superoxide && self.concentration > 0.0 {
        self.sod_dismutation_rate(radical.count)
    } else {
        0.0
    };

let total_rate = decay_rate + extra_rate;
let factor = (-total_rate * dt).exp();
radical.count *= factor;
```

- **Track `ionize` independence from dose label:** `gumol ionize` assigns direct macromolecular ionization hits and single-track indirect water yields (`fixed_beam_primary_count = 0.5948` under the matched fixed beam); changing its dose-preset metadata at fixed beam parameters does not alter single-track yields, and an ionization hit on a solvated structure does not by itself quantify steady-state `SOD3` Cu-site inactivation in tissue.
- **Mechanism-specific literature evidence without a universal niche cutoff:**
  - *`SOD3` Cu-site inhibition:* H₂O₂-driven peroxidase inhibition of human `EC-SOD` oxidizes copper-coordinating histidines (`His98` and `His163`) without requiring backbone fragmentation [1], but in vitro millimolar/sub-millimolar inactivation kinetics do not define an in vivo marrow or crypt concentration threshold.
  - *Cell-density-dependent clearance:* At micromolar extracellular H₂O₂, cellular removal follows a rate law approximately first-order in both `[H₂O₂]` and local cell density [2], with transmembrane peroxiporin gradients separating extracellular from cytosolic pools [3]. Because volume-averaged radiolytic source rates (`~0.054` to `5.03 nM/day`) cannot be converted to steady-state pericellular concentrations without local biological `NOX`/mitochondrial production and niche-specific clearance rates, a source rate alone cannot specify a safe or toxic MSC packing threshold.
  - *Compartment non-equivalence of catalase vs `GPX4`:* Extracellular catalase directly scavenges pericellular H₂O₂; peroxisomal catalase clears H₂O₂ only after transport into the catalase-expressing MSC; and `GPX4` is an intracellular phospholipid hydroperoxidase that reduces membrane-bound lipid hydroperoxides to lipid alcohols inside the expressing cell rather than acting as an extracellular H₂O₂ sink [4].

---

## Experimental Decision Rule

1. **Mass-balance & spatial identifiability:** Compare total local peroxide appearance—direct host + radiolytic H₂O₂ production plus `½` of the superoxide flux dismuted by `SOD3`—against local cellular clearance relative to the target niche's empirically tolerated H₂O₂ exposure. Because total enzyme supply scales with `(MSC packing density × active SOD3 secretion per cell)` in any well-mixed volume, resolving packing density separately from per-cell secretion rate requires **spatially resolved measurements** (inter-cell spacing, ECM-bound vs soluble active `SOD3` gradients, and target-cell-surface sensors).
2. **Primary niche readouts:** Across titrated MSC seeding densities and calibrated `SOD3 C195S` secretion rates in irradiated human bone-marrow organoids/niches and intestinal crypt enteroids, measure:
   - Matrix-retained and soluble active `SOD3` activity (including `His98`/`His163` oxidative modification by targeted MS [1]);
   - Pericellular `•NO` bioavailability and 3-nitrotyrosine / peroxynitrite suppression;
   - Real-time extracellular and target-cell cytosolic H₂O₂ (`HyPer7` / Amplex Red clearance kinetics [2,3]);
   - Functional multilineage HSPC clonogenic support or Lgr5⁺ crypt organoid regeneration (not MSC viability alone).
3. **Co-edit advancement gate:** Select the **lowest** active `SOD3` output and MSC density that preserve `•NO` signaling and tissue stem-cell function. Add **secreted/extracellular catalase** only if `SOD3` preserves `•NO` while pericellular H₂O₂ and neighboring-cell injury rise **and** exogenous/co-expressed extracellular catalase rescues that injury. Reserve `GPX4` co-expression specifically for protecting the engineered MSCs themselves against cell-autonomous lipid-peroxidation ferroptosis rather than treating `GPX4` as a pericellular H₂O₂ sink [4].

---

## Primary Literature & Code Provenance

1. Gottfredsen RH, Larsen UG, Enghild JJ, Petersen SV. Hydrogen peroxide induce modifications of human extracellular superoxide dismutase that results in enzyme inhibition. *Redox Biol*. 2013;1(1):24–31. [DOI: 10.1016/j.redox.2012.12.004](https://doi.org/10.1016/j.redox.2012.12.004) · [PMID: 24024135](https://pubmed.ncbi.nlm.nih.gov/24024135/) · [PMCID: PMC3757672](https://pmc.ncbi.nlm.nih.gov/articles/PMC3757672/)
2. Wagner BA, Witmer JR, van 't Erve TJ, Buettner GR. An assay for the rate of removal of extracellular hydrogen peroxide by cells. *Redox Biol*. 2013;1(1):210–217. [DOI: 10.1016/j.redox.2013.01.011](https://doi.org/10.1016/j.redox.2013.01.011) · [PMID: 24024154](https://pubmed.ncbi.nlm.nih.gov/24024154/) · [PMCID: PMC3736862](https://pmc.ncbi.nlm.nih.gov/articles/PMC3736862/)
3. Huang BK, Sikes HD. Quantifying intracellular hydrogen peroxide perturbations in terms of concentration. *Redox Biol*. 2014;2:955–962. [DOI: 10.1016/j.redox.2014.08.001](https://doi.org/10.1016/j.redox.2014.08.001) · [PMCID: PMC4215397](https://pmc.ncbi.nlm.nih.gov/articles/PMC4215397/)
4. Role of ferroptosis in radiation-induced soft tissue injury (review noting `GPX4` substrate specificity toward membrane phospholipid hydroperoxides). *Cell Death Discov*. 2024;10:312. [DOI: 10.1038/s41420-024-02003-5](https://doi.org/10.1038/s41420-024-02003-5) · [PMCID: PMC11226648](https://pmc.ncbi.nlm.nih.gov/articles/PMC11226648/)
5. `SampleBias/gumol-rs` source & validation modules: `gumol-sim/src/radiation/{environment.rs,radicals.rs,report.rs,advanced/ionization.rs}` and `doc/VALIDATION.md`; paired workspace reproduction in `redox_protection/run_gumol_workflows.py`, `redox_protection/gumol_runner/{Cargo.toml,src/main.rs}`, and `redox_protection/results/matched-redox-sources.json`.
