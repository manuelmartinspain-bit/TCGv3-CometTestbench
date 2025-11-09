# TCGv3-CometTestbench
Official v3 Testbench: Code for validating the Tensor-Covariant Gravity model using astrometric data from interstellar comets.
Project Authorship

What the Project Does
The TCGv3-CometTestbench project is the official repository containing the production code for the Tensor-Covariant Gravity (TCG) Theory, version 3 ($\mathbf{v3}$).
The code simulates the orbital dynamics of interstellar comets (e.g., 3I/ATLAS) under a new equation of motion that includes the Constitutive Thrust ($\mathbf{a}_{\Phi}$). Instead of using ad hoc parameters for anomalous acceleration ($A_1$), the model introduces a single universal constant ($\mathbf{\beta = 8.3 \times 10^{-5}}$) that couples the comet's density to the solar gravitational field.
The central file is simulation_orthodox.py, which implements the hybrid model: $\mathbf{a}_{\text{ng}} = \mathbf{a}_{\text{out}}$ (Sekanina outgassing) $+\mathbf{a}_{\Phi}$ (TCG Thrust).

Why is it Useful (Scientific Impact)?
This project is useful because it:
    1. Reduces Phenomenology: Lessens the standard model's reliance on Marsden's empirical $A_1$ parameter by offering a unified physical mechanism.
    2. Astrometric Validation: Demonstrates that TCG v3 reproduces the trajectory of 3I/ATLAS with precision comparable to the JPL solution ($\text{RMSE} < 0.4 \text{ arcsec}$).
    3. Clear Falsifiability: Offers an extreme and verifiable prediction: TCG v3 dramatically diverges from standard physics for interstellar comets with very close solar perihelia ($q \leq 0.1 \text{ au}$). Its usefulness is to serve as a test bench to refute or validate the theory with future observations.

How to Get Started (Replicate the Experiment)
To replicate the astrometric validation experiment:
    1. Clone the Repository:
    2. Requirements: Ensure you have Python 3.x, NumPy, and the REBOUND orbital integrator installed.
    3. Quick Execution: Run the orthodox validation script.

Where to Get Help and Support
    • Code Issues: Open an Issue on this GitHub repository if you find execution errors, broken dependencies, or wish to propose optimizations.
    • Scientific/Theoretical Inquiries: Direct your questions and comments regarding the TCG theory to the Project Author via the contact information provided in the associated paper.
    • Reference Paper: Consult the detailed analysis and full equations in our paper: [arXiv:2504.XXXXX].

Maintenance and Contributions
This project is maintained by the Dr. Manuel Martín Morales Plaza.
We welcome all contributions from the astrophysics and orbital dynamics community. If you wish to contribute code, bug fixes, or implement new $g(r)$ functions, please open a Pull Request (PR). The code is governed by the MIT License, allowing for maximum collaboration and reuse.
