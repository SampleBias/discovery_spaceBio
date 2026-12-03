# 5. Pericellular Redox Window & Peroxide Toxicity: When Does `SOD3` Superoxide Dismutation Require Catalase or `GPx4` Co-Expression?

> **Session Status Note:** The `Redox Protection` workspace session is currently paused (`paused_by_user`) on task `Run Gumol radiolysis` after completing its `Gumol` source-code audit, NIST PSTAR proton dosimetry calibration, and 50,000-track Monte Carlo radiolysis runs (`deep_space_gcr`, `solar_maximum`, and `mars_surface` across `15–250 uM` dissolved `O2`). The question statement below captures the session's active investigation specification; exact verbatim prompt wording and the downstream pericellular reaction-diffusion sweep (`Model MSC redox window`) will be appended once the session is resumed.

---

## Research Question Scope

How do local engineered-MSC packing density and `SOD3` (`SOD3 C195S`) secretion rate shape the pericellular redox window in irradiated bone marrow and intestinal crypts across `deep_space_gcr` (`0.5 mGy/day`) and `solar_maximum` / acute SPE (`50 mGy/day` to therapeutic Gy-scale) radiation environments? Specifically, because `SOD3` dismutation converts two superoxide radicals (`2 O2•- + 2 H+ -> H2O2 + O2`) while sparing nitric oxide (`•NO`) from diffusion-limited peroxynitrite (`ONOO-`) formation, at what local MSC density and `SOD3` catalytic flux does pericellular `H2O2` accumulation—amplified by radiolytic + radiation-induced `NOX` superoxide fluxes—cross thresholds for `SOD3` Cu-site `H2O2` self-inactivation, peroxiporin-mediated intracellular `H2O2` entry, Fenton hydroxyl-radical chemistry, endothelial ferroptosis, or stem-cell toxicity, thereby requiring co-expression of catalase or `GPx4`?

---

## Verified Phase 1 Findings (`Gumol` Code Audit, Dosimetry & 50,000-Track Radiolysis)

### 1. Native `Gumol` `RadicalKinetics::advance` omits stoichiometric `H2O2` product transfer from `SOD` dismutation

Direct inspection of `SampleBias/gumol-rs` (`gumol-sim/src/radiation/radicals.rs`, lines 451–460) established a critical modeling constraint for testing peroxide toxicity:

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

- **Implication:** `RadicalKinetics::advance` exponentially decays `RadicalSpecies::Superoxide` according to `sod_dismutation_rate` when `SOD` concentration is non-zero, **without** adding the stoichiometric `0.5 H2O2` product per dismuted `O2•-` into `RadicalSpecies::HydrogenPeroxide`, and without modeling `•NO` competition (`k ≈ 1.9 × 10^10 M^-1 s^-1` vs `SOD3`), Fenton `Fe^2+` chemistry, or `H2O2`-mediated `SOD3` active-site `Cu` inactivation.
- Consequently, evaluating whether high `SOD3` secretion creates a toxic pericellular `H2O2` excess cannot rely on `RadicalKinetics::advance` alone; `Gumol`'s `dose`, `ionize`, and `WaterRadiolysis` track outputs must be coupled to an explicit stoichiometric reaction-diffusion network (`2 O2•- -> H2O2 + O2`, cellular peroxiporin sink, `•NO`/`ONOO-` branch, and catalase/`GPx4` clearance).

### 2. Schematic `Gumol` Space Presets vs Reference-Checked NIST PSTAR Proton Dosimetry

From `gumol-sim/src/radiation/environment.rs` and `doc/VALIDATION.md` alongside `gumol dose compute` (`table_set_version = "2026.1"`, pinned NIST PSTAR water stopping-power table `sha256: c83562d5717483959f5430852a2e2b74c512c107c5bd77bad658cbb2435036bd`):

| Spectrum / Preset | Assurance Tier | Absorbed Dose Rate (Gy/s) | Absorbed Dose Rate (mGy/day) | Notes |
| --- | --- | ---: | ---: | --- |
| `deep_space_gcr` preset | `exploratory` | `5.787 × 10^-9` | `0.500` | Fixed schematic preset (`environment.rs:446`) |
| `solar_maximum` preset | `exploratory` | `5.787 × 10^-7` | `50.000` | Fixed major-SPE schematic preset (`environment.rs:522`) |
| `mars_surface` preset | `exploratory` | `2.778 × 10^-9` | `0.240` | Fixed Mars surface schematic preset |
| Uncalibrated `deep_space_gcr` proton power-law (`10–10,000 MeV`) | `reference-checked` (PSTAR) | `1.015 × 10^-6` | `87.707` | Raw power-law amplitude (`0.87 × 2.0e4`) prior to dose-rate normalization |
| Calibrated `deep_space_gcr` proton spectrum | `reference-checked` (PSTAR) | `5.787 × 10^-9` | `0.500` | Normalized to `0.5 mGy/day` against locked PSTAR water table |
| Calibrated `solar_maximum` SPE proton spectrum | `reference-checked` (PSTAR) | `5.787 × 10^-7` | `50.000` | Normalized to `50.0 mGy/day` against locked PSTAR water table |

### 3. Monte Carlo Water Radiolysis Yields Across Space Presets and Tissue Oxygenation (`50,000` Tracks / Condition)

