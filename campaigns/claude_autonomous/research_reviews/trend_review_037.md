# trend_review_037 - family/mechanism change: T32 closed (collinear limit); T33 sublattice-resolved disorder rule in Co2MnSi-type half-metals opened (2026-10-03)

Trigger (Section 6.1): T32 (Mn4N compensated ferrimagnet) closed after one material (122). The search changes:
- family: antiperovskite -> Co2MnSi-type L21;
- mechanism: compensation -> which Heusler sublattice's disorder destroys transport polarization.

The 120-129 ten-material refresh is due after 129.

## T32 closure (122)
- Mn3.8Ni0.2N: Ni antiparallel to Mn(I) and the ferrimagnetic alignment are reproduced.
- Compensation is not reproduced: net M is -2.33 muB/f.u. because the collinear cell forces three equal
  antiparallel Mn(II) (-1.46 muB), whereas experiment shows opposite Mn(II) subsites (S0175).
- Method lessons:
  - Nitrides need ewidth of about 2 Ry (N 2s in valence).
  - A small-MT Mn(II) site leaks 3p core, which invalidates E(a) scans.

## Re-check of the TM-disorder rule against older campaign data
The graded rule from 120/121 stated that TM-site disorder fills the minority gap in proportion to chemical contrast.
Earlier campaign results contradict a blanket version of it:
- 003 Co2(Mn0.5Fe0.25Cr0.25)Si (three-component Y-site CPA): P_sigma 0.984, Tc 926 K.
- 033 / 035 (Fe/Mn/Cr on the Y site): P_sigma 0.981 / 0.987.
- 010 Co2(Mn0.9Fe0.1)Si: P_sigma 0.9998.

In Co2YZ the minority gap is formed by Co-Co (X-X) hybridisation, with the Y d states mostly away from the gap edges.
Y-site mixing therefore preserves P_sigma.

Comparison of the disordered sublattices in the failing cases:
- 120: Fe/Co on a tetrahedral (gap-forming) X site, plus Fe/Cr on Y.
- 121: Fe/Mn on the B site of Fe2YSi, where the gap involves the B-site states coupled to weakly magnetic
  tetrahedral Fe.
- 110: Mn on V in Mn2VGa, the Y sublattice that carries the conducting minority states.

Refined hypothesis: what matters is whether the disordered sublattice carries the gap-edge states, not TM disorder
as such.

## T33 - Sublattice-resolved disorder in Co2MnSi-type half-metals (electrodes)

Research problem:
- Co2MnSi is the reference RT half-metal electrode (Tc about 985 K, snippet U0098).
- Real films contain X-site (Co) antisites/substitutions.
- It is unclear whether disorder on the gap-forming X sublattice is tolerable when the mixed elements are
  chemically close (Co/Fe).

Evidence:
- S0177 (Baez Flores, Zhuravlev & Belashchenko 2020, PRMaterials 4 024414, arXiv abstract): CPA plus DLM study of
  intrinsic defects and Fe-for-Mn alloying in Co2MnSi.
  - Up to about 30% Fe on Mn slightly increases P at RT.
  - A light Fe-character band crosses E_F at about 50% Fe.
  - Thermal spin fluctuations do not strongly affect the gap, unlike NiMnSb.
  - This is Y-site evidence, consistent with 003/010.
- S0178 (Bainsla et al. 2015, J. Phys. D 48 125002, arXiv abstract): Fe2-xCoxMnSi, X-site Fe/Co series.
  - Tc and Ms rise linearly with Co.
  - FM/AFM coexistence occurs for x < 0.2.
  - Resistivity suggests half-metallicity.
  - Spin polarization was measured; values are not in the abstract.

Unresolved gap: a same-method transport test of X-site Fe/Co disorder in Co2MnSi.

Implication: Co1.5Fe0.5MnSi (X sites Co0.75Fe0.25).
- If P_sigma stays >= 0.95, the rule is sublattice- and contrast-dependent.
- If it collapses, X-site disorder is the transport killer in Co2YZ.

Stopping rule for T33: at most three materials.

Limitations:
- All sources abstract-level.
- No verified PCAR value per x.
