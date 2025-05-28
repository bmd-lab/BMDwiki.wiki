## Introduction to SQS and Disordered Materials

Simulation tools like **VASP** work with structures where each atom is placed at a specific, well-defined position. These tools also require that the structure repeats itself perfectly in space — this is called *periodic boundary conditions*. However, many real materials, such as disordered alloys, do not follow this kind of perfect order.

The **Special Quasirandom Structures (SQS)** method, introduced by Alex Zunger in 1990 [^1], solves this problem by creating a larger repeating structure (called a *supercell*) that mimics the randomness of a disordered atomic arrangement. This allows us to model disordered materials in a way that still fits within the rules of standard simulation methods like VASP.

SQS begins with a known crystal structure — called a **framework structure** — where atomic positions are fixed. Instead of changing where atoms are located, SQS changes **which atom types (species)** are placed at each site. It tries many different combinations, shuffling the atom types around the fixed sites.

The goal is to find the arrangement that **best matches the statistics of a truly random structure**, based on how atoms are distributed at different distances. In this way, SQS creates a periodic model that closely resembles the real disorder found in alloys and mixed materials.

[^1]: A. Zunger, S.-H. Wei, L. G. Ferreira, and J. E. Bernard, *Phys. Rev. Lett.* **65**, 353 (1990).

