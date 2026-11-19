# Trend review 018 - phase-realized disorder-tolerant compensation

Reviewed 2026-09-27 UTC before material 084 after leaving the Mn-Ru-Ga proxy family.

## Problem -> evidence -> gap -> calculation implication

### Electronic ideality without phase realism is no longer the main search target

Materials 079-082 established a strong bulk compensated-current trade-off in a hypothetical gamma-C1b CrMnSb-P series, culminating in material 082 with M=0.0134 muB/cell, P_DOS=0.8704, mesh-stable P_sigma=0.99927-0.99929 and rho=77.4-79.0 micro-ohm cm. Material 083 then tested an exact experimental Mn2Ru0.7Ga nominal composition using an intentionally limited vacancy/cubic proxy. Its M=0.5712 muB/cell, P_sigma=0.551 and rho=124.9 did not reproduce the film's compensation. S0207 shows why: real Mn-Ru-Ga films are fully occupied, chemically disordered and strained. The next high-information calculation should therefore start from an experimentally realized structural family rather than refine an acknowledged proxy.

### A disordered pyrite solid solution directly addresses the phase bottleneck

S0210 reports that pyrite Co1-xCrxS2 exists experimentally for x<0.4. It combines experiment with GGA and LSDA evidence for antiparallel approximately 1 muB Co and 2 muB low-spin Cr moments, compensation near x=0.33, half-metallicity for x>0.25, and an experimental transition-temperature maximum near 350 K. The lattice grows from 5.535 to 5.558 A between x=0 and 0.39, providing a direct interpolation for the target. Unlike site-ordered Heuslers, the mechanism is designed to tolerate random Co/Cr occupation of the pyrite metal sublattice.

This is a meaningful contrast with S0197, which finds binary decomposition routes for ideal inverse-Heusler Cr2CoAl, and with S0208, which predicts CrMnAs as a high-polarization zero-moment C1b state but 0.175 eV/atom above the convex hull. S0209 supports the alternate MnCrAs ordering electronically, yet does not remove the competing-phase problem. S0198-S0199 demonstrate that Cr2CoAl can be made as a nearly compensated tetragonal phase, but its relevant structure is not the simple cubic XA proxy and requires a dedicated tetragonal model.

### The remaining gap is a like-for-like CPA transport test

S0210 does not report Kubo conductivity or residual resistivity for Co0.67Cr0.33S2. It also warns that finite-temperature magnons reduce ideal DFT polarization. The campaign can add a controlled AkaiKKR-CPA test of the exact random metal sublattice, realized pyrite geometry, DOS polarization and residual transport. A failure would be informative because it would test whether the predicted disorder tolerance survives a multiple-scattering CPA treatment.

## Decision consequence

Select Co0.67Cr0.33S2 in the experimental pyrite Pa-3 geometry for material 084. Use the interpolated experimental lattice and u=0.38 sulfur coordinate from S0210. Require opposed Co/Cr component moments and near compensation before interpreting polarization. Because the expected net moment per real atom is small, follow the mandatory small-net branch and do not calculate j/tc if |M|/atom<0.05; compare instead with the experimental 350 K value without inventing a campaign transition temperature. A high P_sigma result warrants one registered mesh validation. Defer CrMnAs and tetragonal Cr2CoAl until their phase/model questions can be isolated.

Sources: S0197, S0198, S0199, S0207, S0208, S0209, S0210.
