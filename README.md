# Spin-polarized neutron matter with Δ-full chiral potentials

Results of a Brueckner–Hartree–Fock (BHF) study of spin-polarized pure neutron matter
with the four local chiral Norfolk potentials **NV2-Ia, Ib, IIa, IIb**, which include
explicit Δ(1232) degrees of freedom.

> **Status:** article in preparation. This repository contains the figures and the
> numbers behind them. The BHF code will be released together with the article.

At zero temperature, for densities ρ = 0.10–0.365 fm⁻³ (up to about twice nuclear
saturation density) and spin polarization Δ = (ρ↑ − ρ↓)/ρ from 0 to 1, the calculation gives:

- the energy per particle and its kinetic and potential parts
- the single-particle potentials and effective masses of the spin-up and spin-down neutrons
- the contribution of each partial wave to the potential energy
- the spin-symmetry energy and the spin susceptibility χ/χ_F

**Main result:** the spin susceptibility stays finite and decreases with density for all four
potentials (χ/χ_F ≈ 0.34–0.48), so there is no ferromagnetic instability in this range.

![Spin susceptibility](previews/fig8_susceptibility.png)

## The potentials

| Model | R_L (fm) | R_S (fm) | Fit up to (MeV) |
|---|---|---|---|
| Ia | 1.2 | 0.8 | 125 |
| Ib | 1.0 | 0.7 | 125 |
| IIa | 1.2 | 0.8 | 200 |
| IIb | 1.0 | 0.7 | 200 |

Only two-body forces are included, with partial waves up to J = 8.

## Figures

The PDFs in [`figures/`](figures) are the article figures. PNG previews are in [`previews/`](previews).

| # | Figure | Content |
|---|---|---|
| 1 | [Energies vs Δ (Ia)](figures/fig1_Ia_energies_all_delta.pdf) | T/A, V/A and E/A vs ρ for all Δ |
| 2 | [Partial waves vs Δ (Ia)](figures/fig2_Ia_partial_waves_all_delta.pdf) | the six largest partial-wave contributions vs ρ, all Δ |
| 3 | [Effective mass (Ia)](figures/fig3_Ia_effective_mass.pdf) | m*/m of ↑ and ↓ neutrons, Δ = 0, 0.5, 1 |
| 4 | [Single-particle potential (Ia)](figures/fig4_Ia_single_particle_potential.pdf) | U(k) of ↑ and ↓ neutrons at ρ = 0.17 fm⁻³ |
| 5 | [Potential energy](figures/fig5_potential_energy.pdf) | V/A vs ρ at Δ = 0 and 1, four potentials |
| 6 | [Spin-symmetry energy](figures/fig6_spin_symmetry_energy.pdf) | E/A(Δ=1) − E/A(Δ=0) vs ρ, four potentials |
| 7 | [Partial waves vs Δ](figures/fig7_partial_waves_vs_delta.pdf) | six main partial waves vs Δ at ρ = 0.17 fm⁻³, four potentials |
| 8 | [Spin susceptibility](figures/fig8_susceptibility.pdf) | χ/χ_F vs ρ, four potentials |

<p>
  <img src="previews/fig1_Ia_energies_all_delta.png" width="100%">
</p>
<p>
  <img src="previews/fig6_spin_symmetry_energy.png" width="49%">
  <img src="previews/fig3_Ia_effective_mass.png" width="49%">
</p>

## Data

The CSV files in [`tables/`](tables) contain the numbers behind the figures.

- **`<model>_bulk.csv`** (Ia, Ib, IIa, IIb), one row per (Δ, ρ): `Delta`, `rho_fm-3`,
  `T/A_MeV`, `V/A_MeV`, `E/A_MeV`, `m*/m_up`, `m*/m_down` and the partial-wave
  contributions `V/A_<channel>_MeV` for ³P₁, ³P₂, ¹S₀, ³F₃, ¹D₂, ³P₀.
- **`susceptibility.csv`**, one row per ρ: `chi/chi_F_<model>` and the spin-symmetry
  energy `S_sigma_<model>_MeV` for each potential.

Energies are in MeV and densities in fm⁻³.

## Notes

- The BHF calculations converge to 0.1 MeV, which causes small kinks in χ/χ_F
  (Ib, ρ ≈ 0.33–0.35 fm⁻³) and small wiggles in m*.
- m*↓ at Δ = 0.9 is noisy, because k_F↓ is very small there.

## Related

- **[NSmatter](https://github.com/Alessio-Paradisi/NSmatter)**: variational Monte Carlo
  with the same interactions, to compare the two many-body methods Hamiltonian by Hamiltonian.
- Author: [Alessio Paradisi](https://alessio-paradisi.github.io)

Please contact the author before reusing these results until the article is published.
