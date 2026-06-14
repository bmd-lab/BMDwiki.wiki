# General Protocol: Calculating Band Structures of Materials using HSE06

Calculating smooth, high-resolution hybrid functional (HSE06) band structures in VASP is notoriously difficult. Because exact exchange depends on non-local wavefunctions rather than local charge density, standard non-self-consistent shortcuts (like setting `ICHARG = 11`) are mathematically invalid and lead to severe distortions known as Adaptively Compressed Exchange (ACE) artifacts.

This protocol outlines a robust, four-phase workflow to generate the exact `KPOINTS` file from a `POSCAR`, converge the master wavefunctions, safely heal the ACE distortions without overwriting your master files, and plot the final dispersion while correctly handling Brillouin zone jumps.

## Phase 1: Generating the Explicit KPOINTS File

For HSE06 band structures, VASP requires a single, explicit `KPOINTS` file containing both your uniform Brillouin zone grid (with positive integer weights) and your high-symmetry path (with exactly zero weights). 

Use this `pymatgen` script to generate a mathematically consistent file directly from your crystal structure.

**Important Note:** Do not use `Line-Mode` for hybrid band structures. This script generates the explicit fractional coordinates required to prevent VASP from crashing during the exact exchange evaluation.

```python
import os
from pymatgen.core import Structure
from pymatgen.io.vasp.sets import MPHSEBSSet

def generate_hse_kpoints():
    if not os.path.exists("POSCAR"):
        print("Error: POSCAR file not found in the current directory.")
        return

    # 1. Load the fully relaxed crystal structure
    structure = Structure.from_file("POSCAR")

    # 2. Define grid and path densities
    # Adjust reciprocal_density to match the k-point grid of your standard SCF optimizations.
    custom_kpoints = {
        "reciprocal_density": 64,  # Controls the uniform grid density
        "kpoints_line_density": 40 # Controls the resolution of the zero-weight path
    }

    print("Calculating irreducible uniform points and high-symmetry path...")
    
    # 3. Initialize the HSE06 Band Structure Set
    hse_set = MPHSEBSSet(
        structure,
        user_kpoints_settings=custom_kpoints
    )

    # 4. Write the file
    kpoints = hse_set.kpoints
    kpoints.write_file("KPOINTS")

    print("==========================================")
    print("SUCCESS: 'KPOINTS' has been generated.")
    print(f"Total k-points in this file: {kpoints.num_kpts}")
    print("Check line 2 of the generated file to confirm this exact total.")
    print("==========================================")

if __name__ == "__main__":
    generate_hse_kpoints()