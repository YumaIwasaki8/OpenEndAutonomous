# trend_review_061 - Family change back to 30-e Co2FeSi: Fe enrichment at fixed electron count (paired Fe_Co + Fe_Si antisites) to address the Heusler front's M/Tc deficit (2026-10-06)

Trigger (Section 6.1): the family changes from B2 Fe-Co-Al (178, trend_review_060) back to L21 Co2FeSi, and the mechanism question changes from the antisite optimum to Fe enrichment at fixed 30 e. The ten-material refresh (174-183) is still due by 184.

## State after 174-178
- **Heusler front (30 e, Co/Fe antisites).** 170 / 173 / 177 give 0.992-0.993 / 6.4-6.7 uOhm cm / 1065-1114 K / 1.25-1.29 muB/atom.
  - The benefit needs E_F on the flat minority edge (176: lost at 29.75 e).
  - Isovalent Z mixing is benign (177).
- **B2 front.** 161 gives 0.991 / 8.7 / 1780 K / 2.15. 178 shows that the Fe_Co antisite optimum is about 10%, with no M gain beyond it.
- **Unaddressed.** The Heusler front's weakness is M and Tc, which are fixed by the Co2FeSi stoichiometry (M about 5.0-5.07 muB/f.u. in PBE).

## Problem -> evidence -> gap -> implication

**Problem.** Can a Co2FeSi-based alloy carry more Fe, for higher M and Tc toward the B2 front, while keeping exactly 30 e so that E_F stays on the flat minority edge (176)?

The bookkeeping is:
- Fe on Co sites removes 1 e each;
- Fe on the Si site adds 4 e each;
- pairing two Fe_Co per Fe_Si keeps 30 e (per formula unit: 4c/4d Co0.9Fe0.1 together with 4b Si0.95Fe0.05).

**Evidence.**
- S0007 (Wurmehl 2006): Co2FeSi has the highest Heusler Tc (1100 K) and moment (6 muB/f.u. measured).
- S0255 (Srinivas 2013): Co2-xFe1+xSi alloys keep half-metal-like resistivity; this is the Fe-for-Co direction mapped by the campaign in 164-168.
- S0272 (Biswas 2021, ACS AEM 3, 4522; record only): disorder and strain effects on Co2FeSi spin polarization.
- S0273 (Mohankumar 2015, Comput. Mater. Sci. 109, 34; record only): Fe substitution in Co2FeSi, first principles.
- U0135 (snippet): DO3-type disorder lowers M from 6.0 to 5.5 muB and broadens the minority gap; certain swaps reverse the polarization sign.
- S0145 (2026 review) and S0270 (2026): current device-driven composition tuning of Co2Fe-based Heuslers.

**Local constraints.**
- Heterovalent Z disorder costs majority conduction (176: sigma_up -33% with Ga/Ge; 169: Z-Al).
- An Fe d atom on the sp Z site is a much stronger scatterer than Ga.
- Fe_Co antisites helped in 170/172.

**Gap.** No calculation of 30-e Fe-enriched Co2FeSi with Fe on Z is known within the scope searched.

**Implication for 179.** Co1.8Fe1.25Si0.95 (4a Fe; 4c/4d Co0.9Fe0.1; 4b Si0.95Fe0.05), at exactly 30 e.
- If M and Tc rise and P_sigma stays >= 0.985 at rho <= 8, the Heusler front gains M/Tc.
- If Fe_Si scattering dominates, Fe enrichment must avoid the Z site, and the Heusler front is bounded at the Co2FeSi stoichiometry.

## Coverage
- Q562-Q566 (WebSearch, Crossref).
- New sources: S0272, S0273 (database records).
- Reused: S0007, S0255, S0145, S0270, S0256.
- Unverified: U0135.
- Recent coverage: S0145, S0270 (2026). No recent primary study of Fe-on-Si antisites was located.
