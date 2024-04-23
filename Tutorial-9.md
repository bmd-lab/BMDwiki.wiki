# USPEX

USPEX is a software tool that can predict the crystal structure of materials that haven’t been discovered yet. 

## Preparing your profile 

USPEX draws on many other tools in order to predict structures successfully. Firstly, USPEX works in conjunction with VASP so make sure you have successfully completed [Tutorial 8](https://github.com/bmd-lab/tutorials/wiki/Tutorial-8).

We will need to load the other tools into our profile. 

The first thing to know is that there is a hidden file in your home directory that the system loads when you login. Here you can specify alias commands, paths to executable files and modules you would like loading automatically upon login. The name and location of this file is “~/.bashrc”.

You need to add the following lines to the end of your bashrc file:

```
#### ------------- USPEX v.10.5.0 ------------- ####
export MCRROOT=/leeburton-data/
export PATH=/leeburton-data/application/archive/:$PATH
export USPEXPATH=/leeburton-data/application/archive/src
### ------------------------------------------ ###
```

These lines specify where the system can find the executable files we will use to run USPEX. You can type them out manually each time but it’s much easier to write it out here once and then you don’t have to remember the full path each time.

The other line you need to add to the .bashrc file is:

``$ module load mamba``

Mamba is a module that allows you have a virtual environment within your own account.

## Preparing a virtual python environment 

``$ mamba create --prefix /leeburton-data/<youraccountname>/envs/my_env python=3.8``

Make sure to specify python version 3.8 otherwise USPEX won’t work. 

Next type you can activate your environment by typing

``$ mamba activate /leeburton-data/<youraccountname>/envs/my_env``

After activating the env, you will see that the leftmost part of the command line has changed to reflect that you are in your environment. 

Now you need to install the following python modules 

``$ mamba install spglib``

``$ mamba install ase``

``$ mamba install numpy``

``$ mamba install scipy``

After you finish you can deactivate the env

``$ mamba deactivate``

## Running USPEX

Now let’s get ready to run USPEX. Remember we saw in  [Tutorial 7](https://github.com/bmd-lab/tutorials/wiki/Tutorial-7) that to run long jobs we should open a separate screen. Do that by typing 

``$ screen -S uspex``

Activate your new mamba environment (see above).

CD to your working directory and make a new folder

``$ mkdir uspex`` 

Move into this folder and use USPEX to create an example set of files. You can check the USPEX website to see all possible options, but for using USPEX with VASP we want example set 01:

``$ USPEX -c 01``

This will create a set of files inside your current working directory. You should familiarise yourself with these files using the USPEX website and reading the file comments. 

We need to personalise some of these files for our system before we can set USPEX running. Firstly open the file “submitJob_local.py” inside the Submission folder. You will see under “Step 1” the following text:

```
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

```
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

```
% commandExecutable
mpirun vasp_std > log
% EndExecutable
```

Replace it with:

```
% commandExecutable
module load intel/rocky8-oneAPI-2023;module load vasp/rocky8-intel-6.4.1; mpirun vasp_std > output
% EndExecutable
```

Next you will see the file “EX01-3D_Si_vasp.sh”


```
#!/bin/sh

while [ ! -f ./USPEX_IS_DONE ] ; do
   date >> log
   USPEX -r >> log
   sleep 300
done



 

