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

## Running USPEX for an Example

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

Next you will see the file “EX01-3D_Si_vasp.sh”. Based on our earlier experience you should be able to understand what this file does and how to run it by what you see


```
#!/bin/sh

while [ ! -f ./USPEX_IS_DONE ] ; do
   date >> log
   USPEX -r >> log
   sleep 300
done
```

Basically, USPEX works by creating input files for VASP, submitting the job to the queue and then deactivating to let  the jobs run. When it runs again it will see either that they are still in the queue and deactivate again or see that they finished and then process the outputs. Either way, USPEX requires activating multiple times over a prolonged timeframe in order to achieve a full USPEX run. This shell script is designed to take care of that for the user automatically. Once USPEX is completely finished it will create the file USPEX_IS_DONE, the shell script will notice this file and automatically deactivate itself- it is very useful!

Now try to run EX01 by initiating the shell script:

``$ ./EX01-3D_Si_vasp.sh``

If all goes well you should see the output from USPEX running or at least be able to see jobs automatically get added to the queue from your account after a few minutes by typing ``squeue``.

Now you can detach the current screen to leave the task running by typing Ctrl+a, Ctrl+d and safely exit the server with the USPEX job still running. After a while, if all went well you should see the file USPEX_IS_DONE in your directory and no more jobs in the queue. Proceed to copy down the files to your own computer (see [Tutorial 5](https://github.com/bmd-lab/tutorials/wiki/Tutorial-5))and check the results.

## Running USPEX for a New System

Assuming everything until now ran successfully you can begin setting up your own calculation for a new system. For this you will need to know the elements and ratios of the chemical formula you want to discover. Once you do, you need to make sure that the POTCAR files for these elements are inside the ``Specific/`` folder where USPEX will run as separate files renamed to indicate the element of their content; for example ``POTCAR_Si`` or ``POTCAR_Na`` etc. To find these look in the shared folder of what you should consider to be your working directory i.e. ``/leeburton-data/shared/VASP``. There are both the LDA and PBE POTCARs here (see [Tutorial 8](https://github.com/bmd-lab/tutorials/wiki/Tutorial-8)) but for most cases you should use the PBE files. 



##

Congratulations! You have finished all of the BMD tutorials!



 

