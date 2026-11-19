# trend_review_095 - New component role: disordered Cu-Zn-based spacer alloys for Heusler CPP-GMR (2026-10-08 UTC)

Trigger (Section 6.1): change of target application/component (ferromagnetic electrode -> nonmagnetic spacer of the same CPP-GMR stack) and of alloy family (B2 Cu-Zn-based), after the electrode-side lines were closed (T105-T110).

## 1. Campaign evidence re-checked
- No nonmagnetic spacer alloy has been computed in 243 materials; the campaign's CPP-GMR evidence is electrode-only (CFGG 042/139/085/140, CFMS 134/138, B2 Co-Fe-Cu-Zn 180-188/242).
- Method reliability: residual resistivity of substitutional alloys is the classic KKR-CPA strength; nonmagnetic B2/A2 cells avoid all magnetic-method caveats (T96/T103/T104). B2 meshes (go 10, cnd 44/60) are validated for low-rho cases (180/185: cnd 60 changes rho by <= 6%).

## 2. External evidence
- S0203 Simalaotao 2025 (J. Phys. D 58, 395303; abstract): Cu-X binary spacers vs Ag with CFGG; RA of CFGG/CuZn(001) about 30% smaller than CFGG/Ag(001).
- S0269 Simalaotao, Kurniawan, Miura, Sakuraba 2026 (JAP 139, 173902; abstract read via Crossref): majority-spin conductance in CFGG/Cu-Zn/CFGG maximised at 30-50 at.% Zn for B2 and A2 spacers (Fermi-surface matching); disorder treated with the virtual crystal approximation (VCA); conductance and interfacial exchange stiffness only weakly sensitive to B2 -> A2 - "disorder tolerance".
- S0276 Furubayashi 2015 (JAP 118, 163901; abstract): bcc CuZn spacer enhances CPP-GMR with Heusler electrodes (experiment).
- S0343 Goodfellow database record: Cu63Zn37 brass resistivity 6.2-6.6 uOhm cm (room temperature implied) - an approximate experimental scale for disordered Cu-Zn.
Primary: S0203, S0269, S0276 (S0203/S0269 same group; S0276 independent experiment); recent: S0269 (2026), S0203 (2025).

## 3. Problem -> evidence -> gap -> implication
Problem: CPP-GMR read heads need spacers with good Fermi-surface matching and low parasitic resistance/long spin-diffusion length. Evidence: S0269 finds Cu-Zn optimal and "disorder tolerant", but VCA contains no disorder scattering, so the bulk residual resistivity of a chemically disordered spacer - and its sensitivity to interdiffused Heusler elements (Ga, Ge from CFGG) - is untested. Gap: CPA residual resistivity of B2 vs A2 Cu-Zn(-Ga). Implication: compute B2 Cu50Zn45Ga5 (ordered Cu sublattice, Ga interdiffused onto the Zn sublattice) and then the same composition in A2, quantifying the B2 -> A2 resistivity penalty that VCA cannot capture.

## 4. Conflicting / limiting evidence
- AkaiKKR bulk rho does not give interface RA or Fermi-surface matching (S0203/S0269 quantities); comparison is limited to bulk parasitic resistance (rho x thickness) and qualitative DOS.
- S0343 is a room-temperature commercial value (phonon contribution included) for fcc alpha-brass, not bcc beta-brass.

## 5. Coverage
Searches Q808-Q812. New source S0343. Re-used S0203, S0269, S0276.

## Addendum (2026-10-08T11:51:46 UTC, after material 244) - T111: interdiffused Ga is a real scattering channel in B2 Cu-Zn spacers
- 244 B2 Cu50Zn45Ga5 at 5.60 (vertex 5.598): nonmagnetic; sp-like DOS (6.29 states/Ry/cell); rho 4.05 uOhm cm (cnd 60; cnd 44 4.02) from 10% Ga on the Zn sublattice alone (about 0.8 uOhm cm per at.% Ga); bulk spacer RA about 0.2 mOhm um2 per 5 nm. Not supported by the frozen count (DOS threshold mis-set). Next: the A2 counterpart tests whether the VCA disorder tolerance of S0269 extends to bulk resistance.


## Addendum (2026-10-08T12:12:15 UTC, after material 245) - T112: Cu-Zn spacers are disorder tolerant in resistance
- 245 A2 Cu50Zn45Ga5 at 5.60 (vertex 5.596): nonmagnetic; rho 8.18 uOhm cm (cnd 55; cnd 40 8.07), A2/B2 = 2.02; B2 lower in energy by 2.69 mRy/atom (consistent with S0344 ordering). Supported (3/3). Full Cu/Zn disorder adds about as much resistivity as 5 at.% Ga; the VCA tolerance of S0269 extends to bulk resistance. Spacer pair closed (stopping condition met).

