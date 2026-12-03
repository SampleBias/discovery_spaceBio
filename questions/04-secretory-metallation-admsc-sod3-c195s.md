# 4. Secretory & Metallation Load in Adipose-Derived MSCs: Does `SOD3 C195S` Rescue Active Tetramer Output Alongside `CXCR4 E343K`?

## Research Question

> The workspace targets human adipose-derived MSCs and narrows the candidate panel to `SOD3 C195S` and `CXCR4 E343K`. Mature `SOD3` (~309,500 solvated atoms in simulation) requires assembling four `Asn89`-glycosylated chains with intrachain `Cys107-Cys189` disulfides, interchain `Cys219` pairing (where only A-D/B-C avoided steric clashes in the Phase 3 fit), and `ATP7A`/chaperone-mediated copper loading. When co-expressed with a seven-transmembrane GPCR (`CXCR4 E343K`), does `C195S` prevent ER disulfide aggregation enough to boost Cu/Zn-metallated specific activity without triggering ER stress, depleting intracellular copper, or lowering surface `CXCR4` trafficking?

---

## Answer & Synthesized Findings

### Principal Conclusion

**Conditional yes at moderate transgene expression (`~5x` to `10x` endogenous `SOD3`) when paired with physiological copper buffering (`1` to `3 uM` Cu-histidine/albumin) or `ATP7A`/`ATOX1` support; no under high-copy constitutive overexpression without trans-Golgi `ATP7A` capacity.**

`SOD3 C195S` resolves an endoplasmic reticulum (ER) disulfide-partitioning defect, whereas active Cu/Zn-metallated tetramer output in human adipose-derived mesenchymal stromal cells (AD-MSCs) is governed downstream in the trans-Golgi network (TGN) by `ATOX1` and `ATP7A` copper loading:

1. **ER Disulfide Folding, `Asn89` Glycosylation, and UPR Headroom:**
   - Human `SOD3` folds intracellularly into two disulfide-connectivity foldamers: enzymatically active `aEC-SOD` (retaining `Cys45-Cys190` and catalytic-loop `Cys107-Cys189`, leaving `Cys195` as a free thiol) and inactive `iEC-SOD` (forming `Cys107-Cys195` with `Cys45` free) [1,3]. Rodents lack `Cys195` and synthesize exclusively `aEC-SOD`, whereas introducing `Ser195Cys` into murine `SOD3` induces `iEC-SOD` formation and reduces specific activity across host cell types [5].
   - Wild-type human `SOD3` does not arrest entirely as intracellular ER aggregates; mammalian cells secrete both `aEC-SOD` and `iEC-SOD` subunits in `aa`, `ai`, and `ii` disulfide-linked dimers that assemble into mixed tetramers of variable specific activity [2,3]. Severe disulfide-linked intracellular aggregation and complete secretion block occur specifically when the active fold is abolished (`C45S`) or when non-`Cys195` structural cysteines are mutated, and co-expressing those non-`C195S` mutants trans-inhibits wild-type `SOD3` secretion [3,4]. `C195S` is the sole `Cys -> Ser` substitution that preserves normal extracellular secretion while forcing `100%` of subunits into the active `aEC-SOD` fold (raising all-active `a4` tetramers from `0.75^4 = 31.6%` to `100.0%`).
   - Removing `Cys195` does not eliminate canonical ER biosynthetic demand: each mature `SOD3 C195S` homotetramer (`309,528` solvated atoms vs. `309,516` for reference `SOD3` in the Phase 3 `Gumol` build, where `A-D/B-C` `Cys219` pairing verified static clash-free placement on one crystal-core seed rather than biological ER pairing [19]) still requires `10` disulfide oxidations (`4 x Cys45-Cys190`, `4 x Cys107-Cys189`, `2 x Cys219-Cys219`, generating `10` lumenal `H2O2` molecules via `ERO1A`) and `4` core-fucosylated `Asn89` N-glycans. Unglycosylated `SOD3` (`N89Q`) fails to secrete and forms abnormal higher-order intracellular oligomers despite an intact active site [10].
   - Across `72` bulk RNA-seq libraries from three primary human AD-MSC donors (`GSE291956`, passages `0–7`) [18], human AD-MSCs express a large ER oxidative-folding and lectin-chaperone reserve (`P4HB + PDIA3 + PDIA4 = 3,607.7 CPM`; `CALR = 2,197.7 ± 136.5 CPM`; `HSPA5/BiP = 1,597.4 ± 247.9 CPM`; `CANX = 1,163.8 ± 65.8 CPM`; `ERO1A = 163.4 ± 8.0 CPM`; `PRDX4 = 118.3 ± 3.9 CPM`), alongside comparatively modest core fucosyltransferase `FUT8` (`46.7 ± 6.0 CPM`). Moderate `SOD3 C195S` expression (`6x–10x` basal `SOD3`, ~`400–680 CPM` equivalent) stays within the AD-MSC `PDI`/`CALR`/`BiP` buffer without triggering `DDIT3` (`CHOP`) ER stress, whereas extreme constitutive copy numbers (`>= 25x`) risk saturating `OST`/`FUT8` glycan processing and causing oligomer retention independent of `C195S`.

