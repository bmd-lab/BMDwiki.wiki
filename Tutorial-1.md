# Installing Linux

## Introduction
These days there are 3 main operating systems for computers - Windows, MacOS and Linux. Windows and MacOS both require a paid license to use but Linux is free. Because linux is free, it is very often used in computers all over the world for science and research. 

The most common way to interact with Linux is via a terminal. Terminals, also known as command lines or consoles, allow a user to accomplish tasks on a computer without a graphical user interface. Using a terminal allows us to send simple text commands to our computer to do things like navigate through a directory or copy a file, and form the basis for many more complex automations and programming skills.

The best way to learn is by practicing with a terminal that uses the language of Linux, which is Bash. If you have a Linux or Apple MacOS computer then you already have this kind of terminal installed but for Windows computers it is necessary to download a Linux software first.

## Windows Linux Installation

- With Windows 10, start the Microsoft Store application.

- Search for Ubuntu (Ubuntu is a Linux distribution that is composed mostly of free and open-source software). Start the download by clicking "get".

- Enable the Windows subsystem for linux by going to the control panel. In the top right select view by: category. 

- On the Programs and Features screen, click Turn Windows features on or off. A new pop up window will open.

- Then, on the Windows Features pop up screen, locate Windows Subsystem for Linux and check the checkbox beside it. To install the feature, click OK.

- You will be prompted to restart your pc.

- Go to Microsoft Store again, this time on the Ubuntu page it should say "launch" instead of "get".

- Once launched, you will be asked to select a username. Type a username and press enter. You will then be asked to enter a password. 

- On the password prompt, enter a password and press enter. Then re-enter the same password and press enter again. 

- Your Linux prompt will be displayed. You can now navigate using Linux commands. 

## Mac Configuration

While you already have a terminal running bash as part of Apple OS, this sections contains Lee's thoughts on the optimum way on setting up an Apple device. 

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

##

Congratulations, you should now have a terminal running Bash on your machine! Now you can move on to [Tutorial 2](https://github.com/bmd-lab/tutorials/wiki/Tutorial-2)