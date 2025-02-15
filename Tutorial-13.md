# USPEX

USPEX is a software tool that can predict the crystal structure of materials that haven’t been discovered yet. 

## Preparing your profile 

USPEX draws on many other tools in order to predict structures successfully. Firstly, USPEX works in conjunction with VASP so make sure you have successfully completed [Tutorial 8](https://github.com/bmd-lab/tutorials/wiki/Tutorial-8).

We will need to load the other tools into our profile. 

The first thing to know is that there is a hidden file in your home directory that the system loads when you login. Here you can specify alias commands, paths to executable files and modules you would like loading automatically upon login. The name and location of this file is “~/.bashrc”.

If you don't have this file, you can create it yourself. You would also need to create a file called ".bash_pofile" in the home directory. This file should contain the following lines:

```bash
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

#User specific environment and startup programs

PATH=$PATH:$HOME/.local/bin:$HOME/bin

export PATH
```

You need to add the following lines to the end of your bashrc file:

```bash
#### ------------- USPEX v.10.5.0 ------------- ####
export MCRROOT=/leeburton-data/
export PATH=/leeburton-data/application/archive/:$PATH
export USPEXPATH=/leeburton-data/application/archive/src
### ------------------------------------------ ###
```

These lines specify where the system can find the executable files we will use to run USPEX. You can type them out manually each time but it’s much easier to write it out here once and then you don’t have to remember the full path each time.


## Running USPEX for an Example

Now let’s get ready to run USPEX. Remember we saw in  [Tutorial 7](https://github.com/bmd-lab/tutorials/wiki/Tutorial-7) that to run long jobs we should open a separate screen. Do that by typing 

```bash
$ tmux
```

Activate your mamba environment.

CD to your working directory and make a new folder

```bash
$ mkdir uspex
``` 

Move into this folder and use USPEX to create an example set of files. You can check the USPEX website to see all possible options, but for using USPEX with VASP we want example set 01:

```bash
$ USPEX -c 01
```

This will create a set of files inside your current working directory. You should familiarise yourself with these files using the USPEX website and reading the file comments. 

We need to personalise some of these files for our system before we can set USPEX running. Firstly open the file “submitJob_local.py” inside the Submission folder. You will see under “Step 1” the following text:

```bash
myrun_content = '''#!/bin/sh
#SBATCH -p lenovo
#SBATCH -t 06:00:00
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -J {}
#SBATCH -o log.output
#SBATCH -e log.error

module load intel/mkl-11.2.3 vasp/vasp-5.4.4 mpi/impi-5.0.3
env
```

This is the content that tells USPEX how to write the job file to submit to the queue. You should have your own working job script from running VASP but for now just change the text to the following:

```bash
myrun_content = '''#!/bin/sh -l
#
# filename: slurm_script
#SBATCH -p power-leeburton
#SBATCH --account=power-leeburton-users
#SBATCH -J {} 
#SBATCH --time=04:00:00
#SBATCH --nodes=1
#SBATCH --ntasks=24
#SBATCH --mem=120GB

{}
```

Next open the “INPUT.txt” file and find the following text:

```bash
% commandExecutable
mpirun vasp_std > log
% EndExecutable
```

Replace it with:

```bash
% commandExecutable
module load intel/rocky8-oneAPI-2023;module load vasp/rocky8-intel-6.4.1; mpirun vasp_std > output
% EndExecutable
```

Next you will see the file “EX01-3D_Si_vasp.sh”. Based on our earlier experience you should be able to understand what this file does and how to run it by what you see


```bash
#!/bin/sh

while [ ! -f ./USPEX_IS_DONE ] ; do
   date >> log
   USPEX -r >> log
   sleep 300
done
```

Basically, USPEX works by creating input files for VASP, submitting the job to the queue and then deactivating to let  the jobs run. When it runs again it will see either that they are still in the queue and deactivate again or see that they finished and then process the outputs. Either way, USPEX requires activating multiple times over a prolonged timeframe in order to achieve a full USPEX run. This shell script is designed to take care of that for the user automatically. Once USPEX is completely finished it will create the file USPEX_IS_DONE, the shell script will notice this file and automatically deactivate itself- it is very useful!

Now try to run EX01 by initiating the shell script:

```bash
$ ./EX01-3D_Si_vasp.sh
```

If all goes well you should see the output from USPEX running or at least be able to see jobs automatically get added to the queue from your account after a few minutes by typing ``squeue``.

Now you can detach the current screen to leave the task running by typing Ctrl+b then d and safely exit the server with the USPEX job still running. After a while, if all went well you should see the file USPEX_IS_DONE in your directory and no more jobs in the queue. Proceed to copy down the files to your own computer (see [Tutorial 5](https://github.com/bmd-lab/tutorials/wiki/Tutorial-5))and check the results.


## matching the results 

After USPEX completes its calculations, we will want to check whether the resulting structure is a valuable result compared to the structure from the literature that appears in the material project. To do so we will use the Pymatgen library. The following script will allow us to do just that.

```python
from pymatgen.core import Structure
from pymatgen.analysis.structure_matcher import StructureMatcher
from pymatgen.io.vasp import Poscar
# Replace 'path/to/your/structure1.cif' and 'path/to/your/structure2.cif' with your actual file paths

poscar = Poscar.from_file(r'/Users/nadav/Documents/masters/uspex_results/Si_NaCl_PbTiO3_same_INCAR/NaCl/_final.vasp')
structure2='/Users/nadav/Documents/masters/uspex_results/Si_NaCl_PbTiO3_same_INCAR/PbTiO3/TiPbO3.cif'

structure1 = poscar.structure

structure2 = Structure.from_file(structure2)

# Define the tolerances
ltol = 0.2    # Lattice parameter tolerance in percentage
stol =0.3   # Site tolerance
angle_tol = 5 # Angle tolerance in degrees

# Use additional arguments for comparison
matcher = StructureMatcher(ltol=ltol, stol=stol, angle_tol=angle_tol)
#aditional arguments :, primitive_cell=False, scale=False
# Compare the structures
are_same = matcher.fit(structure1, structure2)

# Print the result
print(are_same)
print("The structures are the same." if are_same else "The structures are different.")

```

## Running USPEX for a New System

Assuming everything until now ran successfully you can begin setting up your own calculation for a new system. For this you will need to know the elements and ratios of the chemical formula you want to discover. Once you do, you need to make sure that the POTCAR files for these elements are inside the ``Specific/`` folder where USPEX will run as separate files renamed to indicate the element of their content; for example ``POTCAR_Si`` or ``POTCAR_Na`` etc. To find these look in the shared folder of what you should consider to be your working directory i.e. ``/leeburton-data/shared/VASP``. There are both the LDA and PBE POTCARs here (see [Tutorial 8](https://github.com/bmd-lab/tutorials/wiki/Tutorial-8)) but for most cases you should use the PBE files. The elements and ratios also need to be specified in the INPUT.txt in the following lines:

```
% atomType
Si
% EndAtomType

% numSpecies
8
% EndNumSpecies
```

You can see the atomType is where you list your chemical symbols and the numSpecies is where you specify how many atoms you want of each. The usual rule for this is more atoms is better. So if you are looking to work with SiO2 dont just set the numSpecies as ``1 2`` set it something like this:

```
% atomType
Si O
% EndAtomType

% numSpecies
8 16
% EndNumSpecies
```

In the INPUT.txt file you will also see the following lines:

```
% abinitioCode
1 1 1 1 1 1
% ENDabinit
```

This is saying that you intend to use VASP (denoted by the number 1) 6 times in sequence. This is a powerful feature because it means you can use multiple different code and feed them into each other. For most cases however you will just need to use VASP so the only feature you should concern yourself with is how many sequential runs of VASP do you need. 6 Seems like a little too much based on my experience so I advise you to use 4:

```
% abinitioCode
1 1 1 1
% ENDabinit
```
Now this should mean that along with the POTCARs in the Specific folder you also need four VASP INCAR files. These should increase in accuracy in order, the order of which is specified in the file name such that INCAR_2 will run after INCAR_1 and so forth. With the INCARs and the POTCARs present; the Specific directory can be considered complete. 

Another directory you may wish to use is the ``Seed`` directory. Here you can place any known forms of the new compound you are trying to discover and USPEX will use this known system to "seed" the subsequent structure generations. Since we will mainly be looking for new systems with USPEX you don't have to worry too much about the ``Seed`` directory for now.

Now that Seed, Specific and Submission folders are taken care of for now the last thing we need to consider are the remaining options in the INPUT.txt file. 

Firstly we see the following options:

```
USPEX : calculationMethod (USPEX, VCNEB, META)
300   : calculationType (dimension: 0-3; molecule: 0/1; varcomp: 0/1)
1     : AutoFrac
```

The first line gives you the possible options of calculation method. Mainly we will stick to using USPEX for now but you can read more about the others if you wish. VCNEB is the Variable-cell nudged elastic band method and META is Evolutionary metadynamics. Descriptions of both of these can be found in the USPEX manual. 

Next is the calculationType option where you have three digits, the first of which is to tell the system to work with 1, 2 or 3 dimensional degrees of freedom. If you are looking to generate new 2D semiconductors for example you may wish to come back to this and change the 300 input to 200. The second number in the sequence tells USPEX if you want to work with molecules or not - molecular crystals are an interesting and active area of research for many scientists. But for the forseeable future we will stick to setting the second digit to 0. The final digit is if we wish USPEX to allow flexible composition ratios, specifically if we don't know exactly that we are looking for SiO2, we just know that we want a compound composed of some ratio of silicon and oxygen, then we can change this digit to 1 and allow USPEX to search the composition for us automatically.Fin

Finally, AutoFrac is the automatic evolution of percentages of variation operators, which speeds up the calculation by up to 2 times. This is done by encouraging operators which produce more diverse and lower-energy structures. The setting here is set to 1 which means it is turned on, and will take care of itself automatically, so we don't have to specify anything ourselves!

Next are the settings for the evolutionary algorithm:

```
******************************************
*               POPULATION               *
******************************************
20    : populationSize (how many individuals per generation)
30    : initialPopSize
25    : numGenerations (how many generations shall be calculated)
8     : stopCrit
0     : reoptOld
0.6   : bestFrac
```
these should be fairly self-explanatory. For this case we specify an initial population of 30 generated structures, then 20 in each generation after that. There is a maximum number of 25 generations allowed for the simulation or the run will stop if the lowest energy structure is the same in 8 successive generations (defined by stopCrit). The other options we don't need to worry about changing. 

At this point it can be useful to thing about how many calculations you're setting up to run here. there are 25 generations so 30 + 24*20 is potentially 510 structures. Each of these will be run by VASP 4 times (remember the abinitioCode settings above). So these settings represent over 2000 calculations.

Next are the variation operators, i suggest leaving these as they are until you feel much more comfortable with the system you're looking for and the way uspex runs. 

```
******************************************
*          VARIATION OPERATORS           *
******************************************
0.50  : fracGene (fraction of generation produced by heredity)
0.30  : fracRand (fraction of generation produced randomly from space groups)
0.20  : fracAtomsMut (fraction of the generation produced by softmutation)
0.00  : fracLatMut (fraction of the generation produced by softmutation)
0.00  : fracPerm 
```

The next setting is the KPOINT resolution:

```
% KresolStart
0.13 0.11 0.09 0.07 0.05 0.04
% Kresolend

```

This is the distance between k-points in the Brillouin zone for each structure. Since we specified that we wanted 4 VASP calculations to run there should be 4 numbers in this line. Similarly as was the case for the INCAR files, the resolution should be decreasing to show a smaller spacing between k-points in subsequent runs. 

Next we just want to specify the command executable so you can just copy the following:

```
% commandExecutable
module load intel/rocky8-oneAPI-2023;module load vasp/rocky8-intel-6.4.1; mpirun vasp_std > output
% EndExecutable
```

Then there is the option to tell USPEX where you want to run USPEX. It’s possible to set USPEX to run on your home computer and keep reaching out to the server with SSH but it’s easier and more reliable (in my experience) to do what we are doing now and running it on the server directly. This is referred to as “local submission” so we want to specify:

```
1       : whichCluster (0: no-job-script, 1: local submission, 2: remote submission)
```

And finally is where you specify how many jobs you want to be submitted to the queue at the same time. Since we are a group of many different people lets be considerate and limit ourselves to ten:

```
10      : numParallelCalcs
```

## BMD's USPEX INCAR's

As mentioned in the previous chapter, when working with USPEX, multiple INCAR files are used. These form a sequence with progressively stricter constraints. This approach prevents randomly generated structures from breaking apart and leading to unconverged calculations.

The process begins with looser parameters, allowing the structure to relax without excessive stress. Once an initial relaxed structure is obtained, stricter conditions are gradually applied step by step. This ensures a smooth convergence, ultimately leading to the final INCAR file, which produces the final total energy output.

We always aim to use as few INCAR files as possible to save computation time. However, a balance must be maintained to ensure that reducing their number does not compromise the accuracy of the results.

In our group, we use four INCAR files, which have been found to produce reliable results. These are:
### INCAR_1
```
PREC = LOW
EDIFF = 2e-3
IBRION = 2
ISIF = 4
NSW = 85
ISMEAR = 1 ; SIGMA = 0.10
POTIM = 0.020
ISTART = 0
EDIFFG = -2e-1
LCHARG = FALSE
LWAVE = FALSE
NPAR=4
```
### INCAR_2
```
PREC = Normal
EDIFF = 1e-3
IBRION = 1
ISIF = 4
NSW = 85
ISMEAR = 1 ; SIGMA = 0.09
POTIM = 0.25
LCHARG = FALSE
LWAVE = FALSE
#Crude optimisation
EDIFFG = 1e-2
NPAR=4
```
### INCAR_3
```
PREC = Normal
ENCUT = 400.0
EDIFF = 1e-5
IBRION = 2
ISIF = 3
NSW = 100
ISMEAR = 1 ; SIGMA = 0.060
POTIM = 0.020
ISTART = 0
LCHARG = FALSE
LWAVE = FALSE
NPAR=4
```
### INCAR_4
```
PREC = Normal
ENCUT = 450.0
EDIFF = 3e-6
IBRION = 2
ISIF = 3
NSW = 100
ISMEAR = 1 ; SIGMA = 0.060
POTIM = 0.020
ISTART = 0
LCHARG = FALSE
LWAVE = FALSE
NPAR=4
```
When examining these INCAR files, you can see through different flags how each file applies progressively stricter constraints compared to the previous one.


## Generate new USPEX folders
  
The process of creating a new material USPEX calculation requires editing mandatory generic USPEX files. This task can be tedious, and errors may occur during manual copying and pasting. To avoid mistakes and ensure that the group uses a consistent USPEX setup, we developed a Python script to automate the process.
```
#! /bin/python

import os
import shutil
import re

def split_and_format_filename(filename):
    """
    Splits a compound name by uppercase letters (excluding numbers), retains lowercase letters,
    and removes numbers. The result is a formatted string representing the compound name.
    
    Args:
        filename (str): The compound name to format.
        
    Returns:
        str: Formatted compound content.
    """
    formatted_content = ""
    segment = ""
    for char in filename:
        if char.isdigit():
            continue  # Skip numbers
        if char.isupper():
            if segment:
                formatted_content += segment + " "
            segment = char
        else:
            segment += char
    if segment:
        formatted_content += segment + " "
    return formatted_content.strip()

def extract_and_format_numbers(filename, multiplier):
    """
    Extracts numbers from a compound name, multiplies each by the given multiplier, and formats them.
    
    Args:
        filename (str): The compound name to extract numbers from.
        multiplier (int): The multiplier to apply to each extracted number.
        
    Returns:
        str: A space-separated string of formatted numbers.
    """
    numbers = re.findall(r'[A-Z][a-z]*([0-9]*)', filename)
    formatted_numbers = []
    for number in numbers:
        if number == '':
            number = 1
        else:
            number = int(number)
        formatted_numbers.append(str(number * multiplier))
    return " ".join(formatted_numbers)

def create_directories_and_edit_input(input_file, source_dir, multiplier):
    """
    Creates directories for each compound listed in the input file, copies contents from a source directory,
    and edits INPUT.txt files by inserting formatted data based on the compound name.
    
    Args:
        input_file (str): Path to the file containing compound names.
        source_dir (str): Path to the source directory to copy.
        multiplier (int): Multiplier for modifying extracted numbers.
    """
    if not os.path.isfile(input_file):
        print(f"Input file '{input_file}' does not exist.")
        return
    if not os.path.isdir(source_dir):
        print(f"Source directory '{source_dir}' does not exist.")
        return
    
    with open(input_file, 'r') as file:
        for compound in file:
            compound = compound.strip()
            os.makedirs(compound, exist_ok=True)
            shutil.copytree(source_dir, compound, dirs_exist_ok=True)

            content_to_insert = split_and_format_filename(compound)
            numbers_to_insert = extract_and_format_numbers(compound, multiplier)

            # Copy POTCAR files for each element
            for element in content_to_insert.split():
                source_folder = os.path.join('/bmd/shared/vasp/recommended-potpawPBE64/', 'POTCAR_' + element) # This line should be changed if you are not on the BMD cluster 
                shutil.copy(source_folder, os.path.join(compound, 'Specific'))
            
            # Edit INPUT.txt
            input_file_path = os.path.join(compound, 'INPUT.txt')
            with open(input_file_path, 'r') as f:
                lines = f.readlines()

            start_atom_type_index = lines.index('% atomType\n') + 1
            start_num_species_index = lines.index('% numSpecies\n') + 2

            lines.insert(start_atom_type_index, content_to_insert + "\n")
            lines.insert(start_num_species_index, numbers_to_insert + "\n")

            with open(input_file_path, 'w') as f:
                f.writelines(lines)

    print("Directories created, contents copied, and INPUT.txt edited successfully.")

if __name__ == "__main__":
    import sys
    if len(sys.argv) < 4:
        print("Usage: python create_directories_and_edit_input.py <input_file> <source_dir> <multiplier>")
        sys.exit(1)
    
    input_file = sys.argv[1]
    source_dir = sys.argv[2]
    multiplier = int(sys.argv[3])

    create_directories_and_edit_input(input_file, source_dir, multiplier)
```
This script can be found in the shared BMD directory on the cluster:
```
/bmd/shared/python_func/
``` 
To run this script, enter the following command in the command line:
```
python <path_to_file>/create_directories_and_edit_input.py <input_file>, <uspex_template_path>, <multiplier>

```
* ```input_file``` – A file containing a list of chemical formulas for the compounds you wish to run USPEX calculations for. Each line in the file should contain a single chemical formula, formatted as follows:
```
Formula_1
Formula_2
Formula_3
```
* ```uspex_template_dir``` - A directory containing all the necessary USPEX files required for the calculation. You can create a new template and save it in the dedicated BMD shared directory or use the existing templates available in: 
``` 
/bmd/shared/uspex-templates/ 
```
* ```multiplier``` – An integer representing the factor by which you wish to multiply the number of species in the unit cell. By default, the number of species is determined by the chemical formula. For example, in Al₂O₃ (Alumina), the unit cell consists of 2 aluminum and 3 oxygen atoms. If the multiplier is set to 4, the number of species under the corresponding flag will be 8 aluminum and 12 oxygen atoms. Using the minimal amount of species can sometimes lead to inaccuracies. By forcing USPEX to calculate a supercell instead of the smallest unit cell, the simulation accounts for long-range symmetry effects and periodic interactions, leading to more accurate results.

##

Congratulations! You have finished all of the BMD tutorials!



 