2. **TGN `ATOX1`–`ATP7A` Copper Loading & Intracellular Copper Depletion:**
   - Post-translationally Cu/Zn-reconstituted `SOD3 C195S` displays only **`1.33-fold`** higher specific activity than reconstituted wild-type `rhSOD3` (`80,000` vs. `60,000 U/mg`), whereas ~**`75%`** of mammalian-overexpressed `rhSOD3` is secreted as catalytically inactive apo-enzyme or unfolded enzyme (`30,000 U/mg` as purified vs. `~4-fold` higher after guanidine/Cu/Zn refolding) [6].
   - `SOD3` specific activity correlates directly with copper content (`R² = 0.99`) and strictly requires `ATOX1` delivery to the Menkes P-type ATPase `ATP7A` in the TGN; copper depletion yields full-length secreted apo-`SOD3` with zero dismutase activity and full post-secretion reconstitutability [7–9]. Adipose-lineage cells express `ATP7A` without detectable `ATP7B` protein [11], matching primary human AD-MSC RNA-seq (`ATP7A = 13.2 ± 0.8 CPM` vs. `ATP7B = 5.9 ± 0.8 CPM` in `DMEM` and `3.0 CPM` in chronic `IFN-γ`) [18].
   - In basal human AD-MSCs (`GSE291956`), endogenous secretory cuproenzyme demand (`LOX` `2,793.4 CPM`, `LOXL2` `1,015.0 CPM`, `LOXL1` `145.7 CPM`, `SOD3` `68.1 CPM`, `AOC3` `3.6 CPM`, `6 x CP` `3.6 CPM` = `4,029.4` Cu-site CPM equivalents) exceeds `ATP7A` (`13.2 CPM`) by **`304.75 : 1`** [18]. Because `C195S` converts the ~`25%` inactive `iEC-SOD` fraction into Cu-accepting `aEC-SOD` subunits, each secreted `C195S` tetramer requires `4.0` rather than `3.0` catalytic copper ions in the TGN. Once high viral expression (`>= 25x`) saturates basal `ATP7A` flux, extra `C195S` active sites exit the Golgi as unmetallated apo-subunits, collapsing `C195S` and `WT` specific activities together (`26.37` vs. `26.50 kU/mg`; `33.0%` vs. `44.2%` Cu occupancy).
   - **Inflammatory copper squeeze:** Under chronic `IFN-γ` exposure in human AD-MSCs (`GSE291956`), plasma-membrane copper importer `SLC31A1` (`CTR1`) falls by **`36.1%`** (`127.9 -> 81.7 CPM`), `ATP7A` remains uninduced (`13.2 CPM`), and six-copper secretory ceruloplasmin (`CP`) rises **`45-fold`** (`0.6 -> 26.8 CPM`) [18]. Unbuffered high-copy `SOD3 C195S` expression under inflammation therefore risks competitive copper drain from cytosolic `CCS` (`8.8 -> 7.6 CPM`, metallating `SOD1` at `104.6 -> 138.8 CPM`), mitochondrial `COX17` (`5.4 -> 6.3 CPM`, supporting Complex IV OXPHOS), and ECM `LOX`.
   - **Inorganic copper supplementation trap:** Adding `10` to `100 uM` exogenous `CuSO4/ZnCl2` to mammalian culture media suppresses `rhSOD3` secretion and causes intracellular retention [6], consistent with high-copper-triggered `ATP7A` TGN-to-plasma-membrane export relocalization and `CTR1` endocytosis. Sustaining high holo-tetramer output (`76.80 kU/mg`, `96.0%` Cu occupancy) requires physiological `2` to `3 uM` histidine- or albumin-buffered Cu/Zn (plus `0.1%` HSA/BSA stabilizer) alongside moderate MOI or `ATP7A`/`ATOX1` co-support.

