# Navigating the Shell

The shell is a program that takes commands from the keyboard and gives them to the operating system to perform. In the old days, it was the only user interface available on a Unix-like system such as Linux. Nowadays, we have graphical user interfaces (GUIs) in addition to command line interfaces (CLIs) such as the shell.

On most Linux systems a program called BASH (which stands for Bourne Again SHell, an enhanced version of the original Unix shell program, sh, written by Steve Bourne) acts as the shell program. There are other shell programs available for Linux systems including ksh, tcsh and zsh... Bash is the most common however, so we focus on this for now.

## Important Commands

Commands are executed by typing them out and hitting enter. If you use the ubuntu install from [tutorial 1](https://github.com/bmd-lab/tutorials/wiki/Tutorial-1)  you will see each command line starts with a $ symbol. So for these tutorials we use the ``$`` symbol to show you should type in this line, but don't actually write the $. If there is no ``$`` symbol it means this is the expected response by the computer.

### pwd

pwd stands for “present working directory”. Executing this command will return the current directory in which you are currently located.

``$ pwd``  
``/User/home/``

### ls

ls stands for “list”. Executing this command will return the full list of files and folders in the current directory. Folders are indicated with the "/" ending. 

``$ ls``  
``FolderA/ FolderB/ FolderC/ DocumentA``

### mkdir

Mkdir or “make directory” is a command used to create a folder of your choice. For example, to create the directory “EXAMPLE” in your current working directory, execute the command mkdir EXAMPLE.

``$ mkdir EXAMPLE``  
``$ ls``  
``EXAMPLE/``

### cd

cd stands for “change directory”. We can execute cd command by typing cd NEW_DIRECTORY. “NEW_DIRECTORY” can be a full directory path or just the path relative to your current location. For example, simply replacing “NEW_DIRECTORY” with the name of the folder under your current path can change your current directory to the target folder. Changing to “../” makes directory go up to the higher directory; “-” goes to the previous directory; “~” goes to the default home directory and “/”  goes to the root directory. Let's cd to the EXAMPLE directory we just made with mkdir and then back again:

``$ pwd``  
``/User/home/``  
``$ cd /User/home/EXAMPLE``  
``$ pwd``  
``/User/home/EXAMPLE``  
``$ cd ../``  
``$ pwd``  
``/User/home/``   

### rm 

rm or “remove” is a command that can be used to both remove files and directories. For example, to remove a file in your current working directory, execute ``rm filename``. To remove a directory and all files within said directory, use ``rm -r directoryname`` to recursively remove every file inside and the directory itself.

### cp 

cp or “copy” is a command that can be used to copy files or folders from one location to another. For example, to copy a single file from your current working directory to the target directory, execute:

``$ cp filename targetdirectory`` 

To copy a directory from one location to another, use 

``$ cp -r directory targetdirectory`` 

to recursively copy the directory and all files within it.

### mv 

mv or “move” is a command that can move files or folders from one location to another and rename files. Like cp, to move files or folders, execute 

``$ mv filenameOrDirectory targetdirectory`` 

To rename a file or directory, execute 

``$ mv filename newfilename`` or ``$ mv directoryname newdirectoryname``

## Options and Symbols

### -

Most commands will have options that can be enabled by using a minus sign followed by a letter after the command. We saw examples of these options earlier where we need -r with cp to copy, or rm to remove a folder.
 
Using ls as an example, these are some useful options that can be activated:

``-l`` option provides much more file information. Including ownership, file size and date last edited. 

``-t`` option sorts by modification time with the newest first.

``-r``  option reverses the order of the output.

It is possible to use these options all together by typing:

``$ ls -ltr``

### ?

The question mark is a single character wild card in bash. This means that any time it appears in conjunction with a command (e.g. in a filename or directory name), it can be replaced with any one character.

For example, if there is FolderA, FolderB and FolderC in your directory and you type  ``ls Folder?/`` it will list the contents of all 3 folders.


### *

The asterisk is another wild card in bash. It can stand for any number of characters, including no characters.

For example, if there is FolderA, FolderB and FolderC in your directory and you type ``ls Fol*/`` it will list the contents of all 3 folders.

### >

The greater-than symbol is called "redirect" when used with bash. It is used to store an output to a file rather than simply printed to the screen. For example, the following command will save the output of ``ls``  to a new file called list.txt"

``$ ls > list.txt``

Be careful however, if you redirect to an existing file it will be overwritten. A safer and more commonly used method is using 2 > symbols to create an 'append' command. What this means is that the output will be added to the end of a file if it already exists, rather than deleting what was already there. Append is used in the following way:

``$ ls >> list.txt``

### | 

The | symbol in bash is called "pipe". It is used to pass the output of one command to another command. For example, the following will use ``ls`` to list all files in the directory, then grep to return a matching string from the original output:

``$ ls | grep 'string'``

##
Congratulations, you have learned the basic commands used to navigate a computer in Bash! Now you can move on to [Tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)