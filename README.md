# Analysis of Orthogonal Systems in Sobolev Spaces

![Maple](https://img.shields.io/badge/Language-Maple-red)
![Math](https://img.shields.io/badge/Field-Functional%20Analysis-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

This project explores the construction and analysis of orthogonal polynomial systems under different inner products, with a specific focus on **Sobolev spaces**. It was developed as part of the Functional Analysis course at the Technical University of Madrid (UPM).

The main goal is to analyze how the introduction of derivatives in the inner product (Sobolev norms) and the use of degenerate weights affect the properties of the resulting orthogonal basis.

## Mathematical Background

The study compares three different inner products defined on the interval $t \in [-1, 1]$ with a degenerate weight $w(t) = t^{20}$:

1.  **Standard Weighted Space ($N_0$):**
    $$\langle \varphi, \psi \rangle_{N_0} = \int_{-1}^{1} \varphi(t)\psi(t) t^{20} \ dt$$
    *Characteristics:* Standard $L^2_w$ orthogonality, but the weight vanishes at the origin.

2.  **Point-Derivative Space ($N_1$):**
    $$\langle \varphi, \psi \rangle_{N_1} = \langle \varphi, \psi \rangle_{N_0} + \varphi'(0)\psi'(0)$$
    *Characteristics:* Adds control over the derivative at the origin.

3.  **Sobolev-Type Space ($S$):**
    $$\langle \varphi, \psi \rangle_{S} = \langle \varphi, \psi \rangle_{N_0} + \int_{-1}^{1} \varphi'(t)\psi'(t) t^{20} \ dt$$
    *Characteristics:* Full Sobolev inner product involving the $L^2_w$ norm of the derivatives.

## Key Features

- **Gram-Schmidt Implementation:** Custom algorithm implemented in **Maple** to generate orthogonal bases for each space up to degree $N=10$.
- **Symbolic Computation:** Exact calculation of inner products and norms avoiding numerical errors.
- **Approximation Analysis:**
    - Study of the roots distribution of the polynomials (zeros).
    - Analysis of the approximation capability for continuous and discontinuous functions.
    - Visualization of the "Gibbs phenomenon" and convergence issues near the singularity of the weight.

## Repository Structure

- `src/`: Contains the **Maple worksheet (.mw)** with the source code and a PDF export for quick viewing without Maple software.
- `docs/`: Contains the detailed **Mathematical Report** (Memoria) and the **Slides** (Presentación) used for defense.
    - *Note: The documentation files are currently in Spanish.*

## Results Highlights

The analysis demonstrates that the **Sobolev inner product ($S$)** produces significantly smoother polynomials with better numerical conditioning compared to the standard weighted norm ($N_0$), due to the penalty on the derivative growth. The project also visualizes how the degenerate weight $t^{20}$ creates a "blind spot" at the origin, affecting convergence for functions with local perturbations.

## Author

**María Sáez Díaz**

*Degree in Mathematics and Computer Science*

*Universidad Politécnica de Madrid (UPM)*

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
The academic report and presentation are shared for educational portfolio purposes.
