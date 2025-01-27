# The Materials Project

The Materials Project is a database of all known materials simulated using VASP. It is available to visit [here](https://next-gen.materialsproject.org/)

In fact the Materials Project relied heavily upon pymatgen for its creation. Pymatgen is what they use to automate the calculations and analyse the results. In this section we will also use Pymatgen in these ways with a few case studies. 

Before we begin you need to get your own account on the materials project website. Once you are logged in click on the "API" button in the top right - API is short for Application Programming Interface. From here you want to note your API KEY, which is clearly displayed as a long string of random letters and numbers.  
To make any request to the Materials Project API, you must use your own API key. Your API key is generated for you automatically upon registering with the Materials Project website and is synced with the email you used to register. Remember to keep your API key safe and to not share it with anyone you do not trust. Once you have your key, you can use pymatgen to draw down information from the Materials Project.

## Querying the Materials Project

Here is a simple code to pull information from the Materials Project database:

```
from mp_api.client import MPRester

API_KEY = '<YOUR API KEY>'

with MPRester(API_KEY) as mpr:
    docs = mpr.summary.search(elements=["O"],
                              is_stable=True,
                              theoretical=False,
                              nsites=["1", "40"],
                              fields=["material_id"])


with open('result.txt', 'w') as f:
        for doc in docs:
                f.write("%s %s\n" % (doc.material_id, doc.nsites))

```

This code will return all materials that match several criteria. Namely, materials that: 

\item contain the element oxygen
\item is stable
\item is reported from experiment
\item has between 1 and 40 atoms in the unit cell

The information that is returned in this case is just the materials ID, but you can ask for more if you want.

The second section of the code will output the information to a file called results.txt.

## Automatically Making VASP Files

Assuming you used the previous code to retrieve some mp-ids for the materials project. The next script will read a list of those ids, pull the information from the materials project and set up a VASP input set that is ready to run!

```
from mp_api.client import MPRester
from pymatgen.io.vasp.inputs import Poscar
from pymatgen.io.vasp.sets import MPRelaxSet

API_KEY = '<YOUR API KEY>'

with open('results.txt') as f:
        lines = f.read().splitlines()

newlines=[line.split() for line in lines]

newlines.sort(key=lambda x: int(x[1]))

for newline in newlines:
        with MPRester(API_KEY) as mpr:
                struct = mpr.get_structure_by_material_id(newline[0])
                poscar = Poscar(structure=struct,comment=newline[0])
                print(poscar)
                try:
                        os.makedirs(newline[0])
                except:
                        pass
                relax_set = MPRelaxSet(structure=struct)
                relax_set.write_input(output_dir="./"+str(newline[0]))
```

##

Congratulations, you have completed all of the tutorials of BMD! Now all that's left to do is get to searching and discovering materials for your own project! We are happy to receive any feedback or suggestions by e-mail to leeburton@tau.ac.il





