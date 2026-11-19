# Web and local evidence review 001

Campaign: `akaikkr_web300_20261008`  
Review time / evidence cutoff (UTC): `2026-10-08T07:58:20Z`  
Policy: `allowed_required`; mode: `web_and_local`

## Search strategy and inclusion logic

The review used a broad pass for AkaiKKR method documentation, magnetic disordered alloys, and Heusler families, followed by targeted family and exact-parent searches. Queries are preserved verbatim in `research_log.csv`. Substantive claims were retained only from pages or PDF text actually opened and inspected. Search snippets, citation lists, and inaccessible landing pages were excluded as evidence. Included sources are official AkaiKKR documentation or identifiable primary research with a stable URL/DOI. No paywall or access control was bypassed.

## Local inspection

The campaign root contained the v4.4 specification, the unmodified local executable, Base-R parser v4 API, and eight templates (A1, A2, B2, C1b, D03, L12, L21, XA). No historical campaign outputs were present. Template geometry and CPA-site conventions were inspected; their example chemistry is not treated as evidence for the proposed candidates.

## Evidence synthesis by portfolio family

- **A1/A2 random Fe-Co-Ni-centered alloys:** SRC005 and SRC007 show that Al/Ti or Al/Si additions can raise resistivity while retaining useful soft magnetism, but processing and phase partitioning matter. SRC006 is a negative comparator: equiatomic FCC CrMnFeCoNi orders only at low temperature. The composition ladders therefore test magnetic dilution versus disorder-resistivity gain without assuming the experimental multiphase states are reproduced.
- **B2 and L12 order:** SRC005 directly reports processing-dependent FCC/L12/B2 partitioning in Al/Ti-modified CoFeNi. The ideal single-prototype calculations are conditional bulk screens, not phase-stability predictions.
- **C1b half-Heuslers:** SRC004 establishes NiMnSb as a room-temperature ferromagnetic half-Heusler device platform and warns that transport responses are interface- and symmetry-dependent. Substituted Z-site ladders are theory-driven and must earn any polarization claim numerically.
- **D03 Fe-rich compounds:** SRC010 treats ordered Fe3Al/Fe3Si exchange, Curie trends, transport, and disorder in one first-principles framework and identifies D03 order. Ternary substitutions remain unverified proposals.
- **L21 full Heuslers:** SRC008 supplies a high-Tc/high-moment Co2FeSi benchmark; SRC009 demonstrates strong spin-polarization tuning across Co2MnSi1-xAlx; SRC012 shows that site disorder can destroy near-half-metallicity in a quaternary Heusler. These motivate bounded valence-count ladders and explicit disorder risk.
- **XA inverse and quaternary Heuslers:** SRC003 identifies inverse-XA spin-gapless candidates while showing that tetragonal distortion can remove the effect. SRC011 reports FeMnVAl as a disorder-tolerant polarization example but with modest measured Tc. Cubic compensation/spin-gapless claims are therefore high-risk hypotheses.

## Modeling and evidence limitations

The review does not establish exhaustive novelty, phase stability, synthesizability, interfaces, damping, anisotropy, finite-temperature transport, or device performance. Most exact candidates have family-level rather than composition-specific evidence and are marked `limited`. Lattice constants are declared theoretical starting estimates with +/-4% uncertainty. PBE, scalar relativity, collinear magnetism, single-site CPA, and ideal prototypes may miss correlation, spin-orbit, short-range order, multiphase microstructure, and structural distortions. Experimental values are comparator context only and are never copied into candidate result fields.
