# discovery_spaceBio

Open discovery questions, biophysical constraints, computational modeling, and primary-literature syntheses for engineering **`SOD3` / `CXCR4` human mesenchymal stromal cells (MSCs)** as deep-space radioprotective countermeasures across chronic galactic cosmic radiation (GCR), acute solar particle events (SPEs), and microgravity.

---

## Overview & Summary Matrix

| # | Discovery Question | Core Engineering Trade-Off | Principal Finding / Current Verdict | Detailed Synthesis |
|---|---|---|---|---|
| **1** | **Genetic Circuit Architecture for Multi-Year Transit** | Constitutive bicistronic (`2A`/IRES) expression vs split-logic stress-gated (`NRF2`-ARE / `p21` / `NF-κB`) `SOD3 C195S` + `CXCR4 E343K` | **Unresolved empirically; constitutive provides standing SPE onset protection.** Stress-inducible promoters risk multi-day induction lag (`ARE` delayed 5 days in irradiated cancer cells) or `CXCR4 E343K -> NF-κB` crosstalk; split gating is justified only if it lengthens functional MSC persistence *and* HSPC output without worsening the post-SPE blood-count nadir. | [`questions/01-genetic-circuit-architecture-multi-year-transit.md`](questions/01-genetic-circuit-architecture-multi-year-transit.md) |
| **2** | **Cytoplasmic-Tail Electrostatics in Irradiated Membranes (`CXCR4 E343K`)** | Inner-leaflet `PIP2`/`PS` + peroxidized-lipid tail tethering vs direct `GRK2/3` substrate-motif disruption near `Ser346/347` | **Lipid tethering is unproven; `GRK2/3` acidophilic motif loss is a direct competing explanation.** `E343K` is itself a human WHIM-causing allele (~2× Ca²⁺/chemotaxis); enhanced chemotaxis does not establish Gᵢ bias or safe marrow egress. Requires factorial MD from both C-tail builds (`16.474 Å` apart) + lipid-free vs nanodisc `GRK2/3` MS kinetics. | [`questions/02-cytoplasmic-tail-electrostatics-cxcr4-e343k.md`](questions/02-cytoplasmic-tail-electrostatics-cxcr4-e343k.md) |
| **3** | **Chemotactic Transit vs Matrix Tethering ("Engine vs Anchor")** | Autocrine ECM-anchored `WT SOD3` vs plasma-shifted `SOD3 R213G` vs defined `WT:R213G` blends paired with `CXCR4` | **HSPG competition with `CXCL12` is unproven; `WT:R213G` blending is a testable dual-compartment strategy.** `R213G` cuts endothelial binding ~50-fold at the cost of local vascular superoxide protection. Because `SOD3` is tetrameric, blends should mix two separately transduced MSC populations (`100:0` to `0:100` by activity) with `WT CXCR4` retained as reference arm. | [`questions/03-chemotactic-transit-vs-matrix-tethering-sod3-variants.md`](questions/03-chemotactic-transit-vs-matrix-tethering-sod3-variants.md) |
| **4** | **Secretory & Metallation Load in Human Adipose-Derived MSCs (`SOD3 C195S`)** | ER disulfide folding (`aEC-SOD` vs `iEC-SOD`) vs trans-Golgi `ATOX1`/`ATP7A` copper loading and `CXCR4 E343K` surface trafficking | **Conditional yes at moderate load (`~5×–10×` basal `SOD3`) with `1–3 uM` Cu-His/albumin or `ATP7A` support; no at high constitutive MOI.** AD-MSCs (`GSE291956`) have ample ER isomerases (`PDI` family `3,607.7 CPM`) but scarce `ATP7A` (`13.2 CPM`, `304.75:1` basal cuproenzyme demand) and lose `36.1%` `CTR1` under chronic `IFN-γ`; `10–100 uM` inorganic `CuSO4` suppresses secretion. | [`questions/04-secretory-metallation-admsc-sod3-c195s.md`](questions/04-secretory-metallation-admsc-sod3-c195s.md) |
| **5** | **Pericellular Redox Window & Peroxide Toxicity** | Superoxide scavenging (`•NO` sparing) vs pericellular `H2O2` buildup, Fenton/ferroptosis injury, and catalase/`GPx4` co-expression | **Phase 1 `Gumol` audit & 50k-track radiolysis complete (*session paused before final PDE sweep*).** Native `Gumol` `RadicalKinetics::advance` decays `O2•-` via `SOD` without transferring stoichiometric `0.5 H2O2` to peroxide. Abiotic water-radiolysis `O2•-` (`10^-18–10^-14 M/s`) amplifies hypoxic (`15 uM O2`) `H2O2` by only `0.5%` (GCR) to `13.8%` (SPE) vs `97.4%` in air-saturated (`250 uM`) dishes, pointing to biological `NOX` bursts as the decisive peroxide driver. | [`questions/05-pericellular-redox-window-and-peroxide-toxicity.md`](questions/05-pericellular-redox-window-and-peroxide-toxicity.md) |

---

## The Five Discovery Questions

### Question 1 — Genetic Circuit Architecture for Multi-Year Transit: Constitutive vs Stress-Gated Co-Expression Under Chronic GCR + Acute SPE

> Interplanetary transit combines continuous low-dose-rate GCR background with sporadic high-dose SPEs alongside microgravity-induced marrow remodeling. Constitutive dual overexpression risks premature MSC mobilization failure, continuous metabolic burden, or baseline redox perturbation when radiation flux is low. A decisive synthetic-biology question is whether decoupling expression into a split-logic circuit, such as constitutive or hypoxia-primed `CXCR4 E343K` for niche engraftment paired with ROS/radiation-inducible (`NRF2`-ARE or `p21`/`NF-kB` responsive) `SOD3 C195S` secretion, yields longer MSC persistence and better hematopoietic survival across chronic GCR + acute SPE regimens than a single bicistronic (`2A`/IRES) constitutive vector.

