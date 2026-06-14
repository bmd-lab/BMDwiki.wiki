# How to Calculate a Band Structure in VASP Using the HSE06 Hybrid Functional

Calculating band structures with hybrid functionals like HSE06 in VASP is computationally demanding but provides significantly more accurate band gaps compared to standard GGA functionals. Because hybrid calculations evaluate exact exchange, the standard non-self-consistent approach used for PBE band structures requires a different workflow. 

This tutorial walks you through the process, starting with the crucial first step: generating the converged ground-state charge density and wavefunctions.

## Prerequisites and Best Practices

Before starting the Self-Consistent Field (SCF) calculation, ensure you have addressed the following:

* **Relaxed Structure:** Your input structure (`POSCAR`) must be fully relaxed beforehand. Ideally, this relaxation should also be done using the HSE06 functional to ensure the lattice parameters and atomic positions are consistent with the electronic structure you are about to calculate.
* **Primitive Unit Cell:** Always use the primitive unit cell rather than a conventional cell. Hybrid functional calculations scale poorly with the number of atoms and k-points. Reducing your system to the smallest possible primitive cell is essential to keep the computational cost manageable.

## Step 1: The HSE06 SCF Calculation

The goal of this first step is to obtain a highly accurate, converged ground state. This run will generate the `CHGCAR` and `WAVECAR` files, which are absolutely required for the subsequent band structure calculation.

### The INCAR File

Below is the `INCAR` file optimized for an HSE06 static calculation. 

```text
# HSE06 Functional Parameters
LHFCALC = True
GGA = Pe
AEXX = 0.25
HFSCREEN = 0.2

# Electronic Convergence and Basis Set
ENCUT = 520
PREC = Accurate
PRECFOCK = Normal
LASPH = True
LREAL = False
EDIFF = 1e-06
NELM = 200
ALGO = All

# Smearing and Spin
ISPIN = 1
ISMEAR = 0
SIGMA = 0.03

# Ionic Relaxation (Static Calculation)
IBRION = -1
NSW = 0

# Output and Convergence Aids
ICHARG = 2
LCHARG = True
LWAVE = True
LELF = True
LAECHG = True
LMAXMIX = 4

# Potential Outputs
LVTOT = True
LVHAR = True