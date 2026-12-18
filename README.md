# PH3199 Physics Lab Reports

Summaries of computational and experimental physics labs done at NTU (BSc Physics / Applied Physics, 2026).

## E1: Acoustic Resonator (SOLIDWORKS, COMSOL, 3D printing)
- Designed a 2-part interlocking cylindrical resonator and solved the Helmholtz eigenvalue problem in COMSOL (pressure acoustics, finite-element, rigid-wall boundaries).
- Swept radius, length, density and speed of sound. The fundamental follows f = qc/2L: independent of radius and density, proportional to 1/L and to c.
- Measured the resonance of 3D-printed resonators from FFT spectra under white-noise excitation. Fundamentals matched predictions within 2.5% across 4 configurations (0.8% best), with the q = 2 harmonic at about twice the fundamental.
- Error sources: length uncertainty (about 1 mm gives about 1.2% in f1), temperature, leakage and background noise.

## E4: NMOS / PMOS Device Simulation (Sentaurus TCAD)
- Built 2D SOI NMOS and PMOS structures in Sentaurus Structure Editor and ran 60+ simulations sweeping source/drain, extension and channel doping and gate length (100 to 500 nm).
- Extracted ID-VD and ID-VG characteristics and subthreshold swing.
- Gate length dominated device behaviour: drain current rose about 3x from 500 nm to 100 nm, and the 100 nm device could not switch off.
- Selected operating points: NMOS L = 300 nm, PMOS L = 200 nm, balancing drive current against off-state control.

## E8: Monte Carlo Simulation (Python, SRIM)
- Python Monte Carlo samplers (N up to 50,000). Monte Carlo Standard Error (MCSE = sigma / sqrt(N)) gave a minimum sample size of about 10^4 for target precision.
- Stochastic particle-collision model (N = 20,000) varying initial energy, energy loss per collision and collision probability. Mean penetration matched <x> = E0 / (dE * p).
- 20+ SRIM simulations of ion range and straggle versus ion, target and energy. Designed a 50 nm boron implant by superimposing beam energies. Ar-on-GaAs sputtering yield peaks at about 6.7 atoms/ion near 10 keV.

## Contents
Code, notebooks and plots for each experiment go in their own folders (`E1-acoustic-resonator`, `E4-tcad-simulation`, `E8-monte-carlo`).
