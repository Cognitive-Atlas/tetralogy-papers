# Foundation (E1) & Emergence (E2) Research Programme — Preprint Archive (`v1.0`)

**Author:** Fabien Déchery ([ORCID 0009-0004-3609-4683](https://orcid.org/0009-0004-3609-4683), Cognitive Atlas, France)  
**Release:** `v1.0` (`2027-01-01`) · **License:** `CC BY-NC-ND 4.0` (aligned with [HAL](https://hal.science/))

> **Reading Guide:** Download [**`Programme_Overview_E1_E2.pdf`**](Programme_Overview_E1_E2.pdf) for the full self-contained architectural overview of the **21 core articles** (`E1-I..VI` and `E2-0..XIV`), or use [`programme_index.json`](programme_index.json) and [`llms.txt`](llms.txt) for machine-readable navigation. Generic HAL links (`https://hal.science/hal-XXXXXXX`) resolve automatically to the latest moderated archival version (recent revisions submitted Dec 2026 / Jan 2027 are mirrored directly here in their latest certified PDF form while HAL moderation completes).

---

## Companion Open-Source Repositories (`MIT` License)

| Repository | Scope | Verification / Content |
|:---|:---|:---|
| [**`Cognitive-Atlas/tetralogy-lean4`**](https://github.com/Cognitive-Atlas/tetralogy-lean4) | `20/21` articles (`E1-I..VI` + `E2-0..V, VII..XIV`) | **Zero-Mathlib** Lean 4 (`v4.36.0-rc2`): `129` files, `14,200` non-blank lines, `752` `thm+lem`, **`459` `#print axioms`**, `0` custom axioms, `0 sorry` (`python3 verify_all.py`) |
| [**`Cognitive-Atlas/yang-mills-mass-gap-lean4`**](https://github.com/Cognitive-Atlas/yang-mills-mass-gap-lean4) | `E2-VI-A` (Conditional Mass Gap) | Isolated **Mathlib** Lean 4 (`v4.36.0-rc2`): `61` active modules, `11,689` non-blank lines, `232` declarations, **`142` `#print axioms`**, `11` explicitly isolated custom axioms, `0 sorry` |
| [**`Cognitive-Atlas/nuclear-soliton-chart`**](https://github.com/Cognitive-Atlas/nuclear-soliton-chart) | `E2-IX..XII` (Nuclear Chart & Solvers) | Locked zero-fit `BTIR_280 v4` dataset (`706` even–even + `116` odd-A + `24` odd–odd nuclei, causal TOV EOS) + clean-room Python solvers + SHA-256 verification suite |

---

## Architectural Logic (`E1 -> E2`, Strictly Acyclic)

The programme separates two distinct questions:
1. **Foundation Programme (`E1`, 6 articles):** *Why* do quantum and relativistic formalisms take their mathematical form? Starting from Bell/Kochen–Specker, `E1` separates the continuous nonlinear substrate ($\mathcal{G}$) from linear Hilbert syntax ($\mathcal{D}$) forced by bounded physical probes via spectral screening ($\Pi : \mathcal{G} \to \mathcal{D}$).
2. **Emergence Programme (`E2`, 15 core articles — written strictly in standard mathematical physics):** *How much* microscopic physics—baryons, gauge algebra, conditional Yang–Mills mass gap, finite nuclei ($A = 2\text{--}310$), solitonic atoms, two-loop gauge matching, and strictly 4D flavor/CP structure—emerges quantitatively from self-trapped topological solitons and their Dirac heat kernel $K(\tau)$?

### Programme I — Foundation (`E1-I..VI`, `6` Articles)

<p align="center">
  <img src="figures/Figure_1_Foundation_Programme.png" alt="Foundation Programme E1 Architecture" width="760">
</p>

| ID | Canonical Title | PDF / SM | HAL Archive | Lean 4 (`#ax`) | Explicit Open Frontier |
|:---|:---|:---:|:---:|:---:|:---|
| **E1-I** | *The Objectivity Triad — A Structural Replacement for the Classical Template* | [PDF (31p)](papers/E1/E1-I/E1-I_Objectivity_Triad.pdf) | [hal-05854378](https://hal.science/hal-05854378) | [26 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_I_ObjectivityTriad) | Dynamical mechanism for localization deferred to E1-II; operational QFT axioms to E1-III. |
| **E1-II** | *From Robustness to Stabilization: Why the Physical World Requires Nonlinear Dynamics* | [PDF (25p)](papers/E1/E1-II/E1-II_Structural_Stability.pdf) | [hal-05854377](https://hal.science/hal-05854377) | [27 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_II_StructuralStability) | Explicit 23-family classification deferred to E2-0; smooth 3+1D Double Solution to E1-VI. |
| **E1-III** | *Ontological Constraints on Epistemic Syntax: How Bounded Physical Access Shapes Quantum and Relativistic Axioms* | [PDF (40p)](papers/E1/E1-III/E1-III_Wightman_From_Axioms.pdf) | [hal-05854375](https://hal.science/hal-05854375) | [31 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_III_ProbeAxioms) | Explicitly separates operational syntax closure from dynamical postulates (curvature, Yang-Mills gap). |
| **E1-IV** | *Screening as Syntactic Limitation: Nine Puzzles of Quantum Mechanics from a Single Hilbert-Space Constraint* | [PDF (31p)](papers/E1/E1-IV/E1-IV_Screening_Nine_Phenomena.pdf) | [hal-05855760](https://hal.science/hal-05855760) | [24 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_IV_Screening) | Quantitative proper-time truncation anatomy developed in E2-VIII. |
| **E1-V** | *The Incompatibility of Quantum and Gravitational Formalisms: Why Quantum Gravity is a Category Error* | [PDF (33p)](papers/E1/E1-V/E1-V_QG_Category_Error.pdf) | [hal-05857958](https://hal.science/hal-05857958) | [18 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_V_QGCategoryError) | Consistent with perturbative fixed-background O(hbar G) EFT; macroscopic gravity dynamics lie outside E1. |
| **E1-VI** | *A Solitonic Architecture for de Broglie's Double Solution: The Self-Consistent Soliton as Physical u-Wave* | [PDF (39p)](papers/E1/E1-VI/E1-VI_Double_Solution.pdf) | [hal-05858028](https://hal.science/hal-05858028) | [21 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_VI_DoubleSolution) | (3+1)D Born equilibration and nonlocal Bell violation (S > 2) remain open. |

---

### Programme II — Emergence (`E2-0..XIV`, `15` Core Articles)

<p align="center">
  <img src="figures/Figure_2_Emergence_E1_E2.png" alt="Emergence Programme E2 Architecture" width="760">
</p>

| ID | Canonical Title | PDF / SM | HAL Archive | Lean 4 (`#ax`) | Explicit Open Frontier |
|:---|:---|:---:|:---:|:---:|:---|
| **E2-0** | *Structural Stabilization and Spectral Truncation in Nonlinear Wave Models* | [PDF (25p)](papers/E2/E2-0/E2-0_Structural_Stabilization.pdf) · [SM (19p)](papers/E2/E2-0/E2-0_SM.pdf) | [hal-05787457](https://hal.science/hal-05787457) | [14 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_0_StructuralStabilization) | Extension from (1+1)D proof-of-concept to (3+1)D baryons handled in E2-I..IV. |
| **E2-I** | *Spectral Emergence from Topological Solitons: A Unified Equivariant Quantization Framework for Flavor and Isospin Multiplets* | [PDF (25p)](papers/E2/E2-I/E2-I_Spectral_Emergence.pdf) · [SM (19p)](papers/E2/E2-I/E2-I_SM.pdf) | [hal-05751208](https://hal.science/hal-05751208) | [14 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_I_SpectralEmergence) | Moduli topology filters global multiplets; local gauge dynamics derived in E2-V. |
| **E2-II** | *Emergent Chirality from Radiative Pseudoscalar Generation in Nonlinear Spinor Solitons* | [PDF (20p)](papers/E2/E2-II/E2-II_Emergent_Chirality.pdf) · [SM (15p)](papers/E2/E2-II/E2-II_SM.pdf) | [hal-05751216](https://hal.science/hal-05751216) | [12 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_II_EmergentChirality) | 3+1D chiral soliton observables computed in E2-III. |
| **E2-III** | *Baryon Observables as Projections of a Single Heat Kernel* | [PDF (25p)](papers/E2/E2-III/E2-III_Baryon_Observables.pdf) · [SM (30p)](papers/E2/E2-III/E2-III_SM.pdf) | [hal-05751221](https://hal.science/hal-05751221) | [11 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_III_BaryonObservables) | Exposes ordered UV-to-IR deficit hierarchy analyzed further in E2-VIII. |
| **E2-IV** | *Self-Consistency of the Chiral Soliton: The Heat Kernel Constrains the Lagrangian* | [PDF (22p)](papers/E2/E2-IV/E2-IV_Self_Consistency.pdf) · [SM (13p)](papers/E2/E2-IV/E2-IV_SM.pdf) | [hal-05787614](https://hal.science/hal-05787614) | [10 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_IV_SelfConsistency) | Physical-m_pi vector-meson stabilization remains an open multi-body frontier. |
| **E2-V** | *From Spectrum to Action: How the Heat Kernel Generates the Standard Model* | [PDF (28p)](papers/E2/E2-V/E2-V_Emergent_Lagrangian.pdf) · [SM (36p)](papers/E2/E2-V/E2-V_SM.pdf) | [hal-05793301](https://hal.science/hal-05793301) | [13 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_V_EmergentLagrangian) | Three-stage Higgs mass audit is conditional on singlet portal lambda_Hsigma*. |
| **E2-VI-A** | *Spectral Mass Gap in Self-Consistent Soliton Backgrounds: Emergence, Classification and Spectral Truncation* | [PDF (51p)](papers/E2/E2-VI-A/E2-VI_Mass_Gap.pdf) · [SM1 (40p)](papers/E2/E2-VI-A/E2-VI_SM.pdf) · [SM2 (38p)](papers/E2/E2-VI-A/E2-VI_SM2_Lean.pdf) | [hal-05793310](https://hal.science/hal-05793310) | [142 `#ax` (Mathlib)](https://github.com/Cognitive-Atlas/yang-mills-mass-gap-lean4) | Unconditional continuum Yang-Mills closure of (H_cont, H_vec, H_ps) remains explicitly open. |
| **E2-VII** | *Nucleon and Antinucleon Identity and Asymmetry from Emergent Isorotation: CPT Spectral Anatomy of the Chiral Soliton* | [PDF (25p)](papers/E2/E2-VII/E2-VII_Nucleon_Identity.pdf) · [SM (28p)](papers/E2/E2-VII/E2-VII_SM.pdf) | [hal-05793312](https://hal.science/hal-05793312) | [11 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_VII_NucleonIdentity) | Cottingham electromagnetic shift uses external central input (-0.76 MeV). |
| **E2-VIII** | *Spectral Truncation Anatomy of the Heat Kernel: From One-Body Projections to Multi-Body Spectral Content* | [PDF (34p)](papers/E2/E2-VIII/E2-VIII_Spectral_Truncation_Anatomy.pdf) · [SM (54p)](papers/E2/E2-VIII/E2-VIII_SM.pdf) | [hal-05841411](https://hal.science/hal-05841411) | [10 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_VIII_ScreeningAnatomy) | Multi-body Class C/D mesonic corrections deferred to Act V. |
| **E2-IX** | *From Yang--Mills Gradient Flow to Chiral Solitons: Koopman Linearization and Multi-Scale Spectral Emergence* | [PDF (26p)](papers/E2/E2-IX/E2-IX_YM_Unification.pdf) · [SM (27p)](papers/E2/E2-IX/E2-IX_SM.pdf) | [hal-05900992](https://hal.science/hal-05900992) | [20 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_IX_YMUnification) | Full non-perturbative multi-instanton liquid beyond Q = 2 remains open. |
| **E2-X** | *Multi-Baryon Solitons: Atiyah--Hitchin Moduli, Nucleon--Nucleon Dynamics, and Dense Nuclear Matter* | [PDF (43p)](papers/E2/E2-X/E2-X_Multi_Baryon.pdf) · [SM (53p)](papers/E2/E2-X/E2-X_SM.pdf) | [hal-05900993](https://hal.science/hal-05900993) | [39 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_X_MultiBaryon) | Residual B=1 truncation on E_d/a_s and explicit 3N SRG for 3H/4He. |
| **E2-XI** | *Global Nuclear Structure from a Single-Scale Chiral-Soliton Interaction* | [PDF (44p)](papers/E2/E2-XI/E2-XI_Nuclear_Structure.pdf) · [SM (79p)](papers/E2/E2-XI/E2-XI_SM.pdf) | [hal-05900994](https://hal.science/hal-05900994) | [47 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XI_NuclearStructure) | Light nuclei (12 <= A < 60), 56/78Ni softness, and 26O drip line. |
| **E2-XII** | *Point-Like Leptons and Solitonic Atomic Spectra from Four-Dimensional Yang--Mills Topology* | [PDF (31p)](papers/E2/E2-XII/E2-XII_Unified_Atom.pdf) · [SM (15p)](papers/E2/E2-XII/E2-XII_SM.pdf) | [hal-05897175](https://hal.science/hal-05897175) | [22 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XII_UnifiedAtom) | Vector-meson dressing of r_E^p (0.890 vs 0.841 fm). |
| **E2-XIII** | *Peter--Weyl Gauge Matching, Proton Stability, and Flavor Bounds from Nonlinear SU(2) Yang--Mills* | [PDF (35p)](papers/E2/E2-XIII/E2-XIII_SM_Closure.pdf) · [SM (16p)](papers/E2/E2-XIII/E2-XIII_SM.pdf) | [hal-05897174](https://hal.science/hal-05897174) | [30 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XIII_SMClosure) | T^2 surrogate and quark fine-tuning directly addressed in E2-XIV. |
| **E2-XIV** | *Flavor and CP Violation in Strictly Four Dimensions: Modular No-Go Theorems and Collective Hopf-Sphere Unification* | [PDF (37p)](papers/E2/E2-XIV/E2-XIV_FourD_Flavor_Hopf.pdf) · [SM (11p)](papers/E2/E2-XIV/E2-XIV_SM.pdf) | [hal-05928423](https://hal.science/hal-05928423) | [37 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XIV_FlavorHopfUnification) | Branch III Strong CP (bar_theta = -2.07 rad, axion req.), 6-edge Yukawa origin, N_g = 3 input. |

---

## Verification & Open-Science Scope

- **Total Archive (`v1.0`):** `21` core articles (`37` PDFs + `Programme_Overview_E1_E2.pdf`, `~38 MB`), `190` active Lean 4 `.lean` files, `25,889` non-blank lines, `984` `thm+lem`, `601` `#print axioms`, `0 sorry`, `0 native_decide`.
- **Epistemic Discipline:** Every manuscript states its assumptions, negative controls, and explicit open boundaries (summarized in the rightmost column above and formalized in `OpenFrontiers.lean`).
- **Forthcoming Releases:** Subsequent companion works (constructive Yang–Mills mass-gap companions and downstream macroscopic programmes) will be released upon archival deposit.
