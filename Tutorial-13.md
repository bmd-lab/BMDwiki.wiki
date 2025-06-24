## Introduction to SQS and Disordered Materials


Disordered materials and alloys have atoms that are mixed randomly, not arranged in a perfect repeating pattern. That means there’s no long-range periodic order like in crystals. Instead of knowing exactly where each atom is, we can only describe the overall statistics, how often each type of atom shows up, and where it's likely to be.
To simulate this kind of randomness, experimentalists often use fractional occupancies, where a single site is shared between different elements according to the composition, for example 50% Cu and 50% Mn at the same site.

Ab initio software like VASP work with structures where each atom is placed at a specific, well-defined position. These software tools also often require that the structure has periodic boundaries. However, many real materials, such as disordered alloys, do not follow this kind of perfect order.

The Special Quasirandom Structures (SQS) method, introduced by Alex Zunger in 1990 [^1], solves this problem by creating a larger repeating structure (called a supercell) that mimics the randomness of a disordered atomic arrangement. This allows us to model disordered materials in a way that still fits within the rules of ab initio simulation methods like VASP.

SQS begins with a known crystal structure, called a framework structure, where site positions are fixed. Instead of changing where sites are located, SQS changes which atom types (species) are placed at each site. It tries many different combinations, shuffling the atom types around the fixed sites.

The goal is to find the arrangement that best matches the statistics of a truly random structure, based on how atoms are distributed at different distances. In this way, SQS creates a periodic model that closely resembles the real disorder found in alloys and mixed materials.

## How SQS Measures Randomness: Correlation Functions

The SQS method is based on the idea of **correlation functions**, which help measure how atoms are arranged in a structure. These functions describe how often certain combinations of atoms appear at different distances from each other.

In a binary alloy (with two elements, like A and B), correlation functions look at things like:

- How often you see A-A pairs, B-B pairs, or A-B pairs
- How these pairs show up across different distances (1st, 2nd, 3rd neighbours etc.)
- Groupings of 3 or 4 atoms (called clusters) and how often they occur

By comparing these statistics to those of a truly random alloy, SQS can return the periodic, finite supercell with the maximum disorder atomic arrangement that simulation tools like VASP can use.

## SQS Implementation with ATAT

