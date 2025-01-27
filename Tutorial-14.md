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