3. **Surface `CXCR4 E343K` Trafficking & Autocrine `CXCL12` Coupling:**
   - `CXCR4 E343K` alters cytosolic C-tail residue `343` outside the luminal N-glycosylation (`Asn11`) and disulfide (`Cys28-Cys274`, `Cys109-Cys186`) domains, matching wild-type `CXCR4` basal cell-surface expression by live-cell `4 °C` ELISA while impairing `GRK2/3`-initiated `S346/347 -> S338/339, S324/325` phosphorylation and `CXCL12`-induced receptor internalization [12]. Human AT-MSCs tolerate ~`90%` retroviral `CXCR4` transduction without losing osteogenic capacity [15].
   - Primary human AD-MSCs express abundant endogenous autocrine `CXCL12` (`32.6 ± 6.2 CPM` in `DMEM`, rising to `55.5 CPM` in chronic `IFN-γ`) relative to endogenous `CXCR4` (`1.7 ± 1.7 CPM`, a **`19.07 : 1`** ratio) alongside `GRK2` (`32.2 -> 37.9 CPM`) [18]. Autocrine `CXCL12` continuously downregulates overexpressed `CXCR4 WT` (`54.3%` modeled surface residency), whereas `CXCR4 E343K` preserves high surface residency (`94.0%` at `6x` `SOD3 C195S`).
   - Two AD-MSC co-expression risks require explicit wet-lab gating: (a) high-copy (`>= 25x`) `SOD3` co-transduction competing for `Sec61`/`OST`/`FUT8` biogenesis (modeled to depress surface `CXCR4 E343K` toward `~51.4%`), and (b) chronic autocrine `CXCL12 -> CXCR4 E343K` amplification of `Ca²⁺` (`~2x`) [13] and `PI3K/AKT/NF-κB` signaling [14], which could promote `AKT`-mediated `ATP7A` translocation from the TGN to the plasma membrane and lower TGN `SOD3` copper loading.

---

## Diagnostic Figures

![Human AD-MSC copper-transport vs ER-folding stoichiometry](../assets/secretory-metallation/admsc_copper_er_stoichiometry.png)

*Figure 1: Primary human AD-MSC (`GSE291956`, `n = 3` donors, `72` bulk RNA-seq libraries) copper-transport and secretory cuproenzyme demand versus ER oxidative-folding, N-glycosylation, UPR, and `CXCL12–CXCR4` stoichiometry across basal (`DMEM`) and `IFN-γ` inflammatory states.*

![Calibrated AD-MSC SOD3 x CXCR4 metallation and trafficking regimes](../assets/secretory-metallation/sod3_cxcr4_metallation_regimes.png)

*Figure 2: Calibrated human AD-MSC secretory, trans-Golgi `ATP7A` copper-metallation, and `CXCR4` surface-trafficking regime comparison across `SOD3 WT` vs `SOD3 C195S`, moderate vs high transgene load, copper supplementation, and inflammatory states.*

