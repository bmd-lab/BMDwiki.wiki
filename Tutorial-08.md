# VASP

This tutorial provides an introduction to the basics of **VASP** and its usage. We will guide you through running your first VASP calculation, using an FCC silicon crystal as an example.

## Required Input Files

Before running calculations with VASP, several essential files must be present in your working directory. These serve distinct purposes and are **all required** for VASP to function properly. The four key files are:

```
INCAR  POSCAR  KPOINTS  POTCAR
```

---

## INCAR

The `INCAR` file is the **primary input** for VASP. It controls the tasks to be performed and how they are executed, using various tags to specify algorithms and define parameters. If not explicitly set, VASP uses default values listed in the [VASP INCAR wiki page](https://www.vasp.at/wiki/index.php/INCAR).

Example `INCAR` for the FCC silicon structure:

```
System = fcc Si
ISTART = 0 ; ICHARG = 2
EDIFF = 1e−4
EDIFFG = 1e-3 # EDIFF × 10
ENCUT = 240
ISMEAR = 0 ; SIGMA = 0.1
NPAR = 4
NSW = 0
```

### Key Flags Explained

- `EDIFF`: Convergence criterion for the **electronic** density.
- `EDIFFG`: Convergence criterion for **ionic relaxation**.
- `NSW`: Maximum number of ionic steps to take if `EDIFFG` isn't met.

There are over 300 available tags. Refer to the [VASP manual](https://www.vasp.at/wiki/index.php/The_VASP_Manual) for a complete explanation.

---

## POSCAR

The `POSCAR` file defines the **lattice geometry** and **atomic positions**. It's typically the first file created and can be written manually or downloaded from databases such as the [Materials Project](https://next-gen.materialsproject.org/).

Example `POSCAR` for FCC silicon:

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

- Lattice parameter: 3.9 Å
- Unit cell: Primitive FCC
- Atom count: 1 (Si)

---

## KPOINTS

The `KPOINTS` file defines the **k-point mesh** used to sample the Brillouin zone. This is critical for ensuring convergence in electronic structure calculations.

Example `KPOINTS` file:

```
k-points
 0
Monkhorst Pack
 11 11 11
 0 0 0
```

### Format Breakdown

1. **Line 1**: Comment describing the k-point scheme  
2. **Line 2**: 0 = automatic generation  
3. **Line 3**: Mesh type (`Monkhorst Pack`)  
4. **Line 4**: Subdivisions (e.g., 11×11×11)  
5. **Line 5** *(optional)*: Mesh shift (usually left as `0 0 0`)

---

## POTCAR

The `POTCAR` file contains the **pseudopotentials** and **exchange-correlation functional** information for each element. It must include **all elements listed in the POSCAR file**, in the **exact same order**.

In this tutorial:
- Pseudopotentials: PAW method  
- Exchange-correlation: PBE functional  
- Source (on POWER cluster):

```
/bmd/shared/vasp/recommended-potpawPBE64
```

You can concatenate POTCAR files using `cat`:

```bash
cat /path/to/Si/POTCAR > POTCAR
```

---

## ✅ Next Steps

Congratulations! You’ve now learned the basic setup for running a VASP calculation.

To continue, learn how to use **VASP on the POWER cluster** in  
👉 [Tutorial 9: VASP on POWER](https://github.com/bmd-lab/tutorials/wiki/Tutorial-09)
