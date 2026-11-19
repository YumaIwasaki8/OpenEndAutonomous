# Trend review 046 — Fe/Cr-site CPA in Co2FeSi-derived full Heuslers

Reviewed 2026-09-28 UTC after material 123 closed the Co-rich CoFeCrGa branch.

## Research problem

The campaign needs a new disorder-controlled route that can preserve the high transport polarization and high exchange scale seen in its strongest L21 candidates without repeating the exhausted Co-rich quaternary branch. Material 123 retained moderate positive `P_sigma=0.5065` and low `rho=32.52 micro-ohm cm`, but `Tc_tc` fell from 575.25 K in material 122 to 519.03 K. This rejects further Co-for-Fe substitution in that family. Earlier campaign L21 Co-based alloys show that ordered sublattices can support `P_sigma` near unity and `Tc` above 1200 K, making a controlled transition-metal CPA site the more informative next mechanism.

## Recent and foundational evidence

- S0267 (Rani et al., 2018, DOI 10.1103/PhysRevApplied.10.054022) experimentally and computationally studies the exact `Co2Fe1-xCrxSi` series. The x=0.5 sample is cubic L21-derived with `a=5.66 A`; Fe and Cr share the Y site. Antisite disorder rises with Cr, residual-resistivity ratio falls, and x=0.5 shows weak localization, yet transport and HSE-06 calculations retain half-metal signatures. This directly motivates an ideal Fe/Cr-site CPA screen and simultaneously warns that local Fe/Cr-Si disorder is omitted.
- S0003 (Wurmehl et al., 2006, DOI 10.1103/PhysRevB.72.184434) establishes ordered Co2FeSi as a high-moment, high-Tc reference (`M≈6 muB/f.u.`, `Tc≈1100 K`, `a=5.64 A`). It provides the electron-count/exchange baseline but not the disordered x=0.5 response.
- S0269 (Bruski et al., 2011, DOI 10.1103/PhysRevB.83.140409) shows experimentally and computationally that Fe-Si B2 disorder can reverse the sign of Co2FeSi spin polarization. Thus the sign and magnitude of `P_sigma` must be calculated for the specified occupancy and cannot be inferred from the parent or a half-metal label.
- S0268 (Watarai and Gohda, 2025, DOI 10.1038/s44306-025-00116-w) studies strain-controlled magnetocrystalline anisotropy in Co2FeSi for voltage-controlled magnetization/MRAM concepts. It confirms current device interest, but its DFT+U/SOC/strained ordered model is not quantitatively comparable to the present cubic SRA CPA calculation.
- S0018 (Kasuya et al., 2025, DOI 10.1016/j.mssp.2025.109809) demonstrates room-temperature magnetoresistance in a vertical Co2Fe(Al,Si)/Ge/Co2FeSi spin valve on Si. The small device MR emphasizes that bulk polarization alone is insufficient and that interface/interdiffusion evidence remains mandatory.

## Unresolved gap and decision implication

The exact x=0.5 alloy is known, so the novelty is not composition novelty. The useful gap is a matched AkaiKKR calculation of longitudinal Kubo polarization, residual resistivity, and exchange for an explicit ideal Fe0.5Cr0.5 CPA Y sublattice, compared with the campaign's existing L21 Pareto region. This calculation discriminates between two explanations: Cr electron deficiency may center the minority gap and preserve spin-selective conduction, or the chemically disordered transition-metal site may broaden states and reduce current polarization. A favorable result requires high `P_sigma` together with a still-high calculated `Tc`; otherwise the campaign should test lower Cr concentration or a different p-site disorder mechanism rather than add more Cr.

## Alternatives constrained by this review

`Co2Fe0.5Cr0.5Si` is preferred over `Co2Fe0.7Cr0.3Si` because x=0.5 maximizes the electron-deficiency test and has an exact measured lattice, while x=0.3 remains the lower-disorder fallback. `Co2Fe0.5Cr0.5Al` is experimentally known but changes both the p element and gap alignment, weakening the direct Co2FeSi-derived mechanism test. `Co2MnSi0.5Ge0.5` is a strong L21 p-site alternative but does not test the disorder-sign warning from S0269. Any later explicit Fe/Cr-Si antisite model at the same composition/prototype must be an internal run, not a new material.
