# trend_review_022 - family/application change: Fe2VAl-based thermoelectric Heusler alloys (2026-09-30)

Trigger (Section 6.1): change of alloy family, target application (thermoelectric energy harvesting, spec Section 4
target list) and mechanism (pseudogap / electron-count engineering in a nonmagnetic full Heusler), after the Fe-Co
low-damping direction (T19, review 021) was closed by 079-080. Carried forward unchanged from 021: method map
(reliable for ferromagnetic Fe/Co alloys; the nonmagnetic Fe2VAl pseudogap is a new method test).
Searches Q222-Q224 (WebSearch, Crossref, OpenAlex abstracts, arXiv).

## Results that close T19
- 079 (A2 (Fe0.75Co0.25)98Al2): N(E_F) 7.24 states/Ry/atom, M 2.306, rho 7.2 - reproduces the A2 composition trend.
- 080 (B2 same composition): N(E_F) 7.33 - ordering does not help at Co25; B2 is 18.9 meV/atom lower in energy.
- Existing B2 map: 040 (Co35) 7.63, 028 (Co45) 5.0, 056 (Co50) 7.6 - a sharp composition minimum. Status: CLOSED;
  028 and 079 enter the damping-proxy ranking with the "proxy only, alpha not computed" caveat.

## New trend T20: Fe2VAl pseudogap engineering
- Research problem: Fe2VAl is a low-cost, non-toxic full Heusler with a pseudogap at E_F; its power factor near room
  temperature rivals Bi2Te3 when E_F is shifted to a band edge, but ZT is limited by high lattice thermal conductivity
  and by antisite states in the pseudogap.
- Evidence: Lue et al. 2007 (PRB 75 064204, abstract read): Si on the Al site lowers resistivity and lattice thermal
  conductivity, reverses S to negative, and shifts E_F upward from the pseudogap centre; the band structure changes
  qualitatively for x > 0.1. Garmroudi et al. 2022 (Mater. Today Phys., abstract read): DFT predicts that Ti + Si
  co-substitution in Fe2V1-xTixAl1-ySiy opens the pseudogap, and measurements give power factors 7.3-10.3 mW m-1 K-2
  near RT. Bilc and Ghosez 2011 (PRB 83 205204, record): defects and disorder govern Fe2VAl thermoelectric properties.
  Tohyama and Fukuyama 2025 (JPSJ 94 094603, arXiv abstract read): antisite defects reverse S from positive to negative
  via asymmetric scattering of holes and electrons without changing carrier density. Jha et al. 2025 (STAM 26, record):
  p-type Fe2V0.8Mn0.2Al films with high power factor (snippet value 6.7 mW m-1 K-2, unverified).
- Unresolved gap: which substitution pattern creates the steepest DOS/conductivity asymmetry at E_F while keeping the
  residual resistivity low, and how sensitive the pseudogap is to Fe/V antisites, quantified within one consistent
  CPA method.
- What AkaiKKR/CPA can and cannot evaluate: it gives the CPA DOS around E_F (pseudogap depth and E_F position),
  residual rho and the nonmagnetic/magnetic branch, including disorder states from antisites. It does NOT compute the
  Seebeck coefficient, phonon thermal conductivity or ZT; any thermoelectric claim is a proxy (DOS asymmetry near E_F)
  with application_confidence at most hypothesis_only.
- Implication: start with a benchmark at the best-documented n-type composition Fe2V(Al0.9Si0.1) L21 (stopping rule:
  one material; it calibrates the PBE-CPA pseudogap position/depth). Exploit only if the benchmark shows a pseudogap
  with E_F at its upper edge; the next candidate would then test Ti/Si co-substitution (Garmroudi 2022) or Fe/V
  antisite sensitivity as an internal run.