- Full synthesis & references: [`questions/01-genetic-circuit-architecture-multi-year-transit.md`](questions/01-genetic-circuit-architecture-multi-year-transit.md)

---

### Question 2 — Cytoplasmic-Tail Electrostatics in Irradiated Membranes: How Does `CXCR4 E343K` Bias Gᵢ Homing Over Arrestin Internalization?

> Because `E343K` lies outside the 148-residue transmembrane core fit and current models use a pure-POPC bilayer simplification, testing whether `E343K` preserves active `CXCL12`–`CXCR4`–Gᵢ signaling without WHIM-like irreversible trapping requires looking directly at C-tail conformations (which differed by 16.474 Å Cα RMSD across the two starting builds). In realistic membranes containing cholesterol, anionic `PIP2`/`PS` lipids, and radiation-peroxidized phospholipids, does the `Glu343 -> Lys343` charge reversal tether the C-tail to anionic inner-leaflet headgroups in a way that shields GRK phosphorylation sites while preserving Gᵢ coupling?

- Full synthesis & references: [`questions/02-cytoplasmic-tail-electrostatics-cxcr4-e343k.md`](questions/02-cytoplasmic-tail-electrostatics-cxcr4-e343k.md)

---

### Question 3 — Chemotactic Transit vs Matrix Tethering ("Engine vs Anchor"): Should `CXCR4 E343K` Pair with WT `SOD3` or Matrix-Detached `SOD3 R213G`?

> Both `SOD3`'s C-terminal heparin-binding domain (probed by the archived `R213G` variant) and the chemokine `CXCL12` bind heparan sulfate proteoglycans on endothelial surfaces and the MSC glycocalyx. Meanwhile, the protocol notes that `CXCR4 R334X` carries WHIM-associated retention pathology and that altered ECM binding in `SOD3 R213G` is a context-dependent trade-off. Does heavy autocrine coating of the MSC surface with WT `SOD3` compete with `CXCL12` presentation or slow transendothelial migration, and would pairing `CXCR4 E343K` with a defined ratio of ECM-anchored WT `SOD3` (local niche shield) and diffusible `SOD3 R213G` (systemic plasma radioprotection) outperform either `SOD3` construct alone?

- Full synthesis & references: [`questions/03-chemotactic-transit-vs-matrix-tethering-sod3-variants.md`](questions/03-chemotactic-transit-vs-matrix-tethering-sod3-variants.md)

---

### Question 4 — Secretory & Metallation Load in Adipose-Derived MSCs: Does `SOD3 C195S` Rescue Active Tetramer Output Alongside `CXCR4 E343K`?

> The workspace targets human adipose-derived MSCs and narrows the candidate panel to `SOD3 C195S` and `CXCR4 E343K`. Mature `SOD3` (~309,500 solvated atoms in simulation) requires assembling four `Asn89`-glycosylated chains with intrachain `Cys107-Cys189` disulfides, interchain `Cys219` pairing (where only A-D/B-C avoided steric clashes in the Phase 3 fit), and `ATP7A`/chaperone-mediated copper loading. When co-expressed with a seven-transmembrane GPCR (`CXCR4 E343K`), does `C195S` prevent ER disulfide aggregation enough to boost Cu/Zn-metallated specific activity without triggering ER stress, depleting intracellular copper, or lowering surface `CXCR4` trafficking?

- Full synthesis, `GSE291956` human AD-MSC stoichiometry tables, figures & references: [`questions/04-secretory-metallation-admsc-sod3-c195s.md`](questions/04-secretory-metallation-admsc-sod3-c195s.md)

---

### Question 5 — Pericellular Redox Window & Peroxide Toxicity: When Does `SOD3` Superoxide Dismutation Require Catalase or `GPx4` Co-Expression?

> Coupling `Gumol` radiolytic (`deep_space_gcr`, `solar_maximum`) and endogenous/radiation-induced `NOX` superoxide fluxes to pericellular reaction-diffusion transport in irradiated bone marrow and intestinal crypts: across local MSC packing density and `SOD3` secretion rate, where is the protective superoxide-scavenging / `•NO`-sparing window bounded by pericellular `H2O2` accumulation, `SOD3` Cu-site inactivation, Fenton chemistry, or endothelial ferroptosis, and at what threshold is catalase or `GPx4` co-expression required? *(Note: exact verbatim prompt string and final PDE sweep pending resumption of the paused `Redox Protection` session.)*

- Phase 1 `Gumol` audit, PSTAR dosimetry & 50,000-track Monte Carlo radiolysis findings: [`questions/05-pericellular-redox-window-and-peroxide-toxicity.md`](questions/05-pericellular-redox-window-and-peroxide-toxicity.md)

---

## Repository Layout

```text
discovery_spaceBio/
├── README.md
├── assets/
│   └── secretory-metallation/
│       ├── admsc_copper_er_stoichiometry.png
│       └── sod3_cxcr4_metallation_regimes.png
└── questions/
    ├── 01-genetic-circuit-architecture-multi-year-transit.md
    ├── 02-cytoplasmic-tail-electrostatics-cxcr4-e343k.md
    ├── 03-chemotactic-transit-vs-matrix-tethering-sod3-variants.md
    ├── 04-secretory-metallation-admsc-sod3-c195s.md
    └── 05-pericellular-redox-window-and-peroxide-toxicity.md
```
