# PyMatgen

The Python Materials Genomics (PyMatGen) toolkit is one of the most useful python modules for our research area. Pymatgen is one of the primary tools used in building the [Materials Project](https://next-gen.materialsproject.org).  The PyMatGen website can be accessed [here](https://pymatgen.org/) and has exercises and tutorials of their own. On this page we will list some of the most useful and relevant for us. 

## Installing PyMatGen

Now on your Mac or on the Power cluster if you activate your mamba environment you can install pymatgen by typing:

```bash
mamba install pymatgen
```

This may take some time.

## Using PyMatGen

One of the lead developers of PyMatGen has a youtube channel with explanations and tutorials you may be interested to see [here](https://www.youtube.com/channel/UCdEK1JopRvux_Jnwc8-2S5w)

Let's start with a basic example to check that pymatgen is working. The following code returns the "universal" Hermann Mauguin symmetry symbol for a given international symmetry number (in this case 10)

```python
from pymatgen.symmetry.groups import SpaceGroup

symmetrynumber = 10

print(SpaceGroup.from_int_number(symmetrynumber).symbol)
```

If this works ok than we can try something a little more sophisticated and request the symbol for all symmetry numbers:

```python
from pymatgen.symmetry.groups import SpaceGroup

for sg_num in range(1, 231):
    sg = SpaceGroup.from_int_number(sg_num)
    sg_symbol = sg.symbol
    print(SpaceGroup(sg_symbol))

```


## Comparing Structures

Matching your structure to existing ones is a good way to check your results.

The following lines are used to compare both the structure and species of atoms of the given materials:

```python
from pymatgen.core import Structure
from pymatgen.analysis.structure_matcher import StructureMatcher

structure1 = Structure.from_file("path/to/file/my_structure.cif")
structure2 = Structure.from_file("path/to/file/target_structure.cif")

matcher = StructureMatcher()

print(matcher.fit(structure1, structure2))
```

The matcher returns a boolean value (True/False)

There are many input parameters to be played with. the main ones are:

```python
ltol (float) – Fractional length tolerance. Default is 0.2.
stol (float) – Site tolerance. Defined as the fraction of the average free length per atom := ( V / Nsites ) ** (1/3) Default is 0.3.
angle_tol (float) – Angle tolerance in degrees. Default is 5 degrees.
```

Another input parameter is comparator. an example for a special kind of comparator is given below

### Framework comparator

Framework comparator is used to compare two structures without regard to which species of atoms there are. 

```python
from pymatgen.core import Structure
from pymatgen.analysis.structure_matcher import StructureMatcher, FrameworkComparator

diamond = Structure.from_file("path/to/file/diamond.cif")
silicon = Structure.from_file("path/to/file/Si.cif")

matcher = StructureMatcher(comparator=FrameworkComparator())

print(matcher.fit(diamond, silicon))
```

In that case, the matcher should return "True" because diamond and silicon have the same structure prototype/framework. 

##

Congratulations, you should now have pymatgen working on both your mac and the POWER cluster. Now you can move on to [Tutorial 13](https://github.com/bmd-lab/tutorials/wiki/Tutorial-13)!