We use the [Alloy Theoretic Automated Toolkit (ATAT)](https://www.brown.edu/Departments/Engineering/Labs/avdw/atat/) to perform SQS calculations. ATAT uses a Monte Carlo algorithm to efficiently search for atomic arrangements that match the statistics of a random alloy, without having to test every possible configuration.

Here’s a simplified overview of the steps ATAT follows:

1. Start with a supercell based on a known crystal structure, with atom types placed randomly.  
2. Calculate the correlation functions for the current arrangement. 
3. Randomly swap two atoms of different types (e.g., swap a Cu with a Mn).  
4. Recalculate the correlation functions after the swap.  
5. Accept or reject the swap based on how much it improves the match to the target random structure.  
6. Repeat steps 3–5 many times, gradually finding a better arrangement.

This Monte Carlo approach helps ATAT find an atomic configuration that gives a maximum disorder configuration.

## Setting Up ATAT on the Cluster

To run ATAT on our group’s cluster, you need to update your `~/.bashrc` file so the system knows where to find the ATAT tools and where to find our shared Python scripts that use it.

### Step 1: Add these lines to your `~/.bashrc` file

```bash
### ----------- ATAT ----------- ###
export PATH=/bmd/shared/atat/bin/:$PATH
export PYTHONPATH=$PYTHONPATH:/bmd/shared/python_func/
### ---------------------------- ###
```

The first line (PATH) adds the ATAT executables (like mcsqs, maps, etc.) to your terminal’s command search path.

The second line (PYTHONPATH) makes our shared Python scripts available, including tools built with pymatgen's SQSTransformation class that use ATAT behind the scenes through its syntax.

### Step 2: Apply the changes

After pasting those lines, reload your environment so the changes take effect immediately with:

```bash
 source ~/.bashrc
```

### Step 3: Check that ATAT is available

To confirm that the ATAT executables are correctly set up, run:

```bash
which mcsqs
```

You should see something like:

```bash
/bmd/shared/atat/bin/mcsqs
```
This means your shell can find the ATAT tools and you're good to move on to the next step.

## Setting Up an SQS Calculation

To get started with SQS generation, make sure you have these two things in your working directory:

1. A `POSCAR` file — your desired framework structure.
2. A job script to submit to the queue that runs the calculation.

---

### Example Job Script

Here’s a minimal SLURM job script you can copy and tweak:

```bash
#!/bin/bash
#SBATCH --partition=power-leeburton
#SBATCH --account=power-leeburton-users
#SBATCH --job-name=sqs-binary
#SBATCH --time=36:00:00
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --mem=12GB

ulimit -s 81920

# Load and activate Python environment
module load mamba > /dev/null
mamba activate /bmd/nadavmoav/envs/pymatgen-env

# Start logging
date > log

# Run the SQS generator script
python -u /bmd/shared/python_func/generate-binary-sqs.py \
  --species ELEMENT_A ELEMENT_B \
  --compositions MIN MAX STEP \
  --scaling 20 \
  >> log
```

### Flag Breakdown
```bash
--species ELEMENT_A ELEMENT_B
```
* Required.

* These are the two chemical elements involved in the substitution.

* `ELEMENT_A` must already be in your POSCAR.

*  It means: “I want the sites currently occupied by `ELEMENT_A` to be randomly filled with a mix of `ELEMENT_A` and `ELEMENT_B`.”



```bash
--compositions VALUE  or  MIN MAX STEP
```
* Required.

* Accepts a single value (fixed composition) or a sweep range.

* It means: “I want the sites currently occupied by `ELEMENT_A` to be randomly filled with a mix of `ELEMENT_A(compositions)` and `ELEMENT_B(1-compositions)`.”

* Examples:
    *  `--compositions 0.825`

    *  `--compositions 0.60 0.90 0.05 → will try: 0.60, 0.65, ..., 0.90`

```bash
--scaling INT  or  INT INT INT
```
* Required.

* You can either:

    * Use a single integer to scale total atom count (e.g., `--scaling 4` turns 8 atoms → 32 atoms)

    * Or give a 3D shape like `--scaling 2 2 2` to set supercell size in each direction.

### Other Optional Flags
These all have defaults, so unless you're tuning things heavily, you can skip them:

```bash
--search-time 180       # in seconds (default: 180)
--temperature 1.0       # Monte Carlo T (default: 1.0)
--wr 1.0                # raw error weight
--wn 1.0                # normalized error weight
--wd 0.0                # cluster size decay
--tol 1e-3              # tolerance on correlation matching
```
### What You Usually Care About
You can often just simplify your command to:

```bash
  --species ELEMENT_A ELEMENT_B \
  --compositions MIN MAX STEP \
  --scaling 2 2 2
```
This is typically all you need to adjust.

### Output Files

For every composition you request, the script will generate a `.vasp` file containing the SQS structure.

The filenames follow this pattern:

```bash
sqs_structure_<X><ELEMENT_A>.vasp
```
`<X>` = the percentage of `ELEMENT_A`, e.g. `80`, `82.5`, `95`

`<ELEMENT_A>` = the first species you specified in `--species`
(This is the species being partially substituted)

## 🧹 Sorting Output Files

When using ATAT to generate SQS structures, the atom ordering in the output file can be messy. For example, you might see something like this:

```
Mo Hf Mo Hf Mo Hf Mo Hf Mo Hf Mo Hf Mo C
3 1 7 3 4 1 2 1 10 1 4 1 2 20
```


This inconsistent species order can cause problems in downstream VASP calculations.


###  How to fix it

After generating each `.vasp` file, run the sorting script to reorder atoms by species:

```bash
python /bmd/shared/python_func/sort-poscar-by-species.py <output-file>
 ```
This will create a new file with the same name plus a `-sorted` suffix. For example:

```python
sqs_structure_80.0Mo.vasp  →  sqs_structure_80.0Mo-sorted.vasp

```

Once sorted, the structure is clean and ready to be used as a `POSCAR` for your `VASP` calculations.

##  Verifying the Structure

To be sure the sorted SQS structure still matches your original framework,  
you can use the `StructureMatcher` tool from the previous tutorial.

Just make sure to enable supercell detection by setting:

```python
StructureMatcher(
    comparator=FrameworkComparator(),
    attempt_supercell=True
)
```
This ensures that even if the SQS is a scaled version of your original structure, it will still be recognized as a valid match.


You can use the following documentation as your guide or look into SQS in [pymatgen documentation](https://pymatgen.org/pymatgen.transformations.html):

```
--species ELEMENT_A ELEMENT_B
# Required.
# Two chemical species to define binary substitution:
#   - ELEMENT_A: Atom type to be partially substituted (must exist in POSCAR)
#   - ELEMENT_B: Atom to substitute into ELEMENT_A sites
#
# For composition c, a substitution dictionary is built as:
#   { ELEMENT_A: { ELEMENT_A: c, ELEMENT_B: 1 - c } }

--compositions VALUE or [min max step]  (float)
# Required.
# Accepts either:
#   - A single value: fixed composition
#   - Three values: interpreted as [min max step] to sweep through multiple compositions
#
# Example:
#   --compositions 0.825
#   --compositions 0.60 0.90 0.05 → [0.60, 0.65, 0.70, ..., 0.90]

--scaling INT or INT INT INT
# Required.
# Defines how to construct the SQS supercell. Two formats:
#   a. Preferred: a single integer scaling factor that scales the total number of atoms.
#      For example, if the POSCAR has 8 atoms:
#        --scaling 4 → supercell with 32 atoms
#   b. Advanced: a list of three integers specifying supercell shape along lattice vectors.
#      For example:
#        --scaling 2 1 1 → supercell of size 2a × b × c

--search-time FLOAT
# Optional. Default: 180.
# Time in seconds to allow for mcsqs Monte Carlo search.
# Controls how long to search for the best SQS.

--temperature FLOAT
# Optional. Default: 1.0
# Monte Carlo temperature (`T`) used in the optimization.
# Higher values allow more exploration; lower values enforce stricter matching.

--wr FLOAT
# Optional. Default: 1.0
# Weight applied to the raw range error term in the objective function.

--wn FLOAT
# Optional. Default: 1.0
# Weight applied to the normalized error term.
# (deviation divided by expected range squared)

--wd FLOAT
# Optional. Default: 0.0
# Weight decay as a function of cluster diameter.

--tol FLOAT
# Optional. Default: 1e-3
# Tolerance for stopping criteria based on correlation function match.

```
Congratulations, you should now have SQS working on the POWER cluster. Now you can move on to [Tutorial 14](https://github.com/bmd-lab/tutorials/wiki/Tutorial-14)!


[^1]: A. Zunger, S.-H. Wei, L. G. Ferreira, and J. E. Bernard, *Phys. Rev. Lett.* **65**, 353 (1990).