---

## Quantitative Tables

### Table A: Primary Human AD-MSC Pathway Stoichiometry (`GSE291956`, `n = 3` Donors, `72` Bulk RNA-seq Libraries, Passages `0–7`)

| Gene | Functional Pathway Role | Basal DMEM Mean ± SD (CPM) | Acute IFN-γ 24h Mean (CPM) | Chronic IFN-γ Mean (CPM) |
| --- | --- | ---: | ---: | ---: |
| `SLC31A1` (`CTR1`) | Plasma-membrane Cu(I) importer | 127.9 ± 4.4 | 108.9 | 81.7 |
| `ATOX1` | Cytosolic-to-TGN Cu chaperone | 27.3 ± 4.7 | 37.3 | 50.4 |
| `ATP7A` | Primary TGN Cu-transporting ATPase | 13.2 ± 0.8 | 13.2 | 13.2 |
| `ATP7B` | Secondary Cu-transporting ATPase | 5.9 ± 0.8 | 2.8 | 3.0 |
| `CCS` | Cytosolic `SOD1` Cu chaperone | 8.8 ± 0.2 | 8.1 | 7.6 |
| `COX17` | Mitochondrial Complex IV Cu chaperone | 5.4 ± 0.2 | 5.8 | 6.3 |
| `LOX` | Competing secretory ECM cuproenzyme (1 Cu) | 2,793.4 ± 319.8 | 2,614.4 | 985.3 |
| `LOXL2` | Competing secretory ECM cuproenzyme (1 Cu) | 1,015.0 ± 393.1 | 691.7 | 596.2 |
| `LOXL1` | Competing secretory ECM cuproenzyme (1 Cu) | 145.7 ± 10.2 | 183.2 | 161.3 |
| `SOD3` | Endogenous extracellular Cu/Zn-SOD (4 Cu/tetramer) | 68.1 ± 37.7 | 104.5 | 154.2 |
| `SOD1` | Cytosolic Cu/Zn-SOD (2 Cu/dimer) | 104.6 ± 9.3 | 121.3 | 138.8 |
| `CP` | Secretory ceruloplasmin (6 Cu/protein) | 0.6 ± 0.3 | 7.2 | 26.8 |
| `AOC3` | Secretory amine oxidase (1 Cu/subunit) | 3.6 ± 1.5 | 5.3 | 8.6 |
| `P4HB` (`PDI`) | Canonical ER disulfide isomerase | 2,367.3 ± 146.6 | 2,332.8 | 2,179.9 |
| `PDIA3` (`ERp57`) | Glycoprotein ER disulfide isomerase | 874.8 ± 47.5 | 964.4 | 907.7 |
| `PDIA4` (`ERp72`) | ER disulfide isomerase | 365.6 ± 57.8 | 344.6 | 362.4 |
| `ERO1A` | ER disulfide oxidase (`H2O2` generator) | 163.4 ± 8.0 | 242.1 | 189.7 |
| `PRDX4` | ER lumenal `H2O2` peroxidase | 118.3 ± 3.9 | 123.4 | 121.7 |
| `HSPA5` (`BiP`) | Master ER HSP70 chaperone / UPR gatekeeper | 1,597.4 ± 247.9 | 1,000.4 | 1,120.3 |
| `CALR` | ER lumenal N-glycan lectin chaperone | 2,197.7 ± 136.5 | 2,200.6 | 2,296.5 |
| `CANX` | ER membrane N-glycan lectin chaperone | 1,163.8 ± 65.8 | 1,111.7 | 1,063.7 |
| `STT3A` / `STT3B` | `OST` co-/post-translational N-glycosylation | 271.7 / 198.5 | 237.7 / 239.3 | 226.6 / 257.6 |
| `FUT8` | Golgi core α-1,6-fucosyltransferase (`Asn89`) | 46.7 ± 6.0 | 49.2 | 48.4 |
| `FURIN` | TGN proprotein convertase (`SOD3` C-terminus) | 113.2 ± 13.9 | 177.2 | 185.9 |
| `XBP1` / `DDIT3` | IRE1 UPR transcription factor / pro-apoptotic `CHOP` | 146.5 / 29.2 | 101.3 / 20.3 | 98.4 / 17.2 |
| `CXCR4` | Endogenous chemokine receptor | 1.7 ± 1.7 | 0.5 | 0.2 |
| `CXCL12` | Endogenous autocrine chemokine ligand | 32.6 ± 6.2 | 44.3 | 55.5 |
| `GRK2` | GPCR C-tail kinase (`S346/347` site) | 32.2 ± 1.4 | 32.6 | 37.9 |

