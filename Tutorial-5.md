# Options and outputs

## Options

In many of the earlier tutorials we saw optional flags be used when calling a command. For example, with `cp -r`, the -r is used to engage the recursive mode of cp, so that it will work on folders rather than just files. 

As you become more proficient with Linux you may want to do more specialised tasks, which will usually involve these kind of options. This tutorial is so you can have an idea about how they work, and how you might explore more advanced functionality in the future.

### man

The first thing you should know is that each command has it's own manual page. To access this information you should type man (short for manual) followed by the command you want to know more about. Try using man with ls as an example:

``$ man ls``

you will see a brief description of the command and then all of the options you can use with it and what they do. These options are usually accessed with a minus symbol.

### -

Most commands will have options that can be enabled by using a minus sign followed by a letter after the command. 
 
Continuing with ls as an example, these are some useful options that can be activated:

``-l`` option provides much more file information. Including ownership, file size and date last edited. 

``-t`` option sorts by modification time with the newest first.

``-r``  option reverses the order of the output.

It is possible to use these options all together by typing:

``$ ls -ltr``

### ?

The question mark is a single character wild card in bash. This means that any time it appears with a command (e.g. in a filename or directory name), it can be replaced with any one character.

For example, if there is FolderA, FolderB and FolderC in your directory and you type  ``ls Folder?/`` it will list the contents of all 3 folders.


### *

The asterisk is another wild card in bash. It can stand for any number of characters, including no characters.

For example, if there is FolderA, FolderB and FolderC in your directory and you type ``ls Fol*/`` it will list the contents of all 3 folders.

## Outputs

When you execute a command it defaults to printing the result to the shell, which you see in front of you on the screen. But what if you want to keep or use this information?

### >

The greater-than symbol is called "redirect" when used with bash. It is used to store an output to a file rather than simply printed to the screen. For example, the following command will save the output of ``ls``  to a new file called list.txt"

``$ ls > list.txt``

Be careful however, if you redirect to an existing file it will be overwritten. A safer and more commonly used method is using 2 > symbols to create an 'append' command. What this means is that the output will be added to the end of a file if it already exists, rather than deleting what was already there. Append is used in the following way:

``$ ls >> list.txt``

### | 

The | symbol in bash is called "pipe". It is used to pass the output of one command to another command. For example, the following will use ``ls`` to list all files in the directory, then wc to count the number of outputs. In effect telling you how many files or folders there are:

``$ ls | wc -l``

##

Congratulations, hopefully now you can now see how to alter command functions and manipulate outputs in ways that will be useful. You may now wish to continue to [Tutorial 6](https://github.com/bmd-lab/tutorials/wiki/Tutorial-6)

