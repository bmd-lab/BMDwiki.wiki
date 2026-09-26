# BMD Compute Workflows

> **Authority.** BMD Compute is authoritative for how BMD VASP calculations are
> generated and executed. BMDex supplies curated supporting data, evidence and
> tools. Scientific validation and adoption are separate human review.
>
> This page explains *why* calculations are run as sequences of stages. It does
> not define BMD Compute's workflows. Where BMD Compute's exact sequence or
> hand-off is not yet documented here, the page says so explicitly.

This is the second of four pages:

1. [VASP — fundamentals](https://github.com/bmd-lab/BMDwiki/wiki/VASP): the
   density-functional physics and the core VASP settings.
2. **BMD Compute Workflows** (this page): why calculations are sequences of
   stages and what passes between them.
3. [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs):
   the settings used in individual stages, with Si reference `INCAR`s.
4. [BMD Compute Advanced Options](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-Advanced-Options):
   optional physics and method modifiers.

## Why a calculation is a sequence of stages

A single VASP run answers one kind of question well. Different questions need
settings that pull in different directions:

- **Finding the structure** needs accurate forces and stresses on the
  Born–Oppenheimer surface, many SCF cycles (one per ionic step), and settings
  that behave well while the geometry changes.
- **Computing the energy and density** of that structure needs a
  well-converged basis and Brillouin-zone integration at a *fixed* geometry,
  and the density and potential written to disk for analysis.
- **Computing electronic structure**, such as a density of states or a band
  structure, needs Kohn–Sham eigenvalues at many k-points (a dense uniform
  mesh, or a path through the Brillouin zone) that would be wasteful to use
  during relaxation.

Running these as separate **stages** lets each one use settings suited to its
purpose, and lets expensive stages start from the converged results of cheaper
ones. The stage-by-stage `INCAR` differences are shown on
[BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs).

## What can pass between stages

A later stage can reuse outputs of an earlier one. The main VASP files
involved are:

| From earlier stage | Used by later stage as | Physical content |
| --- | --- | --- |
| `CONTCAR` | `POSCAR` | The relaxed structure (lattice and positions). |
| `CHGCAR` | Starting or fixed charge density (read according to `ICHARG`) | The self-consistent electron density. |
| `WAVECAR` | Starting orbitals (read according to `ISTART`) | The Kohn–Sham orbitals; large files. |

Which of these BMD Compute actually passes, and how, is part of each workflow's
definition. From the four Si reference `INCAR`s alone, we can see that:

- none of the four stages writes `WAVECAR` (`LWAVE = False`);
- the PBE Static Energy stage writes `CHGCAR` (`LCHARG = True`); the PBE
  Geometry Optimisation and both HSE06 stages do not;
- none of the four sets `ISTART` or `ICHARG` explicitly.

> **To be provided (BMD Compute):** for each workflow, which files are copied
> from one stage to the next, and whether a later stage reads a previous
> `CHGCAR` or `WAVECAR`.

## Relaxation, then a static calculation

The most common pattern is a geometry optimisation followed by a static
(single-point) calculation at the relaxed structure. There are two reasons,
both rooted in the fundamentals.

### 1. Pulay stress and the plane-wave basis

The plane-wave basis is defined relative to the **cell**: the allowed
wavevectors **k** + **G** are set by the reciprocal lattice. At the start of a
run VASP chooses the plane waves with kinetic energy below `ENCUT` for the
*initial* cell, and keeps that set fixed during the run.

When a variable-cell relaxation changes the cell, the **G** vectors change with
it. The fixed set of plane waves then corresponds to a different effective
kinetic-energy cutoff (higher if the cell shrinks, lower if it expands), so the
basis is no longer consistent with the nominal `ENCUT`. Because the energy
depends on basis quality, the computed stress picks up a spurious contribution
from basis incompleteness: the **Pulay stress**. It is usually negative
(compressive), so relaxations at too low a cutoff tend to underestimate the
volume.

Two workflow-level choices reduce this:

- **Relax with a cutoff well above `ENMAX`.** The closer the basis is to
  complete, the less the energy depends on it, and the smaller the Pulay
  stress. The Si reference Geometry Optimisation uses `ENCUT = 580.0`.
- **Recompute at the final geometry with a fresh basis.** The static stage
  starts a new run at the relaxed cell, so VASP rebuilds the plane-wave set
  for that cell at the nominal cutoff. The Si reference Static Energy stage
  also uses a higher cutoff, `ENCUT = 620.0`. This reduces the remaining
  basis-set inconsistency and gives a better-converged total energy at the
  final structure; it does not eliminate basis-set error.

### 2. Different occupation methods for forces and for energies

During a relaxation, occupations must vary smoothly as atoms move so that the
forces are consistent; Gaussian smearing (`ISMEAR = 0`) does this, and the Si
reference relaxation uses it. The tetrahedron method (`ISMEAR = -5`) gives
more accurate total energies and densities of states on a uniform mesh, but is
not suitable for relaxing metals. Splitting relax and static lets each stage
use the appropriate method. The energy to report is the one from the static
stage.

## Repeated relaxation

Because the plane-wave set is fixed at the start of each run, a relaxation in
which the volume changes a lot finishes with a basis that no longer matches
its cell. A standard remedy is to **relax again**, starting from the relaxed
structure: the second run rebuilds the basis for the new cell, so any further
change in the structure reflects the physics rather than the basis drift. If
the second relaxation barely changes the structure, the result is
self-consistent with respect to the basis; if it changes significantly, the
first result was not reliable.

> **To be provided (BMD Compute):** whether, and when, BMD Compute runs
> repeated (for example two consecutive) geometry optimisations, and how the
> second stage's inputs differ from the first. The Si reference Geometry
> Optimisation `INCAR` is labelled "Stage 2", which indicates it was the second
> stage of its workflow, but the preceding stage was not supplied.

## From a static calculation to a density of states or band structure

### Semilocal functionals (PBE): non-self-consistent

With a semilocal functional the Kohn–Sham Hamiltonian depends only on the
density. Once the density is converged on a uniform k-mesh, the effective
potential is fixed, and eigenvalues can then be computed at any other k-points
by diagonalising the Hamiltonian in that fixed potential, without updating the
density. This **non-self-consistent** step makes it cheap to use a much denser
mesh for a density of states, or a line through high-symmetry points for a
band structure. In VASP this is done by reading a previous `CHGCAR` with
`ICHARG = 11`.

> **To be provided (BMD Compute):** the PBE Density of States and PBE Band
> Structure workflows, and their reference `INCAR`s.

### Hybrid functionals (HSE06): self-consistent with zero-weight k-points

With a hybrid functional the exact-exchange operator is built from the
**orbitals** at all k-points of the mesh, not from the density alone. A
charge density on its own is therefore not enough to fix the Hamiltonian, and
the non-self-consistent route above does not apply.

The standard approach is to run the hybrid calculation **self-consistently** on
a regular, weighted k-point mesh and to append the extra k-points (a
high-symmetry path for a band structure) with **zero weight**. The zero-weight
points get eigenvalues from the self-consistent Hamiltonian but do not
contribute to the density. The manual walk-through in
[Calculating Band Structure in VASP](https://github.com/bmd-lab/BMDwiki/wiki/Calculating-Band-Structure-in-VASP)
shows this procedure step by step as a teaching example.

The Si reference HSE06 Density of States and Band Structure `INCAR`s are both
labelled "Stage 2", and both are static (`NSW = 0`).

> **To be provided (BMD Compute):** the first stage of the HSE06 Density of
> States and HSE06 Band Structure workflows, what (if anything) the second
> stage takes from it, and the k-point construction BMD Compute uses for each.

## Summary of what is still to be documented

The following workflow details are not yet on this page and need to come from
BMD Compute:

- [ ] The full list of BMD Compute workflows and the ordered stages in each.
- [ ] Which files each stage hands to the next (`CONTCAR`, `CHGCAR`, `WAVECAR`),
      and how they are read.
- [ ] Whether and when repeated geometry optimisation is used.
- [ ] The first stage of the HSE06 Density of States and Band Structure
      workflows.
- [ ] The PBE Density of States and Band Structure workflows.
- [ ] The `KPOINTS` construction for each stage.

## Related pages

- [VASP — fundamentals](https://github.com/bmd-lab/BMDwiki/wiki/VASP)
- [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs)
- [BMD Compute Advanced Options](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-Advanced-Options)
- [BMD Agent](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Agent)
