# How to Calculate a Band Structure in VASP Using the HSE06 Hybrid Functional

Calculating band structures with hybrid functionals like HSE06 in VASP is computationally demanding but provides significantly more accurate band gaps compared to standard GGA functionals. Because hybrid calculations evaluate exact exchange, the standard non-self-consistent approach used for PBE band structures requires a different workflow. 

This tutorial walks you through the process, starting with the crucial first step: generating the converged ground-state charge density and wavefunctions.

## Prerequisites and Best Practices

Before starting the Self-Consistent Field (SCF) calculation, ensure you have addressed the following:

* **Relaxed Structure:** Your input structure (`POSCAR`) must be fully relaxed beforehand. Ideally, this relaxation should also be done using the HSE06 functional to ensure the lattice parameters and atomic positions are consistent with the electronic structure you are about to calculate.
* **Primitive Unit Cell:** Always use the primitive unit cell rather than a conventional cell. Hybrid functional calculations scale poorly with the number of atoms and k-points. Reducing your system to the smallest possible primitive cell is essential to keep the computational cost manageable.

## Step 1: The HSE06 SCF Calculation

The goal of this first step is to obtain a highly accurate, converged ground state. This run will generate the `CHGCAR` and `WAVECAR` files, which are absolutely required for the subsequent band structure calculation.

### Example Input Files: Bulk Silicon

To make this concrete, let us look at the structural and k-point inputs for bulk silicon. 

### The POSCAR File

Here is the `POSCAR` for the primitive cell of silicon. Notice that it contains only 2 atoms. Using this minimal representation is crucial for hybrid calculations to keep the computational cost manageable.

```text
Si2
1.0
  -0.0000000000000002    2.7218511864697263    2.7218511864697263
   2.7218511864697263    0.0000000000000000    2.7218511864697263
   2.7218511864697263    2.7218511864697263    0.0000000000000003
Si
2
direct
   0.2500000000000002    0.2500000000000001    0.2500000000000000 Si
   0.0000000000000000    0.0000000000000000    0.0000000000000000 Si
```

### The KPOINTS File

For the SCF step, a uniform grid is required to accurately sample the Brillouin zone and converge the charge density. An 8x8x8 Gamma-centered mesh is an excellent choice for the primitive cell of bulk silicon.

```text
Si
0
Gamma
8 8 8
0 0 0
```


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
```

### Breakdown of Important INCAR Parameters

Understanding the parameters in the `INCAR` file is crucial for a successful hybrid calculation. Here is a detailed breakdown of the key flags used in this SCF step:

#### 1. Defining the HSE06 Functional
* **`LHFCALC = True`**: Activates the Hartree-Fock (exact exchange) routine.
* **`GGA = Pe`**: Specifies the PBE generalized gradient approximation for the correlation part.
* **`AEXX = 0.25`**: Sets the fraction of exact exchange to 25%, which is standard for HSE06.
* **`HFSCREEN = 0.2`**: Defines the range-separation (screening) parameter to 0.2 Å^-1. 

#### 2. Precision and Basis Set Settings
* **`ENCUT = 520`**: The plane-wave cutoff energy. Always check your specific POTCAR recommendations, but 520 eV is generally a safe, high-quality default.
* **`PREC = Accurate`**: Ensures a fine FFT grid is used to avoid aliasing errors, which is critical for accurate forces and stresses.
* **`PRECFOCK = Normal`**: Controls the FFT grid for the exact exchange calculation. `Normal` provides an excellent balance of accuracy and computational cost.
* **`LASPH = True`**: Includes non-spherical contributions within the PAW spheres. This is absolutely essential for accurate band gaps in hybrid calculations, especially for d-block and f-block elements.
* **`LREAL = False`**: Forces projection in reciprocal space. For small primitive cells, this is faster and more accurate.

#### 3. Electronic Convergence and Minimization
* **`ALGO = All`**: Selects the electronic minimization algorithm. Standard Davidson (`Normal`) often struggles with exact exchange. `All` (or `Damped`) is highly recommended for hybrid functionals to ensure stable convergence.
* **`EDIFF = 1e-06`**: Sets a tight electronic convergence criterion (1e-6 eV). Since this SCF run provides the foundation for the entire band structure, a strictly converged ground state is critical.
* **`NELM = 200`**: Sets a high maximum number of electronic self-consistency steps, allowing the HSE06 calculation enough iterations to converge.

#### 4. Smearing Settings
* **`ISMEAR = 0`**: Uses Gaussian smearing, which is the correct and safest choice for semiconductors and insulators like bulk silicon.
* **`SIGMA = 0.03`**: Sets a small smearing width to prevent unphysical entropy contributions to the total energy while aiding electronic convergence.

#### 5. Crucial Outputs for the Band Structure Step
* **`LWAVE = True` & `LCHARG = True`**: Writes the exact wavefunctions (`WAVECAR`) and charge density (`CHGCAR`). Both files are required to initialize the subsequent non-self-consistent band structure run.
* **`LMAXMIX = 4`**: Writes and mixes the charge density up to l=4 (d-orbitals). If working with f-block elements, increase this to 6. This parameter significantly improves convergence in subsequent steps that read the `CHGCAR`.

### The POTCAR File
`POTCAR` file could be obtained from the shared BMD directory, or wherever you get your `POTCAR`s from.

## Step 2: The HSE06 non-SCF Calculation

