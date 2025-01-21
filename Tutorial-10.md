This page contains a set up guide assuming you are starting with an Apple (Mac) device.

After personalizing your device as you like. Open the terminal and install Homebrew. To do this type:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

You will then be instructed to input a few additional lines to add the necessary destinations to your PATH.

Homebrew is a useful and easy-to-use package manager for adding, monitoring and updating software on your computer via the terminal. 

Some useful commands for Homebrew can be found here: https://devhints.io/homebrew but for now install gfortran. This will come in handy for lots of things later:

```
brew install gcc
```

After this is installed use Homebrew to install micromamba

```
brew install micromamba
```

after it completes successfully you will be again instructed to add the relevant files to the path:

```
/opt/homebrew/opt/micromamba/bin/micromamba shell init -s zsh -p ~/micromamba
```

on my computer this was done with the line above. Mamba is a python environment manager and will allow us to work with python safely in a contained environment. It is also the same software as used on the POWER cluster.

Now we have micromamba on the Mac and mamba on the server. To simplify things I alias mamba to micromamba on the Mac, so that way I only ever need to use the mamba command for either location. To do this open the zprofile ``vim ~/.zprofile`` and add to the bottom of the file

```
alias mamba="micromamba"
```

On the Power cluster if you activate your mamba environment you can install pymatgen by typing"


```
mamba install pymatgen
```

This may take some time.



