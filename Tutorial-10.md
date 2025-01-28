# Python Virtual Environments

This page contains a set up guide assuming you have an Apple (Mac) device and are connecting to the POWER cluster. It details how to configure a python virtual environment (PVE) on both machines.

## PVE on your Mac

After personalizing your device as you like. Open the terminal and install Homebrew. To do this type:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

You will then be instructed to input a few additional lines to add the necessary destinations to your PATH.

Homebrew is a useful and easy-to-use package manager for adding, monitoring and updating software on your computer via the terminal. 

Some useful commands for Homebrew can be found here: https://devhints.io/homebrew but for now install gfortran. This will come in handy for lots of things later:

```bash
brew install gcc
```

After this is installed use Homebrew to install micromamba

```bash
brew install micromamba
```

after it completes successfully you will be again instructed to add the relevant files to the path:

```bash
/opt/homebrew/opt/micromamba/bin/micromamba shell init -s zsh -p ~/micromamba
```

on my computer this was done with the line above. Mamba is a python environment manager and will allow us to work with python safely in a contained environment. It is also the same software as used on the POWER cluster (see later).

To simplify things I alias mamba to micromamba on the Mac, so that way I only ever need to use the mamba command for either location. To do this open the zprofile ``vim ~/.zprofile`` and add to the bottom of the file. 

```bash
alias mamba="micromamba"
```

Now we have micromamba on the Mac and can get mamba working on the server.

## PVE on POWER


First, open your .bashrc file and add the following line to the bottom:

```bash
$ module load mamba > /dev/null
```

Mamba is a module that allows you to have a virtual environment within your own account. Then type  ``$ source .bashrc" for the change you just made to take effect.

## Preparing a virtual python environment 

```bash
$ mamba create --prefix /leeburton-data/<youraccountname>/envs/my_env python=3.8
```

Make sure to specify python version 3.8 otherwise USPEX won’t work (the next tutorial page). 

Next type you can activate your environment by typing

```bash
$ mamba activate /bmd/<youraccountname>/envs/my_env
```

After activating the env, you will see that the leftmost part of the command line has changed to reflect that you are in your environment. 

Now you need to install the following python modules 

```bash
$ mamba install spglib

$ mamba install ase

$ mamba install numpy

$ mamba install scipy
```

After you finish you can deactivate the env

```bash
$ mamba deactivate
```

##

Congratulations, you should now have working python virtual environments on your mac and the POWER cluster. Now you can move on to [Tutorial 11](https://github.com/bmd-lab/tutorials/wiki/Tutorial-11)!