Using `WaterRadiolysis` (`radicals.rs:294–301`), high-LET tracks in `deep_space_gcr` suppress free-radical escape (`•OH`, `e-_aq`, `•H`) and elevate primary track-recombination `H2O2`, whereas lower-LET proton-dominated `solar_maximum` (SPE) and `mars_surface` spectra yield higher `e-_aq` escape that converts to `O2•-` in proportion to local `pO2` (`15 uM` hypoxic marrow sinusoid/endosteum, `40–65 uM` perivascular/crypt normoxia, `250 uM` air-saturated in vitro culture):

| Environment Preset | Dissolved `O2` (uM) | Mean Track LET (keV/um) | `G_eff(•OH)` (molecules / 100 eV) | `G_eff(O2•-)` (molecules / 100 eV) | Primary `G_eff(H2O2)` | Total `G_eff(H2O2)` After Full SOD | Radiolytic `H2O2` Amplification Ratio (Full SOD / Primary) | Radiolytic `O2•-` Flux at Preset Dose Rate (M/s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `deep_space_gcr` (`0.5 mGy/d`) | 15 | 78.86 | 0.134 | 0.011 | 1.033 | 1.038 | `1.005×` | `6.71 × 10^-18` |
| `deep_space_gcr` (`0.5 mGy/d`) | 40 | 77.35 | 0.132 | 0.026 | 1.033 | 1.046 | `1.012×` | `1.54 × 10^-17` |
| `deep_space_gcr` (`0.5 mGy/d`) | 65 | 82.40 | 0.123 | 0.035 | 1.034 | 1.051 | `1.017×` | `2.08 × 10^-17` |
| `deep_space_gcr` (`0.5 mGy/d`) | 250 | 81.35 | 0.132 | 0.078 | 1.033 | 1.072 | `1.038×` | `4.66 × 10^-17` |
| `solar_maximum` (`50 mGy/d`) | 15 | 7.35 | 2.427 | 0.203 | 0.735 | 0.837 | `1.138×` | `1.22 × 10^-14` |
| `solar_maximum` (`50 mGy/d`) | 40 | 7.34 | 2.428 | 0.473 | 0.735 | 0.972 | `1.321×` | `2.83 × 10^-14` |
| `solar_maximum` (`50 mGy/d`) | 65 | 7.26 | 2.430 | 0.682 | 0.735 | 1.076 | `1.464×` | `4.09 × 10^-14` |
| `solar_maximum` (`50 mGy/d`) | 250 | 7.33 | 2.428 | 1.433 | 0.735 | 1.452 | `1.974×` | `8.59 × 10^-14` |
| `mars_surface` (`0.24 mGy/d`) | 15 | 0.88 | 2.674 | 0.223 | 0.703 | 0.815 | `1.159×` | `6.43 × 10^-17` |
| `mars_surface` (`0.24 mGy/d`) | 65 | 0.87 | 2.674 | 0.751 | 0.703 | 1.079 | `1.534×` | `2.16 × 10^-16` |
| `mars_surface` (`0.24 mGy/d`) | 250 | 0.87 | 2.674 | 1.578 | 0.703 | 1.493 | `2.122×` | `4.54 × 10^-16` |

**Immediate physical insight from the completed `Gumol` runs:**
- Purely abiotic water-radiolysis superoxide production at chronic spaceflight dose rates (`~10^-18` to `10^-14 M/s`) is orders of magnitude smaller than cellular `NOX2`/`NOX4`/mitochondrial secondary superoxide bursts triggered by radiation injury and inflammation, and in hypoxic bone marrow (`15 uM O2`) full `SOD` conversion increases primary radiolytic `H2O2` yield by only **`0.5%`** under high-LET GCR and **`13.8%`** under lower-LET SPE protons (compared with **`97.4%`** in air-saturated `250 uM O2` dishes—an important in vitro vs in vivo hypoxia artifact).
- Therefore, any toxic pericellular `H2O2` buildup requiring catalase or `GPx4` co-expression will be governed primarily by **radiation-induced biological `NOX`/inflammatory superoxide fluxes relative to host cellular peroxiporin/`GPx`/catalase sink capacity**, rather than direct abiotic water radiolysis alone.

---

## Pending Completion Steps (Upon Session Resumption)

1. **Literature & kinetic parameter grounding (`T-562bdcf248ca`):** Primary rate constants and toxicity thresholds for `SOD3` vs `•NO` competition, `SOD3` `Cu`-site `H2O2` inactivation, `AQP3`/`AQP8`/`AQP9` peroxiporin `H2O2` permeability, endothelial ferroptosis, and marrow HSPC / intestinal crypt `H2O2` tolerance.
2. **Spatially resolved pericellular reaction-diffusion sweep (`T-a893e64616ab`):** Coupling abiotic radiolytic + biological `NOX` superoxide fluxes across MSC packing density and `SOD3 C195S` secretion rate to define the quantitative boundary where catalase or `GPx4` co-engineering becomes necessary.

---

## Code & Artifact Provenance

- `SampleBias/gumol-rs`: `gumol-sim/src/radiation/radicals.rs` (lines 294–301, 451–460), `gumol-sim/src/radiation/environment.rs` (lines 446, 522), `doc/VALIDATION.md` (line 95), and `data/advanced/dose/tables.lock.toml` (NIST PSTAR water table `2026.1`).
- Workspace simulation outputs: `redox_protection/run_gumol_workflows.py`, `redox_protection/results/gumol_dose_summary.json`, and `redox_protection/results/gumol_mc_radiolysis.json`.