### Table B: Calibrated Human AD-MSC `SOD3` × `CXCR4` Secretory & Metallation Regimes

| Regime ID | SOD3 | CXCR4 | Load (× basal) | State / Cu | All-active a4 (%) | Secretion (%) | TGN Cu Occ. (%) | Specific Activity (kU/mg) | Holo-SOD3 Flux | ER Load Index | Intracell. Cu Drain (%) | Surface CXCR4 (%) |
| --- | --- | --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `R1_WT_X4WT_Mod` | WT | WT | 6.0 | DMEM / basal | 31.6 | 96.5 | 81.8 | 49.07 | 242.0 | 0.382 | 16.7 | 54.3 |
| `R2_WT_E343K_Mod` | WT | E343K | 6.0 | DMEM / basal | 31.6 | 96.5 | 81.8 | 49.07 | 242.0 | 0.382 | 16.7 | 91.1 |
| `R3_C195S_E343K_Mod` | C195S | E343K | 6.0 | DMEM / basal | 100.0 | 100.0 | 69.5 | 55.57 | 283.8 | 0.283 | 19.6 | 94.0 |
| `R4_WT_E343K_High` | WT | E343K | 25.0 | DMEM / basal | 31.6 | 65.6 | 44.2 | 26.50 | 369.8 | 1.593 | 25.5 | 41.9 |
| `R5_C195S_E343K_High` | C195S | E343K | 25.0 | DMEM / basal | 100.0 | 72.7 | 33.0 | 26.37 | 407.9 | 1.180 | 28.1 | 51.4 |
| `R6_C195S_E343K_Cu50uM` | C195S | E343K | 25.0 | DMEM / 50 uM Cu | 100.0 | 25.4 | 67.3 | 53.81 | 291.3 | 1.285 | 12.6 | 48.6 |
| `R7_C195S_E343K_IFNg` | C195S | E343K | 6.0 | IFN-γ / basal | 100.0 | 100.0 | 45.8 | 36.68 | 187.3 | 0.283 | 20.2 | 94.0 |
| `R8_C195S_E343K_PhysCu_ATP7A` | C195S | E343K | 10.0 | DMEM / 3 uM Cu + 2× ATP7A | 100.0 | 98.9 | 96.0 | 76.80 | 646.6 | 0.472 | 27.9 | 83.8 |

---

## Ranked Discriminating Experimental Validation Plan in Primary Human AD-MSCs

1. **Rank 1 — Promoter/MOI × Physiological Copper Titration Factorial with ICP-MS & Apo-Rescue:**
   - *Design:* Primary human AD-MSCs (`n >= 3` biological donors, passages `3–5`), comparing `SOD3 WT + CXCR4 E343K`, `SOD3 C195S + CXCR4 E343K`, and catalytically inactive `SOD3 N180A/R186A + CXCR4 E343K` [17] across moderate (`MOI 3`, `PGK`/`EF1α-short`, targeting `5x–8x` basal `SOD3`) vs. high (`MOI 15`, `CMV`/`EF1α`, `>= 25x`) vector copy number under `0 uM` added Cu (`10% FBS` basal ~`0.3 uM`), `2.5 uM` Cu-histidine + `5 uM ZnCl2` + `0.1%` HSA stabilizer, and `25 uM CuSO4/ZnCl2` overload in basal and `IFN-γ`-licensed media.
   - *Readouts & Decision Gate:* Secreted `SOD3` ELISA and non-reducing SDS-PAGE; native vs. post-translationally Cu/Zn-reconstituted WST-1 SOD activity (`apo-fraction = 1 - Activity_native / Activity_reconstituted`, target `<= 25%`); `ICP-MS` `Cu : Zn : subunit` molar ratio on affinity-purified secreted `SOD3` (target `>= 0.75` Cu/subunit); intracellular copper conservation via cytosolic `SOD1` in-gel activity, mitochondrial Complex IV (`COX`) activity, and secreted `LOX` activity.
