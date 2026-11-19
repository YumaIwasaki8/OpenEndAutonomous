# trend_review_045 - T38 closed (Co-free NiCrMn(Si,Al) quaternaries); T39 order sensitivity of the calibrated front at the device composition (B2 CFMS) opened (2026-10-04)

Trigger (Section 6.1): T38 closed after 136-137. The search returns to the calibrated spintronic front with a
different variable: chemical order, at the device composition CFMS (134).

## T38 closure (136-137)
- NiCrMnSi (136): type I is lowest. It is ferrimagnetic (Cr antiparallel), M 1.62, ordered Tc_tc 1011 K, not
  half-metallic.
- NiCrMnAl (137): Si -> Al moved E_F toward the minority pseudogap (P_DOS -0.43 -> +0.09). Ordered Tc_tc rose to
  1288 K through a 41 meV Mn-Cr bond.
- In both, 10% Ni/Cr antisites give minority-dominated transport and rho of 109-200 uOhm cm.
- Lesson: Co-free Mn-Cr quaternaries are high-Tc, low-moment ferrimagnetic metals, not electrode half-metals. The
  intrinsic Ni/Cr tetrahedral pair is a high-contrast scatterer.

## Research problem -> evidence -> gap -> implication (T39)
Problem: CPP-GMR/MTJ devices use Co2(Fe,Mn)Si films (CFMS) that are often only partially L21-ordered (B2 after
low-temperature anneals). The bulk spin asymmetry under such disorder decides device output.

Evidence:
- S0218 Sakuraba et al. 2009 APL 94, 012511 (abstract): in Co2MnSi/Cr/Co2MnSi CPP-GMR, annealing improves L21
  order. MR rises to 5.2% (dRA 6.5 mOhm um^2) at 400 C. Promoting L21 order enhances the bulk and/or interface spin
  asymmetry.
- S0219 Hasnip et al. 2013 JAP 113 (abstract): DFT+U on Co2Fe0.5Mn0.5Si. Half-metallicity depends strongly on the
  disorder type:
  - Co-sublattice mixing with Fe/Mn or Si gives low or reversed polarization;
  - Mn/Fe-Si mixing (B2-type) keeps high polarization;
  - B2-type mixing is by far the most likely defect (formation energy).
- S0220 Hasnip et al. 2014 J. Magn. Soc. Jpn. 38, 50 (abstract): ab initio, guided by Z-contrast STEM. The effect
  of Fe/Mn-Si (B2) mixing varies dramatically with composition; Co2Fe0.5Mn0.5Si is especially robust.
- Snippet-only (U0109): CFMS films anneal from partial B2/L21 (350 C) to full L21 (500 C); B2-order degree 0.76 for
  Co2(Mn0.6Fe0.4)Ge at 300 C.
- Campaign:
  - 095 B2 Co2(Mn0.9Fe0.1)Si: P_sigma 0.9975 but Tc_tc 728 K (L21 959 K);
  - 134 L21 CFMS: P_sigma 0.994, Tc_tc 1076 K, rho 8.9, with E_F at the minority conduction edge.

Gap: the DFT+U studies give DOS polarization of supercell disorder at E_F. They give no bulk transport polarization,
residual resistivity or Tc for the B2 state at the CFMS composition. In PBE-CPA, 134 already has E_F at the conduction
edge, so B2 narrowing of the gap could either do no harm (decoupling: edge states do not conduct) or open
minority conduction.

Implication: 138 = CFMS in full B2 order (Co | Mn0.3Fe0.2Si0.5) in the primitive sc 2-site cell (128/095 lesson),
with a lattice scan.
- Comparators: 134 (L21) and 095 (B2 at x = 0.1).
- Stopping rule: one material, plus at most one partial-order follow-up if B2 is unexpectedly benign.

Sources: S0218, S0219, S0220 (new); S0016, S0213 (reused); U0109; campaign 095, 134, 136, 137.
