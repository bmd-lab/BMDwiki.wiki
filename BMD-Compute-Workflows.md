# BMD Compute Workflows

> **Authority.** BMD Compute is authoritative for how BMD VASP calculations are
> generated and executed. BMDex supplies curated supporting data, evidence and
> tools. Scientific validation and adoption are separate human review.
>
> This page explains *why* BMD Compute's workflows are built from the stages
> they contain. It does not define them. Where an implementation detail is not
> documented here, the page says so explicitly.

This is the second of four pages:

1. [VASP — fundamentals](https://github.com/bmd-lab/BMDwiki/wiki/VASP): the
   density-functional physics and the core VASP settings.
2. **BMD Compute Workflows** (this page): why calculations are sequences of
   stages and what passes between them.
3. [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs):
   the settings used within individual stages, with Si reference `INCAR`s.
4. [BMD Compute Advanced Options](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-Advanced-Options):
   optional physics and method modifiers.

## The four workflows

In BMD Compute you choose a workflow by the **result you want**. Each workflow
is a fixed sequence of stages; each stage is a separate VASP run.

| Desired output | Stages, in order |
| --- | --- |
| Static Energy | Static Energy |
| Geometry Optimisation | Geometry Optimisation → Geometry Optimisation |
| Density of States | PBE Geometry Optimisation → HSE06 Static Energy → HSE06 Density of States |
| Band Structure | PBE Geometry Optimisation → HSE06 Static Energy → HSE06 Band Structure |

The stage-by-stage settings are on
[BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs).
That page shows Si reference `INCAR`s for a PBE Geometry Optimisation, a PBE
Static Energy, an HSE06 Density of States and an HSE06 Band Structure stage.
A reference for the HSE06 Static Energy stage has not been added yet.

## Why a calculation is a sequence of stages

A single VASP run answers one kind of question well, and different questions
need settings that pull in different directions:

- **Finding the structure** means following forces and stresses downhill on
  the Born–Oppenheimer energy surface. It needs one self-consistent (SCF)
  solution per ionic step, and settings that behave well while the geometry
  changes.
- **Establishing the electronic ground state** of a fixed structure needs a
  well-converged basis and Brillouin-zone integration at that geometry.
- **Spectral quantities**, such as a density of states or a band structure,
  need Kohn–Sham eigenvalues on k-point sets chosen for that purpose.

Splitting these into stages lets each run use settings suited to its job, and
lets expensive stages start from the results of cheaper ones.

### What passes between stages, conceptually

Two kinds of information can pass from one stage to the next:

- **The structure**: the lattice vectors and atomic positions at the end of a
  stage (in VASP, the `CONTCAR` of one run can become the `POSCAR` of the next).
- **The electronic state**: the converged density and orbitals (in VASP these
  can be written to `CHGCAR` and `WAVECAR` and read by a later run).

For each workflow below, the page describes what passes **conceptually**.
Exactly which files BMD Compute copies between stages, and how a later stage
reads them (for example through `ICHARG` or `ISTART`), is **not specified
here**. For reference, none of the four Si reference `INCAR`s sets `ISTART` or
`ICHARG`, and none writes `WAVECAR` (`LWAVE = False`).

---

## Static Energy

**Stages:** Static Energy.

**Scientific result.** The self-consistent ground state of the structure you
supply, at fixed geometry: its total energy, electron density and electronic
structure on the calculation's k-point mesh.

**Why there are no prerequisite stages.** The structure is taken as given. This
is the right workflow when the structure is already the one you want to study,
for example an experimental structure or one relaxed with consistent settings
elsewhere. The energy is only as meaningful as the structure: a static energy
of an unrelaxed structure is not an equilibrium energy.

**What passes between stages.** Nothing; there is one stage.

The Si reference PBE Static Energy `INCAR` is labelled "Stage 1" and is shown
on [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs).

---

## Geometry Optimisation

**Stages:** Geometry Optimisation → Geometry Optimisation.

**Scientific result.** The equilibrium structure (lattice vectors and atomic
positions) at the level of theory used, together with its energy. This is the
structure at which forces vanish and the stress is zero, to within the
convergence criteria.

**Why there are two relaxation stages.** A variable-cell relaxation changes the
cell, and the plane-wave basis is tied to the cell. Running a second
relaxation from the result of the first is a well-established way to deal with
the resulting basis-set error (Pulay stress), explained below. Restarting can
also help for other reasons, for example when the first run starts far from
equilibrium. The reasons given here are the general physics; BMD Compute's own
rationale for the second stage is not stated beyond the sequence itself.

The Si reference Geometry Optimisation `INCAR` is labelled "Stage 2", so it is
the second of the two relaxations. It relaxes positions, cell shape and volume
(`ISIF = 3`). The first stage's `INCAR` has not been supplied, so whether the
two stages use identical settings is **not specified here**.

**What passes between stages.** The structure: the second relaxation starts
from the structure at the end of the first.

### Pulay stress

The plane waves in the basis are e<sup>*i*(**k**+**G**)·**r**</sup>, with
**G** the reciprocal-lattice vectors. At the start of a run, VASP selects the
**G** vectors whose kinetic energy ħ²|**k**+**G**|²/2*m* lies below `ENCUT`
for the *initial* cell, and it keeps that same set of plane waves for the whole
run.

When a variable-cell relaxation changes the cell, the reciprocal lattice
changes with it, so the kinetic energies of the retained plane waves change.
If the cell contracts, **G** vectors lengthen and the fixed set now reaches
above the nominal cutoff; if the cell expands, it falls short of it. The basis
is therefore no longer the one a fresh run at `ENCUT` would use for the new
cell.

In a complete basis this would not matter. In a truncated basis, the total
energy depends on how complete the basis is, and the stress (a derivative of
the energy with respect to strain) picks up a contribution from that
dependence rather than from the physics. This spurious contribution is the
**Pulay stress**. It can be estimated from how the energy depends on the
cutoff,

σ<sub>Pulay</sub> ≈ (2/3) (*E*<sub>cut</sub> / Ω) ∂*E*/∂*E*<sub>cut</sub>,

where Ω is the cell volume. Because the energy decreases as the cutoff
increases, this term acts to shrink the cell, which is why relaxations at too
low a cutoff tend to underestimate the equilibrium volume.

Two things reduce it:

- **A cutoff well above the POTCAR's recommended `ENMAX`.** The closer the
  basis is to complete, the smaller ∂*E*/∂*E*<sub>cut</sub> and so the smaller
  the Pulay stress. The Si reference Geometry Optimisation uses
  `ENCUT = 580.0`.
- **Restarting the relaxation.** A new run rebuilds the plane-wave set for the
  current cell at the nominal cutoff. If the first relaxation changed the
  volume substantially, the second relaxation corrects the structure with a
  basis consistent with the new cell. If the second relaxation barely changes
  the structure, the result is stable with respect to the basis; if it changes
  it noticeably, the first result was not reliable on its own.

Neither step removes basis-set error entirely; they reduce the inconsistency
between the basis and the final cell.

---

## Density of States

**Stages:** PBE Geometry Optimisation → HSE06 Static Energy → HSE06 Density of
States.

**Scientific result.** The HSE06 electronic density of states,
*g*(*E*) = Σ<sub>*n*</sub> ∫<sub>BZ</sub> δ(*E* − *E*<sub>*n*</sub>(**k**)) d**k** / Ω<sub>BZ</sub>,
and its site- and orbital-projected components, evaluated at the PBE-relaxed
geometry. This is the distribution of Kohn–Sham states in energy, used for
example to read off band edges and band gaps and to see which atoms and
orbitals form the valence and conduction bands.

### Why PBE establishes the geometry

Relaxation needs forces and stresses at every ionic step, which means an SCF
solution at every step. With a hybrid functional each SCF solution is far more
expensive than with PBE, because the exact-exchange operator couples pairs of
orbitals across pairs of k-points. Relaxing with PBE gives the structure at a
small fraction of the cost.

The consequence is a **mixed-level** calculation: the HSE06 electronic
structure is evaluated at the PBE equilibrium geometry, not at the HSE06
equilibrium geometry. PBE tends to slightly overestimate lattice constants of
many solids, and band gaps depend on the lattice constant, so this choice is
part of what the final result means and should be stated when you report it
(for example as "HSE06@PBE").

### Why the HSE06 Static Energy stage is needed

The HSE06 Static Energy stage solves the hybrid-functional Kohn–Sham equations
self-consistently at the fixed PBE geometry. It establishes the **HSE06
electronic ground state** of that structure: the self-consistent orbitals,
density and total energy at the hybrid level of theory.

This matters because the hybrid Hamiltonian depends on the occupied
**orbitals**, not only on the density. A PBE density is not an HSE06 ground
state, and it does not define an HSE06 Hamiltonian. Conceptually, the
static stage provides the converged hybrid-functional state from which the
final spectral stage proceeds, and an HSE06 total energy for the relaxed structure.

**What passes from the PBE Geometry Optimisation:** the relaxed structure.

**What passes to the HSE06 Density of States stage:** conceptually, the
structure and the converged hybrid-functional state. Whether the final stage
reads the static stage's orbitals or density, or reconverges from its own
starting guess, is **not specified here**.

### Why the final stage is specific to a density of states

A density of states is an **integral over the whole Brillouin zone**, so the
final stage needs eigenvalues on a **uniform** k-point mesh, and an
integration method suited to it. The Si reference HSE06 Density of States
`INCAR` is a self-consistent single-point run (`NSW = 0`) that uses the
tetrahedron method (`ISMEAR = -5`) and writes the DOS on a fine energy grid
(`NEDOS = 4001`) with site and orbital projections (`LORBIT = 11`). The
k-point mesh BMD Compute uses for this stage is **not specified here**.

---

## Band Structure

**Stages:** PBE Geometry Optimisation → HSE06 Static Energy → HSE06 Band
Structure.

**Scientific result.** The HSE06 band structure, *E*<sub>*n*</sub>(**k**):
the Kohn–Sham eigenvalues of each band *n* along a path of high-symmetry
directions in the Brillouin zone, at the PBE-relaxed geometry. From it you can
see whether the gap is direct or indirect, where the band extrema lie, and how
the bands disperse (for example, their curvature, which relates to effective
masses).

**Why the first two stages are needed.** For the same reasons as in the
Density of States workflow: PBE establishes the geometry at affordable cost,
and the HSE06 Static Energy stage establishes the self-consistent HSE06
electronic state of that structure. The same caveat about evaluating HSE06 at
the PBE geometry applies.

**What passes between stages.** As in the Density of States workflow: the
relaxed structure from the PBE stage, then conceptually the converged
hybrid-functional state from the HSE06 Static Energy stage. The file-level
hand-off is **not specified here**.

### Why the final stage differs from the density-of-states stage

A band structure is not an integral over the Brillouin zone; it is the set of
eigenvalues **at specific k-points** along a path. Two consequences follow:

- **Occupations.** The tetrahedron method needs a uniform mesh, so it cannot be
  used for points along a path. The Si reference HSE06 Band Structure `INCAR`
  uses Gaussian smearing with a very small width (`ISMEAR = 0`,
  `SIGMA = 0.01`) instead.
- **k-points and self-consistency.** With a semilocal functional such as PBE,
  a converged density fixes the Kohn–Sham potential, and eigenvalues at any
  other k-points can be computed non-self-consistently in that fixed potential.
  With a hybrid functional this does not work, because the exact-exchange
  operator is built from the orbitals on the whole uniform mesh. The standard
  approach is a self-consistent run on a regular, weighted mesh, with the
  path k-points added at **zero weight**: they receive eigenvalues from the
  self-consistent Hamiltonian but do not contribute to the density. The Si
  reference HSE06 Band Structure `INCAR` is indeed a self-consistent
  single-point run (`NSW = 0`). The exact k-point construction BMD Compute
  uses is **not specified here**; the manual walk-through in
  [Calculating Band Structure in VASP](https://github.com/bmd-lab/BMDwiki/wiki/Calculating-Band-Structure-in-VASP)
  shows the zero-weight procedure as a teaching example.

---

## Still to be documented

The following details are not specified on this page:

- [ ] The file-level hand-off between stages in each workflow (which of
      `CONTCAR`, `CHGCAR` and `WAVECAR` are passed, and how they are read).
- [ ] Whether the two Geometry Optimisation stages use identical settings, and
      the first stage's reference `INCAR`.
- [ ] The level of theory used by the Static Energy and Geometry Optimisation
      workflows (the Si reference `INCAR`s for these stages are PBE).
- [ ] The HSE06 Static Energy reference `INCAR`.
- [ ] The `KPOINTS` construction for each stage, including the HSE06 Density of
      States mesh and the Band Structure path.
- [ ] The stage numbering in the reference `INCAR` headers: the HSE06 Density
      of States and Band Structure references are labelled "Stage 2", whereas
      in these workflows they are the third stage.

## Related pages

- [VASP — fundamentals](https://github.com/bmd-lab/BMDwiki/wiki/VASP)
- [BMD Compute INCARs](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-INCARs)
- [BMD Compute Advanced Options](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Compute-Advanced-Options)
- [BMD Agent](https://github.com/bmd-lab/BMDwiki/wiki/BMD-Agent)
