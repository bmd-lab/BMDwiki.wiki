# Navigating the Shell

## Introduction
The shell is a program that takes commands from the keyboard and gives them to the operating system to perform. In the old days, it was the only user interface available on a Unix-like system such as Linux. Nowadays, we have graphical user interfaces (GUIs) in addition to command line interfaces (CLIs) such as the shell.

On most Linux systems a program called BASH (which stands for Bourne Again SHell, an enhanced version of the original Unix shell program, sh, written by Steve Bourne) acts as the shell program. Besides BASH, there are other shell programs available for Linux systems. These include: ksh, tcsh and zsh.

## Important Commands

Commands are executed by typing them out and hitting enter.

### pwd

pwd stands for “present working directory”. Executing this command will return the current directory in which you are currently located.

``$ pwd``  
``/User/home/``

### ls

ls stands for “list”. Executing this command will return the full list of files and folders in the current directory. Folders a indicated with the "/" ending. 

``$ ls``  
``FolderA/ FolderB/ FolderC/ DocumentA``

### mkdir

Mkdir or “make directory” is a command used to create a folder of your choice. For example, to create the directory “EXAMPLE” in your current working directory, execute the command mkdir EXAMPLE.

``$ mkdir EXAMPLE``  
``$ ls``  
``EXAMPLE/``

### cd

cd stands for “change directory”. We can execute cd command by typing cd NEW_DIRECTORY. “NEW_DIRECTORY” can be a full directory path or just the path relative to your current location. For example, simply replacing “NEW_DIRECTORY” with the name of the folder under your current path can change your current directory to the target folder. Typing “../” can make directory go backward to the previous directory. Typing “~” can make directory go to the default home directory. Typing “/” can make directory go to the root directory. Also, typing “-” can make directory go to the previous directory.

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

### rm 

rm or “remove” is a command that can be used to both remove files and directories. For example, to remove a file in your current working directory, execute rm filename. To remove a directory and all files within said directory, use rm -r directoryname to recursively remove every file inside and the directory itself.

### cp 

cp or “copy” is a command that can be used to copy files or folders from one location to another. For example, to copy a single file from your current working directory to the target directory, execute:

``$ cp filename targetdirectory`` 

To copy a directory from one location to another, use 

``$ cp -r sourcedirectory targetdirectory`` 

to recursively copy the directory and all files within it.

### mv 

mv or “move” is a command that can move files or folders from one location to another and rename files. Like cp, to move files or folders, execute 

``$ mv filenameOrDirectory targetdirectory`` 

To rename a file or directory, execute 

``$ mv filename newfilename`` or ``$ mv directoryname newdirectoryname``

### grep

grep or “global regular expression print” is a command that searches files for strings. To search a string, execute 

``grep searchstring filename`` 

This command will return filename: line with searchstring. To search for a string with more than one word, just add quotes around the string: “I am looking for this search string”  

### cat
cat : stands for “concatenate” and is used to print the contents of a file to the screen 
``cat filename``

## Options and Wild Cards

### -

Most commands will have options that can be enabled by using a minus sign followed by a letter after the command. We saw examples of these options earlier where we need -r with cp to copy, or rm to remove a folder.
 
Using grep as an example, these are some useful options that can be activated:

``-r``  recursive, will search for the string in subdirectories

``-l`` list names of files with the string

``-i`` ignore case

``-c`` count number of matches

### ?

The question mark is a single character wild card in bash. This means that any time it appears in conjunction with a command (e.g. in a filename or directory name), it can be replaced with any one character.

For example, if there is FolderA, FolderB and FolderC in your directory and you type  ``ls Folder?/`` it will list the contents of all 3 folders.


### *

The asterisk is another wild card in bash. It can stand for any number of characters, including no characters.

For example, if there is FolderA, FolderB and FolderC in your directory and you type ``ls Fol*/`` it will list the contents of all 3 folders.

Congratulations, you have learned the basic commands used to navigate a computer in Bash! Now you can move on to [Tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)