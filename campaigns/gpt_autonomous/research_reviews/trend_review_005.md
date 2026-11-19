# Trend Review 005 — transition after the Cr–Al/Si endpoint sequence

Date: 2026-09-26 UTC

Scope: This refresh follows 19 resolved materials and the completed M017–M019 CoFeCr(Si,Al) causal sequence. It rechecks the strongest near-family branches against recent disorder/device evidence and a distinct high-temperature Heusler alternative. Sources were opened at publisher, accepted-manuscript, or repository records; access limits are stated below.

## 1. Problem: retain genuine spin selectivity while recovering a high magnetic transition scale

M017 CoFeCrSi was the first campaign ordered-quaternary Pareto point (P_DOS 0.9123, validated P_sigma 0.9717, rho 48.0 micro-ohm cm), but its AkaiKKR Tc was only 478 K. M018 CoFeCrAl0.5Si0.5 increased P_DOS to 0.9561 and set the expected 2.49-muB moment, yet Tc remained 470.7 K. M019 CoFeCrAl reproduced the exact ordered-film magnetic benchmark (1.9708 muB, 389.9 K) while P_DOS fell to 0.6627. Thus Si/Al electron count strongly moves moment and DOS asymmetry but does not repair exchange in this method.

Recent/independent evidence: Enamullah et al. (S0047, Phys. Rev. B 2015, DOI 10.1103/PhysRevB.92.224413) report fully ordered Y-type CoFeCrGe with a=5.77±0.01 A, M=3 muB, Tc=866 K and a calculated 0.481-eV minority gap. Mahat et al. (S0048, Phys. Rev. B 2021, DOI 10.1103/PhysRevB.104.014430) independently synthesize the Co2-xCrxFeGe series and find single-phase alloys for x=0.25–1, high Curie temperatures scaling with moment, and a calculated minority gap that grows with Cr content. A KKR study (S0049, Current Applied Physics 2020, DOI 10.1016/j.cap.2020.02.007) reports above-room-temperature exchange scales and low calculated damping across CoFeCrZ including Ge.

Unresolved gap: CoFeCrGe's experimental order/high Tc are unusually favorable, but its Kubo transport polarization and resistivity have not been benchmarked in the campaign's matched settings. Its reported half-metallicity may still depend on Fermi-level placement and subtle disorder.

Implication: CoFeCrGe is the strongest near-family performance branch because it changes one main-group element relative to M017 and has two independent experimental/theory anchors. It should compete against, not automatically displace, CoFeCrGa and broader high-Tc disordered alternatives.

## 2. Problem: determine whether structural disorder is a defect or a functional control variable

Recent evidence: Halder et al. (S0040, J. Mater. Chem. C 2026, DOI 10.1039/D5TC04049C) show that B2 disorder transforms ideal CoFeCrAl/Ga spin-gapless states into magnetic Weyl semimetals and enhances intrinsic anomalous Hall response. Chen et al. (S0046, Acta Materialia 2022, DOI 10.1016/j.actamat.2022.117958) find large B2/Y disorder in CoFeCrAl films and phase separation above 550 C. Current CoFeCrGa thin-film work likewise treats disorder, composition, and transport as inseparable variables rather than assuming perfect order.

Unresolved gap: The campaign solver can test longitudinal CPA transport and exchange but not Berry-curvature topology or anomalous Hall conductivity. A generic B2 calculation without a source-constrained occupancy would confound several antisite channels.

Implication: disorder remains central, but it should be introduced through a documented site-specific CPA hypothesis after an ordered composition has established a useful electronic/exchange baseline. It is not a reason to launch an arbitrary structural rotation.

## 3. Problem: keep device relevance tied to calculated observables

CoFeCrAl/MgO junctions demonstrate that this family can enter real MTJs (S0043), but bulk P_DOS, Kubo P_sigma, PCAR, and TMR are different observables. A 2024 npj Spintronics review on electrical spin injection highlights high Tc, interface order, and antisite suppression as concurrent requirements; it is context rather than a candidate-specific primary comparator. Recent Co2MnAl spin-generation experiments likewise show a large order dependence, reinforcing fabrication risk but not transferring their efficiency to CoFeCrGe.

Unresolved gap: None of the current campaign candidates has interface-resolved tunneling, damping, anisotropy, switching, or finite-temperature polarization. High bulk polarization cannot establish MRAM performance.

Implication: the immediate screen should remain bulk DOS/exchange/Kubo transport. Application language should be limited to electrode or injector candidacy, conditional on later interface/order validation.

## 4. Finalist map for iteration 020

- CoFeCrGe ordered Y: strongest near-family performance test; exact experimental a=5.77 A, M=3 muB, Tc=866 K (S0047), independently supported composition series (S0048). Main risk: fragile Fermi-level placement and ideal-order dependence.
- CoFeCrGa ordered Y: experimentally demonstrated SGS/disorder functionality and recent topological interest (S0040 and prior APS work), but reported Tc is generally lower than CoFeCrGe and experimental order differs from an ideal calculation.
- Co2-xCrxFeGe with partial Cr/Co site substitution: explicitly activates CPA and is synthesis-supported by S0048, but requires a composition choice based on the ordered x=1 endpoint; selecting it first would mix baseline and disorder effects.
- CoFeRuSn ordered/disordered quaternary: independent high-Tc exploration with recent experimental realization, but Ru cost/scarcity and a family/mechanism jump reduce current information gain.
- CoMnCrAl L21-disordered: a disorder-rich experimental comparator in S0047, but its low 0.9-muB/358-K scale does not address the campaign's current high-Tc objective.

Decision guidance: choose ordered CoFeCrGe for M020 if the candidate-specific checks continue to support its exact occupancy and lattice. Freeze criteria that test whether the campaign method can simultaneously recover M≈3, a substantially higher Tc than M017–M019, strong P_DOS, and then transport. If it succeeds, a source-constrained Co/Cr CPA near-neighbor becomes obligatory; if it fails, leave the Cr-quaternary branch rather than assuming the experimental high-Tc/gap values transfer to AkaiKKR.

## Coverage limits

The strongest exact CoFeCrGe sources are 2015 and 2021 rather than within the most recent 24 months. The 2026 primary disorder paper covers Al/Ga, not Ge. Recent Ge-family search results were thinner and partly abstract-only; no verified recent matched longitudinal Kubo dataset was found. This review therefore classifies CoFeCrGe as well-established prior art and a method/performance benchmark, not a novel composition.
