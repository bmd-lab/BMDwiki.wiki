# Options, symbols and outputs

## Options

In many of the earlier tutorials we saw optional flags be used when calling a command. For example, with `cp -r`, the -r is used to engage the recursive mode of cp, so that it will work on folders rather than just files. 

As you become more proficient with Linux you may want to do more specialised tasks, which will usually involve these kind of options. This tutorial is so you can have an idea about how they work, and how you might explore more advanced functionality in the future.

### man

The first thing you should know is that each command has it's own manual page. To access this information you should type man (short for manual) followed by the command you want to know more about. Try using man with ls as an example:

```bash
$ man ls
```bash

you will see a brief description of the command and then all of the options you can use with it and what they do. These options are usually accessed with a minus symbol.

### -

Most commands will have options that can be enabled by using a minus sign followed by a letter after the command. 
 
Continuing with ls as an example, these are some useful options that can be activated:

``-l`` option provides much more file information. Including ownership, file size and date last edited. 

``-t`` option sorts by modification time with the newest first.

``-r``  option reverses the order of the output.

It is possible to use these options all together by typing:

```bash
$ ls -ltr
```

## Symbols

using - to access options for commands is a short hand symbol. There is no reason why a hyphen would enable options we just have to know that it does. There are several other symbols used with Linux you will need to learn. 

### . and ..

A single full-stop or period in Linux is used to denote the current location or "present working directory". Two full-stops or periods is used to indicate the directory above the current location. The current directory is often considered the default location for commands on Linux but not always so it is worth knowing. For example typing ``ls`` will give you the same answer as typing ``ls .``.

The two periods are commonly used in navigating back to higher directories. For example ``cd ..`` will change director to the level above where you are currently located.

### ?

The question mark is a single character wild card in bash. This means that any time it appears with a command (e.g. in a filename or directory name), it can be replaced with any one character.

For example, if there is FolderA, FolderB and FolderC in your directory and you type  ``ls Folder?/`` it will list the contents of all 3 folders.

### *

The asterisk is another wild card in bash. It can stand for any number of characters, including no characters.

For example, if there is FolderA, FolderB and FolderC in your directory and you type ``ls Fol*/`` it will list the contents of all 3 folders.

### ~ 

The ``~`` is called "tilde" and is commonly located at the top left of the keyboard. It is used in Linux as short hand for the so called home directory- which is usually the highest level directory. For example if you have navigated deep in to your directory structure and quickly want to head back to your top level you can type ``cd ~``

## Outputs

When you execute a command it defaults to printing the result to the shell, which you see in front of you on the screen. But what if you want to keep or use this information?

### >

The greater-than symbol is called "redirect" when used with bash. It is used to store an output to a file rather than simply printed to the screen. For example, the following command will save the output of ``ls``  to a new file called list.txt"

```bash
$ ls > list.txt
```

Be careful however, if you redirect to an existing file it will be overwritten. A safer and more commonly used method is using 2 > symbols to create an 'append' command. What this means is that the output will be added to the end of a file if it already exists, rather than deleting what was already there. Append is used in the following way:

```bash
$ ls >> list.txt
```

### | 

The | symbol in bash is called "pipe". It is used to pass the output of one command to another command. For example, the following will use ``ls`` to list all files in the directory, then wc to count the number of outputs. In effect telling you how many files or folders there are:

```bash
$ ls | wc -l
```

##

Congratulations, hopefully now you can now see how to alter command functions and manipulate outputs in ways that will be useful. You may now wish to continue to [Tutorial 7](https://github.com/bmd-lab/tutorials/wiki/Tutorial-7)

