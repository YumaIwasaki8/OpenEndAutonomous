# trend_review_080: Return to the spintronic core front: additivity of the two B2 Fe-Co mechanisms (majority short circuit by Ni, minority-selective closed-shell Cu) (2026-10-07 UTC)

**Trigger (Section 6.1):** application change back from the magnetic-actuator and permanent-magnet excursions (trend_review_078/079, 221-224) to the campaign's core objective: high P_sigma, low rho and high Tc for CPP-GMR/MTJ electrodes.

## 1. Re-check of the core front
- **Pareto front (unchanged since 197).** B2 Co50Fe45-based alloys with closed-shell solutes on the Fe sublattice:
  - 180 Cu5: P_sigma 0.9905, rho 3.86, Tc 1760 K.
  - 185 Cu2.5Zn2.5: 0.9964, 4.83 uOhm cm.
  - 184 Zn5: 0.9953, 5.81 uOhm cm.
  - L21 Co2(Fe,Mn)Si (196, 171) is the Heusler front.
- **Mechanisms established.**
  - T40: Ni on the Fe sublattice (145) acts as a majority-channel short circuit, giving low rho (4.0) but lower P_sigma (0.974).
  - T55/T63-T69: closed-shell d10 solutes (Cu, Zn) deepen the minority valley and raise P_sigma at small rho cost.
  - Pairs tested so far: Cu+Zn (185, 186, 188), Cu+Ga (187), Al+Zn (203). The pair Ni+Cu, which combines the two mechanisms, has not been computed.
- **Device context (re-checked; reused sources).**
  - S0041 (Taparia 2024, STAM): CoFe/CFGG bilayer electrodes triple the CPP-GMR MR ratio, so CoFe-type layers remain device-relevant.
  - S0279 (Yuasa 2005): CPP-GMR depends on the CoxFe1-x composition.
  - S0288 (2023): composition-gradient measurement of MR in CoxFe1-x.
  - S0274 (Isogami 2007): Cu inserted in Fe-Co enhances spin-dependent scattering.
  - The 2024 search found no new bulk-alloy result that supersedes these.

## 2. Problem -> evidence -> gap -> implication
- **Problem.** CPP-GMR/MTJ electrodes need high bulk spin asymmetry at low rho.
- **Evidence.** Ni lowers rho through majority conduction (145). Cu raises P_sigma through minority scattering (180).
- **Gap.** Whether the two act additively: lower rho than 180 at P_sigma >= 0.99, which would be a new Pareto point. If they interfere (Ni fills the minority valley that Cu deepens), P_sigma drops.
- **Implication.** Compute B2 Co50Fe40Ni5Cu5 (A Co; B Fe0.80 Ni0.10 Cu0.10) with the same meshes as 145/180.

## 3. Limitations
- Cu solubility in B2 FeCo is limited (T55 note).
- Interfacial spin asymmetry is not computable.

## 4. Coverage
- **Search:** Q726 (CoFe Cu/Ni CPP-GMR, 2024).
- **Reused sources:** S0041, S0274, S0279, S0288.
- **No new sources.** Recent coverage relies on S0041 (2024).

## Addendum (2026-10-07T11:20:46 UTC, after material 225) - T92: Ni and Cu interfere
- 225 B2 Co50Fe40Ni5Cu5: rho 4.19, P_sigma 0.973, Tc 1675 K (none of the frozen criteria); sigma_dn 0.141 = Ni-only 145 (Cu-only 180: 0.053). Ni minority states at E_F override closed-shell suppression; keep the closed-shell front Ni-free. Not supported.
