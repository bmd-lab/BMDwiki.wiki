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

``module load mamba``

Mamba is a module that allows you have a virtual environment within your own account.

## Preparing a virtual python environment 

``mamba create --prefix /leeburton-data/<youraccountname>/envs/my_env python=3.8``

Make sure to specify python version 3.8 otherwise USPEX won’t work. 

Next type you can activate your environment by typing

``mamba activate /leeburton-data/<youraccountname>/envs/my_env``

After activating the env, you will see that the leftmost part of the command line has changed to reflect that you are in your environment. 

Now you need to install the following python modules 

``mamba install spglib``

``mamba install ase``

``mamba install numpy``

``mamba install scipy``

After you finish you can deactivate the env
$mamba deactivate.


A bash file is any filename with the extension ``.sh``. To make a file executable on Linux type ``chmod +x <filename>.sh``.

To execute the file make sure you are in the same directory as the shell script and type ``./<filename>.sh``

## For loop 