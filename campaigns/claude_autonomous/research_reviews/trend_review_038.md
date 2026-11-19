# trend_review_038 - family/mechanism change: T33 closed (Co2MnSi defect map complete); T34 Co-doped Ni-Mn-In metamagnetic Heusler austenite opened (2026-10-04)

Trigger (Section 6.1): T33 reached its three-material stopping rule (123-125). The search changes:
- family: Co2MnSi-type half-metal electrodes -> off-stoichiometric Ni-Mn-In metamagnetic shape-memory Heuslers;
- target property / application: bulk transport polarization for CPP-GMR/MTJ -> austenite ferromagnetism (Tc, M) that
  drives magnetic-field-induced reverse martensitic transformation (actuation, inverse magnetocaloric cooling);
- mechanism: sublattice disorder vs DOS/transport polarization -> Co-on-Ni exchange enhancement against the
  antiparallel excess-Mn(Z) moment.
The 120-129 ten-material refresh is still due after 129.

## T33 closure (123-125)
- 123 Co1.5Fe0.5MnSi (X-site Fe): gap intact (minority DOS 1.02), P_sigma 0.999, but rho 57 uOhm cm and Tc_tc 718 K.
- 124 Co2(Mn0.85Co0.15)Si: in-gap Co_Mn peak (minority DOS 16.5 at E_F, P_DOS -0.04, M 0.46 below Slater-Pauling)
  yet P_sigma 0.997, rho 7.4, Tc_tc 935 K; k-mesh validated (run_004).
- 125 Co2(Mn0.7Co0.3)Si: P_DOS -0.27 (sign agreement with Mn-poor film photoemission, S0180), P_sigma 0.992, rho 8.1.
- Lesson kept for the campaign: DOS polarization (tunneling-relevant) and Kubo P_sigma (bulk-transport-relevant) can
  decouple; defects that scatter the majority channel (X-site Fe) matter for transport, in-gap impurity bands do not.
- What remains open but is not pursued now: the Ge analogue of 124 (generality check). The family is closed because
  every remaining variant would be a repetition of the same P_sigma >= 0.99 answer.

## Research problem -> recent evidence -> gap -> implication (T34)
Problem: metamagnetic shape-memory alloys (MMSMA) need a ferromagnetic austenite with a large magnetization jump
against a weakly magnetic martensite. Co substituted for Ni is the standard lever to raise the austenite
ferromagnetism.

Evidence (verified this step unless marked):
- S0181 Kainuma et al. 2006 Nature 439, 957 (bibliographic record verified via Crossref): field-induced shape
  recovery in a NiCoMnIn single crystal. The composition Ni45Co5Mn36.7In13.3 and the 298 K reverse transformation
  from a weakly magnetic martensite to a ferromagnetic parent come only from search summaries (U0100, unverified).
- S0182 Ito et al. 2008 APL 93, 232503 (abstract): in Ni45Co5Mn36.7In13.3, alloys quenched from the L21 region have a
  higher parent-phase Curie temperature and a higher martensite magnetization than alloys quenched from the B2
  region. Chemical order matters for Tc, so an L21 CPA model is the appropriate reference state.
- S0183 Sokolovskiy et al. 2014 Entropy 16, 4992 (abstract; ab initio + Monte Carlo, Co-doped Ni-Mn-Ga):
  - excess Mn on Z sites is reversed (ferrimagnetic austenite);
  - the austenite Curie temperature increases with Co, attributed to stronger Co-Mn, Mn-Mn and Mn-Ni exchange.
- S0184 Sokolovskiy et al. 2015 MATEC Web Conf. 33, 05004 (abstract): SPR-KKR on Ni45Co5Mn37In13 (C doping) with
  ferro- and ferrimagnetic configurations. This is the nearest computational prior art: KKR on essentially the
  same host.
- S0185 Oli et al. 2026 Preprints.org (abstract, preprint, not peer-reviewed): Ni50Mn35In15 (L21) Tc = 324 K.
  This is a recent Co-free experimental anchor.
- S0186 Bekhouche et al. 2024 Magnetochemistry 10, 59 (abstract): Co addition (0-6%) to Ni50Mn37.5Sn12.5 lowers the
  martensite transformation temperatures; at 300 K mixed FM/AFM behaviour with exchange bias. This is a
  conflicting/complicating finding: phase segregation (gamma, L10 MnNi) can accompany Co addition in the Sn system.
- S0187 Wei et al. 2015 APL 107, 022409 (abstract): all-d-metal Ni(Co)-Mn-Ti B2 Heuslers. Co doping establishes
  strong ferromagnetism in the otherwise antiferromagnetic Ni-Mn-Ti austenite. This is a parallel, more recent line
  in the same research problem.
- Snippet-only leads (U0101): an austenite Tc of about 309 K quoted for Ni45Co5Mn36.7In13.3 (source page not
  identified with certainty); Co-Mn configurations enhancing the FM exchange in Ni-Mn-Sn-Co.

Gap: the published KKR work on Ni45Co5Mn37In13 (S0184) is about C doping and martensite exchange. Within the
documented scope, no campaign-comparable record gives the following for the Co-doped austenite in one consistent
mean-field + Kubo setting:
- the site- and component-resolved exchange of Co(X)-Mn(Y) vs Ni(X)-Mn(Y);
- the Mn(Y)-Mn(Z) antiparallel coupling;
- the resulting Tc;
- the magnetization of the austenite;
- the residual resistivity, relevant to the magnetoresistance jump.

Method suitability:
- The campaign benchmark 105 (Ni2MnGa) gives Tc_tc 368 K vs about 376 K experimentally, so mean-field tc is
  calibrated within a few % for this ferromagnetic Ni-Mn Heusler.
- 106 showed that excess Mn(Z) needs a strong (+/-0.10 Ry) seed and field-free release to reach the antiparallel
  ground state.
- Limits: the martensite (tetragonal/modulated) and the magnetostructural transition are not modelled. Only the
  austenite is accessible in a cubic L21 CPA. Mean-field Tc for a ferrimagnet with competing Mn(Y)-Mn(Z) coupling
  may be less reliable than for 105 (cf. 066/067 frustrated Mn ferrimagnets).

Implication for the next calculation: choose Ni45Co5Mn36.7In13.3 L21 as the experimentally anchored entry point:
- X = Ni0.9Co0.1, Y = Mn, Z = In0.532Mn0.468;
- run an explicit parallel-vs-antiparallel Mn(Z) order test;
- extract J(Co-Mn) vs J(Ni-Mn), Tc_tc, M and rho.
Stay in T34 if Tc_tc lands in the room-temperature range (about 250-450 K) with an antiparallel Mn(Z) ground state;
the Co-concentration step and the all-d-metal Ni-Co-Mn-Ti line then become the next local tests. Leave if the CPA
cannot stabilise a meaningful ferrimagnetic austenite (method-limited, like 066/067).

Sources: S0181-S0187 (new this step); U0100, U0101; campaign comparators 104, 105, 106.
