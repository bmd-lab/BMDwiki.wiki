# ⚛️ VASP — fundamentals

This tutorial introduces the basics of **VASP** (the Vienna Ab initio Simulation
Package): the four input files, what VASP does during a run, and the `INCAR`
settings you will meet most often. It uses a simple FCC silicon crystal as a
teaching example. 🧪

> 📘 **Teaching page.** The examples on this page are simplified for learning.
> They are not BMD Compute production settings. BMD Compute is authoritative for
> how BMD VASP calculations are generated and executed; to see the `INCAR`s it
> actually generates, and why, read
> [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs).

---

## 📂 Required Input Files

Before running VASP, you need four key files in your working directory. Each plays a unique role in the simulation process:

```
INCAR  POSCAR  KPOINTS  POTCAR
```

- `INCAR` — what to calculate and how (the settings).
- `POSCAR` — the crystal structure: lattice vectors and atomic positions.
- `KPOINTS` — how to sample the Brillouin zone.
- `POTCAR` — the pseudopotential (PAW dataset) for each element.

All four are **required** for VASP to run properly. Let's look at them one by one. 🔍

---

## 🔁 What VASP Does During a Run

A VASP calculation is built from two nested loops.

1. **The electronic (SCF) loop.** For fixed atomic positions, VASP searches
   for the ground-state electron density self-consistently: it guesses a
   density, builds the potential, solves for the wavefunctions, forms a new
   density and repeats. Each pass is one *electronic step*. The loop stops when
   the total energy changes by less than `EDIFF` between steps, or after `NELM`
   steps.
2. **The ionic loop.** Once the electrons are converged, VASP computes the
   forces on the atoms (and the stress on the cell). In a relaxation it moves
   the atoms (and, if requested, the cell) and starts a new electronic loop.
   Each pass is one *ionic step*. The loop stops when the `EDIFFG` criterion is
   met, or after `NSW` steps.

A **static** (single-point) calculation has only the electronic loop
(`NSW = 0`). A **relaxation** (geometry optimisation) repeats both.

You can follow both loops in the `OSZICAR` file: each electronic step is one
line, and each completed ionic step is summarised on a line starting with its
step number.

---

## 🧠 INCAR — The Brain of VASP

The `INCAR` file is the **main input** file. It controls what kind of calculation VASP performs and how it does it. 🧾 It contains various tags that define algorithms, accuracy settings, and convergence criteria.

Default values exist, but it's best to set parameters yourself. See the [VASP INCAR wiki](https://www.vasp.at/wiki/index.php/INCAR) for full documentation.

### Example: FCC Silicon `INCAR`

> 📘 **Teaching example, not production policy.** The FCC-Si input below is a
> simplified example for learning what each file and tag does. It is not BMD
> Compute production policy. For the `INCAR`s BMD Compute actually generates,
> see [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs).

```bash
System = fcc Si
ISTART = 0 ; ICHARG = 2
EDIFF = 1e-4
ENCUT = 240
ISMEAR = 0 ; SIGMA = 0.1
NCORE = 4
KPAR  = 1
NSW   = 0
```

This is a static calculation (`NSW = 0`) that starts from scratch
(`ISTART = 0` reads no old wavefunctions; `ICHARG = 2` starts from a
superposition of atomic charge densities). The loose `EDIFF` and low `ENCUT`
keep it quick; the sections below explain what each choice means.