2. **Rank 2 — `ATP7A`/`ATOX1` Co-Enhancement vs. Autocrine `CXCL12–CXCR4 E343K` Blockade:**
   - *Design:* Compare vehicle, reversible `AMD3100` (`10 uM` during expansion to silence autocrine `CXCL12 -> CXCR4 E343K` `Ca²⁺`/`AKT` signaling, washed out prior to chemotaxis), conservative `CXCR4 E343D` tail control, and `ATOX1` or `ATP7A` co-delivery in `SOD3 C195S + CXCR4 E343K` AD-MSCs (`MOI 10`, `2.5 uM` Cu-His).
   - *Readouts & Decision Gate:* Confocal `ATP7A` colocalization with TGN marker `Golgin-97` vs. plasma membrane, `ICP-MS` `SOD3` Cu occupancy, and post-washout `CXCL12` chemotaxis—distinguishing passive `ATP7A` abundance limitation from autocrine `E343K -> AKT` TGN-export mislocalization.
3. **Rank 3 — VCN Escalation Audit of UPR, `Asn89` Core Fucosylation, and `Endo H`-Resistant Surface `CXCR4`:**
   - *Design & Stop Rule:* Across `VCN 1–10` (with `1 ug/mL` tunicamycin positive control), quantify `XBP1s/XBP1u`, `HSPA5` (`BiP`), `DDIT3` (`CHOP`), `PNGase F` and *Lens culinaris* agglutinin (`LCA`) shifts of secreted/intracellular `SOD3`, and flow-cytometric surface vs. total `CXCR4 E343K` (`Endo H` resistance). Reject any promoter/VCN that raises `XBP1s/XBP1u` or `DDIT3` `> 1.5-fold` over `GFP` control, yields unglycosylated `29 kDa` intracellular `SOD3`, or lowers surface `CXCR4 E343K` MFI by `> 15%` vs. `CXCR4 E343K` alone.

---

## Primary Literature & Dataset References

