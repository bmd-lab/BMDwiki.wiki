# Navigating the Shell

## Introduction
The shell is a program that takes commands from the keyboard and gives them to the operating system to perform. In the old days, it was the only user interface available on a Unix-like system such as Linux. Nowadays, we have graphical user interfaces (GUIs) in addition to command line interfaces (CLIs) such as the shell.

On most Linux systems a program called bash (which stands for Bourne Again SHell, an enhanced version of the original Unix shell program, sh, written by Steve Bourne) acts as the shell program. Besides bash, there are other shell programs available for Linux systems. These include: ksh, tcsh and zsh.

## Important Commands

### pwd

pwd stands for “present working directory”. Implementing this command will return the current full directory.

``$ pwd``  
``/User/home/``

### ls

ls stands for “list”. Implementing this command will return the full list of files and folders under current directory.

``$ pwd``  
``FolderA/ FolderB/ FolderC/ DocumentA``

### mkdir

Mkdir or “make directory” is a command used to create a folder of your choice. For example, to create the directory “EXAMPLE” in your current working directory, execute the command mkdir EXAMPLE.

``$ mkdir EXAMPLE``  
``$ ls``  
``EXAMPLE/``

### cd

cd stands for “change directory”. Usually, we can implement cd command by cd NEW_DIRECTORY. “NEW_DIRECTORY” can be a full directory path, or other notations. For example, simply replacing “NEW_DIRECTORY” with the name of the folder under your current path can change your current directory to the target folder. Typing “../” can make directory go backward to the previous directory. Typing “~” can make directory go to the default home directory. Typing “/” can make directory go to the root directory. Also, typing “-” can make directory go to the previous directory.

``$ pwd``  
``/User/home/``  
``$ cd /User/home/folderA``  
``$ pwd``  
``/User/home/folderA``  
``$ cd folderZ``  
``$ pwd``  
``/User/home/folderA/folderZ``  
``$ cd ../``  
``$ pwd``  
``/User/home/folderA``  
``$ cd ~``  
``$ pwd``  
``/User/home/``   
``$ cd /``  
``$ pwd``  
``/``  
``$ cd -``  
``$ pwd``  
``/User/home/``  


