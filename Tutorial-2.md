# Navigating with linux

The shell is a program that takes commands from the keyboard and gives them to the operating system to perform. In the old days, it was the only user interface available on systems like Linux. Nowadays, we have graphical user interfaces (GUIs) in addition to command line interfaces (CLIs) such as the shell.

On most Linux systems a program called BASH (which stands for Bourne Again SHell, an enhanced version of the original Unix shell program, sh, written by Steve Bourne) acts as the shell program. There are other shell programs available for Linux systems including ksh, tcsh and zsh... Bash is the most common however, so we focus on this for now.

NOTE: if you ever run a command by mistake, or something is taking a suspiciously long time, pressing ctrl+C to kill any running command.

## Important Commands

Commands are executed by typing them out and hitting enter. If you use the Ubuntu install from [tutorial 1](https://github.com/bmd-lab/tutorials/wiki/Tutorial-1)  you will see each command line starts with a $ symbol. So for these tutorials we use the ``$`` symbol to show you should type in this line, but don't actually write the $. If there is no ``$`` symbol it means this is the expected response by the computer.

### pwd

pwd as an acronym of “present working directory”. Executing this command will return the directory in which you are currently located.

```bash
$ pwd  
/User/home/
```

### ls

ls stands for “list”. Executing this command will return the full list of files and folders in the current directory. Folders are indicated with the "/" ending. 

```bash
$ ls  
FolderA/ FolderB/ FolderC/ DocumentA
```

### mkdir

mkdir or “make directory” is a command used to create a folder of your choice. For example, to create the directory “EXAMPLE” in your current working directory, execute the command mkdir EXAMPLE.

```bash
$ mkdir EXAMPLE  
$ ls
EXAMPLE/
```

### cd

cd stands for “change directory”. We can execute cd command by typing cd NEW_DIRECTORY. “NEW_DIRECTORY” can be a full directory path or just the path relative to your current location. For example, simply replacing “NEW_DIRECTORY” with the name of the folder under your current path can change your current directory to the target folder. Changing to “../” makes directory go up to the higher directory; “-” goes to the previous directory; “~” goes to the default home directory and “/”  goes to the root directory. Let's cd to the EXAMPLE directory we just made with mkdir and then back again:

```bash
$ pwd  
/User/home/  
$ cd /User/home/EXAMPLE  
$ pwd
/User/home/EXAMPLE  
$ cd ../ 
$ pwd
/User/home/   
```

### rm 

rm or “remove” is a command that can be used to both remove files and directories. For example, to remove a file in your current working directory, execute 

```bash
rm filename 
```

To remove a directory and all files within said directory, use 

```bash
rm -r directoryname
``` 

to recursively remove every file inside and the directory itself.

### cp 

cp or “copy” is a command that can be used to copy files or folders from one location to another. For example, to copy a single file from your current working directory to the target directory, execute:

```bash
$ cp filename targetdirectory
```bash

To copy a directory from one location to another, use 

```bash
$ cp -r directory targetdirectory
```

to recursively copy the directory and all files within it.

### mv 

mv or “move” is a command that can move files or folders from one location to another and rename files. Like cp, to move files or folders, execute 

```bash
$ mv filenameOrDirectory targetdirectory
```

To rename a file or directory, execute 

```bash
$ mv filename newfilename
```
 or 

```bash
$ mv directoryname newdirectoryname
```

## Useful Commands

### find

find lets you search for a file or folder on your computer. The command syntax works like this:

find [where to start searching from] [-options] [what to find]. Let's use the find command to locate the folder we made earlier called EXAMPLE.

```bash
$ find . -name "EXAMPLE"
```

Find will usually only look in folders beneath where you run the command, so the higher up in the directory tree you are the larger the area find will search through.

##
Congratulations, you have learned the basic commands used to navigate a computer in Bash! Now you can move on to [Tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)