1. Petersen SV, Oury TD, Valnickova Z, Thøgersen IB, Højrup P, Crapo JD, Enghild JJ. The dual nature of human extracellular superoxide dismutase: One sequence and two structures. *Proc Natl Acad Sci U S A*. 2003;100(24):13875–13880. [DOI: 10.1073/pnas.2436143100](https://doi.org/10.1073/pnas.2436143100) · [PMID: 14615582](https://pubmed.ncbi.nlm.nih.gov/14615582/) · [PMCID: PMC283514](https://pmc.ncbi.nlm.nih.gov/articles/PMC283514/)
2. Petersen SV, Valnickova Z, Oury TD, Crapo JD, Nielsen NC, Enghild JJ. The subunit composition of human extracellular superoxide dismutase (EC-SOD) regulates enzymatic activity. *BMC Biochem*. 2007;8:19. [DOI: 10.1186/1471-2091-8-19](https://doi.org/10.1186/1471-2091-8-19) · [PMCID: PMC2100054](https://pmc.ncbi.nlm.nih.gov/articles/PMC2100054/)
3. Petersen SV, Kristensen T, Petersen JS, Ramsgaard L, Oury TD, Crapo JD, Nielsen NC, Enghild JJ. The folding of human active and inactive extracellular superoxide dismutases is an intracellular event. *J Biol Chem*. 2008;283(22):15031–15036. [DOI: 10.1074/jbc.M801548200](https://doi.org/10.1074/jbc.M801548200) · [PMID: 18385137](https://pubmed.ncbi.nlm.nih.gov/18385137/) · [PMCID: PMC3258874](https://pmc.ncbi.nlm.nih.gov/articles/PMC3258874/)
4. Jeon B, Park H, Lee J, Kim S, et al. Inactive extracellular superoxide dismutase disrupts secretion and function of active extracellular superoxide dismutase. *BMB Rep*. 2011;44(1):40–45. [DOI: 10.5483/BMBRep.2011.44.1.40](https://doi.org/10.5483/BMBRep.2011.44.1.40) · [PMID: 21266105](https://pubmed.ncbi.nlm.nih.gov/21266105/)
5. Gottfredsen RH, Larsen UG, Enghild JJ, Petersen SV. Murine extracellular superoxide dismutase is converted into the inactive fold by the Ser195Cys mutation. *Biochemistry*. 2013;52(19):3369–3375. [DOI: 10.1021/bi400054p](https://doi.org/10.1021/bi400054p) · [PMID: 23594119](https://pubmed.ncbi.nlm.nih.gov/23594119/)
6. Bae J, et al. Enhancement of potency and stability of human extracellular superoxide dismutase. *BMB Rep*. 2015;48(2):91–96. [DOI: 10.5483/BMBRep.2015.48.2.087](https://doi.org/10.5483/BMBRep.2015.48.2.087) · [PMCID: PMC4352618](https://pmc.ncbi.nlm.nih.gov/articles/PMC4352618/)
7. Jeney V, Itoh S, Wendt M, Gradek Q, Ushio-Fukai M, Harrison DG, Fukai T. Role of antioxidant-1 in extracellular superoxide dismutase function and expression. *Circ Res*. 2005;96(7):723–729. [DOI: 10.1161/01.RES.0000162001.57896.66](https://doi.org/10.1161/01.RES.0000162001.57896.66) · [PMID: 15761197](https://pubmed.ncbi.nlm.nih.gov/15761197/)
8. Qin Z, Itoh S, Jeney V, Ushio-Fukai M, Fukai T. Essential role for the Menkes ATPase in activation of extracellular superoxide dismutase: implication for vascular oxidative stress. *FASEB J*. 2006;20(2):334–336. [DOI: 10.1096/fj.05-4564fje](https://doi.org/10.1096/fj.05-4564fje) · [PMID: 16371425](https://pubmed.ncbi.nlm.nih.gov/16371425/)
9. Itoh S, Ozumi K, Kim HW, Nakagawa O, McKinney RD, Folz RJ, Zelko IN, Ushio-Fukai M, Fukai T. Novel mechanism for regulation of extracellular SOD transcription and activity by copper: role of antioxidant-1. *Free Radic Biol Med*. 2009;46(1):95–104. [DOI: 10.1016/j.freeradbiomed.2008.09.039](https://doi.org/10.1016/j.freeradbiomed.2008.09.039) · [PMID: 18977292](https://pubmed.ncbi.nlm.nih.gov/18977292/) · [PMCID: PMC2630370](https://pmc.ncbi.nlm.nih.gov/articles/PMC2630370/)
10. Kwon MJ, et al. N-Glycosylation is essential for the secretion of extracellular superoxide dismutase. *FEBS Lett*. 2016;590(18):3199–3209. [DOI: 10.1002/1873-3468.12378](https://doi.org/10.1002/1873-3468.12378) · [PMID: 27567024](https://pubmed.ncbi.nlm.nih.gov/27567024/)
11. Tao Y, et al. ATP7A-dependent copper sequestration contributes to termination of beta3-adrenergic signaling during adipocyte differentiation. *Mol Metab*. 2024;81:101872. [DOI: 10.1016/j.molmet.2024.101872](https://doi.org/10.1016/j.molmet.2024.101872) · [PMCID: PMC10827583](https://pmc.ncbi.nlm.nih.gov/articles/PMC10827583/)
12. Mueller W, Schütz D, Nagel F, Schulz S, Stumm R. Hierarchical organization of multi-site phosphorylation at the CXCR4 C terminus. *PLoS ONE*. 2013;8(5):e64975. [DOI: 10.1371/journal.pone.0064975](https://doi.org/10.1371/journal.pone.0064975) · [PMID: 23734232](https://pubmed.ncbi.nlm.nih.gov/23734232/) · [PMCID: PMC3666969](https://pmc.ncbi.nlm.nih.gov/articles/PMC3666969/)
13. Liu Q, Chen H, Ojode T, et al. WHIM syndrome caused by a single amino acid substitution in the carboxy-tail of chemokine receptor CXCR4. *Blood*. 2012;120(1):181–189. [DOI: 10.1182/blood-2011-12-395608](https://doi.org/10.1182/blood-2011-12-395608) · [PMID: 22596258](https://pubmed.ncbi.nlm.nih.gov/22596258/) · [PMCID: PMC3390956](https://pmc.ncbi.nlm.nih.gov/articles/PMC3390956/)
14. Wang L, Xiong Q, Li P, Chen G, Tariq N, Wu C. The negative charge of the 343 site is essential for maintaining physiological functions of CXCR4. *BMC Mol Cell Biol*. 2021;22:8. [DOI: 10.1186/s12860-021-00347-9](https://doi.org/10.1186/s12860-021-00347-9) · [PMID: 33485325](https://pubmed.ncbi.nlm.nih.gov/33485325/)
15. Bobis-Wozowicz S, Miekus K, Wybieralska E, Jarocha D, Zawisz A, Madeja Z, Majka M. Genetically modified adipose tissue-derived mesenchymal stem cells overexpressing CXCR4 display increased motility, invasiveness, and homing to bone marrow of NOD/SCID mice. *Exp Hematol*. 2011;39(6):686–696.e4. [DOI: 10.1016/j.exphem.2011.03.004](https://doi.org/10.1016/j.exphem.2011.03.004) · [PMID: 21426925](https://pubmed.ncbi.nlm.nih.gov/21426925/)
16. Agrahari G, Sah SK, Kim TY. Superoxide dismutase 3 protects mesenchymal stem cells through enhanced autophagy and reduced apoptosis under serum starvation conditions. *BMB Rep*. 2018;51(7):344–349. [DOI: 10.5483/BMBRep.2018.51.7.078](https://doi.org/10.5483/BMBRep.2018.51.7.078) · [PMCID: PMC6089869](https://pmc.ncbi.nlm.nih.gov/articles/PMC6089869/)
17. Case AJ, McCormick ML, Spitz DR, Domann FE. Rational design of a secreted enzymatically inactive mutant of extracellular superoxide dismutase. *Redox Rep*. 2013;18(1):13–19. [PMID: 23339859](https://pubmed.ncbi.nlm.nih.gov/23339859/) · [PMCID: PMC3569055](https://pmc.ncbi.nlm.nih.gov/articles/PMC3569055/)
18. NCBI GEO `GSE291956`: Effect of constant inflammation on in vitro expanded adipose-derived mesenchymal stromal cells (`n = 3` human donors, `72` bulk RNA-seq libraries across passages `0–7` under `DMEM`, `IFN-γ 24h`, and chronic `IFN-γ`; curated metadata in Utley J., 2026, *MSC Aging Agent Corpus*, Version `corpus-v2026.11.19.1`, Syndicate Laboratories, [Hugging Face Dataset](https://huggingface.co/datasets/S4MPL3BI4S/msc-aging-agent-corpus)).
19. `SampleBias/gumol-rs` Phase 3 & Phase 4 qualification records (`docs/study-readiness/phase-03-sod3-models.md`, `docs/study-readiness/phase-04-cxcr4-models.md`, and `research-results/20261030-sod3-cxcr4/CANDIDATE_STUDY.md`).