There are over 600 possible parameters! Explore them all in the [VASP Manual](https://www.vasp.at/wiki/index.php/The_VASP_Manual).

### ⚡ Plane-Wave Cutoff: `ENCUT` and `PREC`

VASP expands the wavefunctions in plane waves up to a kinetic-energy cutoff,
`ENCUT` (in eV). A higher cutoff means a larger, more complete basis: more
accurate, but slower.

- Every `POTCAR` lists a recommended minimum, `ENMAX`. Use at least this value,
  and more when you need accurate stresses or relaxations of the cell.
- **Convergence test:** compute the total energy at increasing `ENCUT`
  (for example in steps of 50 eV) and stop when the energy per atom changes by
  less than your target accuracy.
- Compare energies only between calculations that use the **same** `ENCUT`
  and `POTCAR`s.
- When the cell changes shape or volume during a relaxation, a too-low cutoff
  gives an artificial stress (Pulay stress). A higher cutoff reduces it.
- `PREC` sets the density of the FFT grids; `PREC = Accurate` is the usual
  choice for reliable forces and stresses.

### 🧮 k-Point Sampling

Properties of a crystal are integrals over the Brillouin zone, which VASP
approximates on a grid of k-points (set in `KPOINTS`, below).

- **Converge the mesh** the same way as `ENCUT`: increase the mesh until the
  energy per atom stops changing.
- Larger real-space cells have smaller Brillouin zones, so they need fewer
  k-points. Metals need denser meshes than insulators.

### 🌡️ Smearing: `ISMEAR` and `SIGMA`

Occupations near the Fermi level have to be assigned somehow on a finite
k-point mesh. `ISMEAR` chooses the method and `SIGMA` (in eV) the width.

- `ISMEAR = 0` — Gaussian smearing. A safe general choice; for semiconductors
  and insulators use a small `SIGMA` (around 0.01–0.05).
- `ISMEAR = -5` — the tetrahedron method with Blöchl corrections. Accurate
  total energies and densities of states, but it needs a uniform k-point mesh,
  `SIGMA` is ignored, and it is not suitable for
  relaxing metals.
- `ISMEAR = 1` or `2` — Methfessel–Paxton smearing, for metals. Never use it
  for semiconductors or insulators.

Check the effect of smearing in `OUTCAR`: the difference between
`energy without entropy` and `free energy TOTEN` should be small.

### 🎯 Convergence Criteria: `EDIFF` and `EDIFFG`

- `EDIFF` — the electronic loop stops when the total energy changes by less
  than this (in eV). `1e-4` is fine for learning; production and
  property calculations typically use `1e-5` to `1e-6`.
- `EDIFFG` — the ionic loop's stopping criterion:
  - a **positive** value is an energy criterion (stop when the energy change
    between ionic steps is below it);
  - a **negative** value is a force criterion (stop when all forces are below
    `|EDIFFG|` in eV/Å), for example `EDIFFG = -0.01`.
- `EDIFFG` only matters when ions move (`NSW > 0`).
- `NELM` is the maximum number of electronic steps; if it is reached, the
  electronic loop has **not** converged.

### 🧗 Ionic Relaxation: `IBRION`, `ISIF` and `NSW`

- `NSW` — maximum number of ionic steps (`0` for a static calculation).
- `IBRION` — how the atoms are moved: `2` is conjugate gradient (robust),
  `1` is quasi-Newton (efficient near the minimum), `-1` means no movement.
- `ISIF` — what may relax: `2` relaxes atomic positions only; `3` relaxes
  positions, cell shape and cell volume.

A relaxation that stops because it reached `NSW` has **not** converged; check
the final forces in `OUTCAR` before using the structure.

### 💾 Restarts and Output Files

- `ISTART` and `ICHARG` control whether VASP starts from scratch or reads a
  previous `WAVECAR` or `CHGCAR`.
- `LWAVE` and `LCHARG` control whether `WAVECAR` (large) and `CHGCAR` are
  written.
- `LORBIT` and `NEDOS` control the projected and total density of states
  written to `DOSCAR`, `PROCAR` and `vasprun.xml`.

### 🖥️ Parallelisation: `NCORE` and `KPAR`

These settings change how the work is split across processors. They should
change speed and memory use, not results.

- `NCORE`: Number of **MPI ranks per band group** (recommended instead of `NPAR` in VASP 6).
  - Choose a divisor of your ranks per k-point group (e.g. 2–6).
- `KPAR`: Parallelization across **k-points**.
  - Must divide both the number of k-points and the total MPI ranks.
  - Safe to use in VASP 6; differences in energy are only roundoff-level.

📌 **Note:**
Older tutorials often suggested `NPAR`. In VASP 6, `NCORE` is the recommended
way to set band parallelisation (`NPAR` and `NCORE` are two ways of setting the
same thing, so set only one). Combine it with `KPAR` for efficient scaling.

---

## 🧱 POSCAR — The Structure File

`POSCAR` defines the **atomic structure** and **lattice geometry**. It’s often the first file you prepare for a new simulation. You can write it manually ✍️ or download it from databases like the [Materials Project](https://next-gen.materialsproject.org/). 🌐

### Example: FCC Silicon `POSCAR`

```
fcc Si:
 3.9
 0.5 0.5 0.0
 0.0 0.5 0.5
 0.5 0.0 0.5
   1
cartesian
0 0 0
```

📌 Notes:
- Lattice constant: `3.9 Å`
- Primitive FCC unit cell  
- 1 Si atom at origin
- This is a simplified teaching structure. Real crystalline silicon has the
  diamond structure, with 2 atoms in its primitive cell.

---

## 🧮 KPOINTS — Brillouin Zone Sampling

The `KPOINTS` file tells VASP **how to sample k-space**, which is key to convergence in electronic structure calculations. ⚡

### Example: Monkhorst-Pack Grid

```
k-points
 0
Monkhorst Pack
 11 11 11
 0 0 0
```

### 🧾 Format Breakdown

1. **Line 1**: Comment  
2. **Line 2**: 0 = automatic generation  
3. **Line 3**: Grid type (e.g. `Monkhorst Pack`)  
4. **Line 4**: Mesh size in 3 directions  
5. **Line 5** *(optional)*: Mesh shift (usually `0 0 0`)

🧠 Use finer meshes for better accuracy—at the cost of computation time.
For hexagonal cells, use a Γ-centred grid (`Gamma` on line 3) rather than
Monkhorst–Pack.

---

## 🧪 POTCAR — The Pseudopotentials

The `POTCAR` file contains element-specific **pseudopotentials** and **exchange-correlation** data.

- Must match the **order** of elements in your `POSCAR` file ✅  
- Combine all needed elements into one file using `cat` 🐱

Example (using PAW PBE 64-bit potentials on the POWER cluster):

```
/bmd/shared/vasp/recommended-potpawPBE64
```

### 🔧 Generate POTCAR

```bash
cat /path/to/Si/POTCAR > POTCAR
```

---

## 🎉 Next Steps

Congrats! 🥳 You’ve now learned the basics of setting up a VASP calculation with:

- 🧠 `INCAR`
- 🧱 `POSCAR`
- 🧮 `KPOINTS`
- 🧪 `POTCAR`

Next:

- See the `INCAR`s BMD Compute actually generates, and why:
  👉 [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs)
- Learn about spin polarisation, DFT+U and other options:
  👉 [BMD Compute Advanced Options](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-Advanced-Options)

Ready to run it on a supercomputer? 🚀 Head over to  
👉 [Tutorial 13](https://github.com/bmd-lab/BMDwiki/wiki/The-SQS-Method)
