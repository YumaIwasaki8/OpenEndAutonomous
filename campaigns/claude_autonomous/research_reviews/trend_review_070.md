# trend_review_070: Target-application change to high-Bs soft magnets (write poles): can a ferromagnetic Mn solute raise Fe-rich Fe-Co above the binary Slater-Pauling region? (2026-10-06 UTC)

**Triggers (Section 6.1):** a change of target application (spin-polarizing layers to high-saturation soft magnets) and of structural state (B2 equiatomic to A2 Fe-rich). The B2 Fe-Co spin-polarization family is mapped (T63, T65, T66). The next ten-material refresh is due by 209.

## 1. What was re-checked and what changed
- **Campaign magnetization ceiling.**
  - Highest M so far: 079 (A2 Fe73.5Co24.5Al2) 2.306 muB/atom; 080 (B2) 2.290; 198 (B2 Co50Fe45Mn5) 2.289.
  - No Fe-rich Fe-Co point without an sp diluent has been computed, so the campaign has not probed the Slater-Pauling maximum region with a moment-raising solute.
- **New mechanistic input from 198.**
  - Mn surrounded by Co couples ferromagnetically with +3.13 muB, larger than Fe (2.86), and raises M by +0.20 muB/atom relative to Zn at equal dose.
  - In Fe-rich A2 Fe-Co, each Mn has on average about 2.2 Co among 8 nearest neighbours. Whether Mn stays ferromagnetic there decides whether it can push M beyond the Fe-Co peak.
  - Mn in bcc-Fe-rich environments tends toward antiparallel or reduced moments: S0289 (2019) states that bulk Mn alloys are AFM or paramagnetic; S0031 discusses 3d impurities in bcc Fe.
- **Device need.**
  - S0114 (Scheunert et al. 2016, Applied Physics Reviews 3, 011301; review of high-moment thin films, in registry) covers write heads and microscale applications.
  - S0291 (Lopez-Martin et al. 2024, J. Alloys Compd. 1002, 175223; Crossref metadata): nanostructured FeCo films with exceptionally high saturation magnetisation. A search summary says Co nanoparticles in an Fe matrix lift M above the Slater-Pauling curve, and that 2.45 T for Fe65-70Co35-30 is the highest known bulk room-temperature value (U0147, unverified).
  - The push beyond the Fe-Co bulk limit is therefore an active 2024 topic. Bulk chemical routes (substitution) are a complementary question that KKR-CPA can evaluate (0 K moment).
- **Damping context (re-checked).** S0052/S0093 (used for 079): the minority valley at E_F in Fe75Co25 is linked to ultralow damping. A Mn minority resonance near E_F (seen in 198 at +0.01 Ry) may raise the damping proxy; this is recorded as a trade-off.

## 2. Research problem -> evidence -> gap -> implication
- **Problem.** Write poles and high-flux soft-magnetic cores need the highest possible Bs; the bulk Fe-Co ceiling is about 2.45 T (U0147).
- **Evidence.**
  - In Co-rich environments Mn carries a large parallel moment (198).
  - Film nanostructuring can exceed the limit (S0291, 2024).
- **Gap.** It is unknown whether dilute Mn in Fe-rich A2 Fe-Co keeps a parallel moment and raises M above the Fe-Co maximum region (campaign 079: 2.306 with 2% Al).
- **Implication.** Compute A2 Fe0.68Co0.27Mn0.05 at the same settings as 079.

## 3. Negative or limiting evidence
- Mn tends to couple antiparallel in Fe-rich bcc environments (S0289, S0031).
- KKR-CPA gives 0 K spin moments only (no orbital moment in SRA). Bs at room temperature also depends on Tc and spin waves.
- Mn may raise the damping proxy and lower Tc.

## 4. Coverage
- **Searches:** Q632-Q634.
- **New source:** S0291 (2024).
- **Reused sources:** S0114 (2016 review), S0289 (2019), S0031, S0052, S0093.
- **Unverified:** U0147.
- **Counts:** at least 5 independent primary studies or reviews; 1-2 recent (2024). Recent bulk Fe-Co-Mn magnetization data were not found; this is recorded as a gap.

## Addendum (2026-10-06 UTC, after material 199) - T67: Mn in Fe-rich A2 Fe-Co is parallel only through Co
- 199 A2 Fe0.68Co0.27Mn0.05: M 2.359 muB/atom (campaign maximum), Mn +2.66, Tc_tc 1731 K, rho 9.26, P_sigma 0.51. Supported by the frozen criteria.
- Exchange: Mn-Co 23.7, Mn-Fe 2.2, Mn-Mn -37.2 meV. Mn is held parallel by Co; Mn-Mn pairs are strongly antiferromagnetic, so the route is dose-limited.
- The gain over 079 (2.306) is mostly the absent Al. The estimated Mn-specific gain over an Al-free Fe72Co28 is about +0.01-0.02 muB/atom, at a cost of -81 K Tc and +14% DOS(E_F).
- Implication: substitution cannot materially break the bulk Fe-Co ceiling; a binary benchmark would quantify this exactly.

## Addendum (2026-10-06 UTC, after benchmark material 200) - T67 corrected
- Binary A2 Fe72Co28 at identical settings: M 2.3666 muB/atom, Tc 1864 K, rho 5.18, DOS(E_F) 7.30.
- dM_Mn (199 - 200) = -0.007 to -0.013; dM_Al (079 - 200) = -0.061. Neither Mn nor Al raises the Fe-Co maximum, and both cost Tc. The binary is the campaign maximum-moment point.
- The high-Bs substitution thread is closed; a correction note is appended to 199. Return to the main objectives; refresh due by 209.
