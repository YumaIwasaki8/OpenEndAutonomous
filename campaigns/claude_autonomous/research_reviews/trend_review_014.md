# trend_review_014 - family-change refresh: compensated ferrimagnetic Heuslers (XA Mn2-based -> D03 Mn3Z) (2026-09-29)

Trigger (Section 6.1): the search changed application/mechanism at 050-052 (from half-metallic ferromagnets to fully compensated
ferrimagnets for stray-field-free devices) and structural family at 052 (D03 binary-derived Mn3Z). 052 also changed the
interpretation of 051 (transport failure was caused by d-site disorder, not by compensation).
Live searches this refresh: Q162 (Mn3Si/Mn3Al D03 half-metal/compensation), Q163 (Mn3(Al,Si) films 2024-2025), Q161/Q164 Crossref
verification. Abstract pages for S0068 (AIP 403, OSTI 502) and S0069 (ADS certificate error) could not be opened.

## Re-checked (unchanged)
- T13 (C1b Ni-Mn-(Sb,Si)): still the best balanced ferromagnetic half-metal point (047: P 0.99996, Tc 1249 K, rho 14.0). No new evidence.
- Linear dn-Tc compensation trade-off in L21 Co2Mn(Fe)(Si,Al): retained as design constraint; not relevant to zero-moment class.

## T14 (new). Compensated half-metallic ferrimagnets: order of the d sublattices decides transport
- Research problem: antiferromagnet-like (zero stray field, THz dynamics) layers that still carry spin-polarized current.
- Recent / primary evidence:
  S0067 (Jamer 2017, PR Applied 7, 064036): D03 Mn3Al MBE films, 0.11 +/- 0.02 muB/f.u., Tc ~600 K; DFT predicts full compensation
  and half-metallicity. S0068 (Gao & Yao 2013, APL 103, 232409; database record + abstract snippet): DFT classifies D03 Mn3Al/Mn3Ga as
  half-metallic antiferromagnets and Mn3Si/Mn3Ge as half-metallic ferrimagnets. S0065 (Midhunlal 2018): Mn2V0.5Co0.5Al near-zero
  moment in bulk. S0066 (Ouardi 2013): Mn2CoAl antiparallel Mn(A)/Mn(B). S0069 (Lv 2025, Acta Mater., database record + snippet):
  HEXAGONAL Mn3Al films on Si(111) are noncollinear antiferromagnets, and Si substitution (Mn3Al0.5Si0.5, Mn3Al0.35Si0.65) raises the
  anomalous Hall conductivity - the most recent (24-month) work favours the hexagonal polymorph, a competing phase to D03.
- Campaign evidence (0 K KKR-CPA): 050 L21 Mn2V0.5Co0.5Al not compensated (M 4.79); 051 XA compensated (0.045/f.u.) but P_sigma 0.11,
  rho 162 (V/Co on 4d); 052 D03 Mn3Al0.75Ga0.25 compensated (-0.005/f.u.), P_DOS 0.966, P_sigma 0.925, rho 36.4; minority pseudogap is
  narrow (dn 1.6 at E_F, 4.8 at +0.01 Ry, 3.9 at -0.02 Ry); the default start converges to a metastable parallel state (+77 meV/atom).
- Unresolved gaps: (1) tolerance of compensation/polarization to electron count (off-24 e) and to Mn antisites; (2) the ordering
  temperature of the calculated state (not computable under the small-moment policy); (3) D03 vs hexagonal/beta-Mn phase competition;
  (4) experimental Mn3Si is reported as a weak itinerant antiferromagnet (lead U0046, unverified), in tension with the DFT HM-ferrimagnet
  label - Si-rich compositions may lose local moments.
- Implication for next calculations: exploit 052 along the sp-site (Al,Si)/(Al,Ge) line with small electron-count steps (+0.25 e),
  which gives |M| just above 0.05 muB/atom so j/tc become computable for a nearly compensated state; keep d sublattices ordered;
  use seeded antiparallel starts followed by a field-free release.

## Coverage limits
Recent (24-month) coverage for cubic D03 Mn3Z is thin (only S0069, on the hexagonal phase). No verified transport-polarization
measurement for D03 Mn3Al was found.
