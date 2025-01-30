# Reading/editing text files

Now that you can navigate around your computer, you may want to see what is written in a file or change it yourself.

## Reading files

### Cat
Cat is short for “concatenate” and is used to print the contents of a file to the screen 

```bash
$ cat filename
```

### Head
Head is like cat but only shows the first 10 lines of a file. If you would like to show more lines, for example 15, you can use the option -n followed by your desired number like this: 

```bash
$ head -n 15 filename
```

### Tail
Tail is like head but for the final few lines of a file. Again, it shows 10 lines by default but can be changed the same way as head:

```bash
$ tail -n 15 filename
```

If a file is in the process of being written you can follow the process with the -f option:

```bash
$ tail -f filename
```

### Grep

Grep or “global regular expression print” is a command that searches files for strings. To search a string, execute 

```bash
$ grep searchstring filename
``` 

This command will return filename: line with searchstring. To search for a string with more than one word, just add quotes around the string: “I am looking for this search string”  

### Wc

wc stands for word count. As the name implies, it is mainly used for analysing files.

```bash
$ wc filename
```

By default it returns a four-column output. The first column shows the number of lines in the file, the second column shows the number of words, the third column shows the number of characters and fourth column is the file name. Using the -l option directs wc to count just the lines.

```bash
$ wc -l filename
``` 

## Editing files

### Vim

Vim is the improved version of Vi or “visual improved”- a Unix text editor.

Vim is a command like cd, but when you use it to target a file you open it in a text editor in which you can see the content of the file. Again it is free and distributed with linux so you will find it almost everywhere.

```bash
$ vim filename
```

If the file already exists, vim will open it. If no file with the name currently exists, vim will create one and open it as a blank document.

Vim has two modes: command and insertion. It begins in command mode, so initially you are not able to edit the file.  

To start insertion mode press the 'i' key. In insertion mode you can move with the arrow keys, type and delete characters similar to how you would in any other document editor you may have used. 

Pressing the [ESC] key ends insertion mode and returns you back to command mode. 

In command mode you can do lots of useful stuff, for example typing ``u`` will undo previous edits; typing /<string> will find a character string (for example if you want to find 007 in your file type ``/007``) and typing '<number>G' will take you to a specific line in your file (for example if you want to go to line 20 in your file type ``20G``).

Command mode is also where you save by typing ':w', save and quit by typing ':wq', or quit without saving with ':q!' (executed as soon as you press the return key). 

Once you're more comfortable with vim you can start using command mode to do powerful things. For example ":sort" sorts all lines of a file alphabetically and ":sort u"  sorts all lines *and* removes any duplicate lines. I wont discuss any more examples here but trust me when I say that vim is worth the time and effort it takes to learn how to use it. 

### Sed

Files can also be edited automatically from the command line, that is to say without opening a text editor like vim does, using the sed command. Sed is short for "stream editor" and can be used to replace text in files in the following way.

```bash
$ sed 's/oldstring/newstring/' filename > newfilename
```

Here "oldstring" is the text that exists in the file that you want to be replaced and "newstring" is the text that will overwrite "oldstring".

### Diff

The diff command in Linux is used to compare the contents of two files line by line and display the differences. It helps identify changes between versions of text files. It is used like this

```bash
diff file1 file2 
```

and compares file1 and file2 and outputs the lines that differ.
The output typically uses:
< (in file1 but not in file2)
> (in file2 but not in file1)
c (change), d (delete), a (add) to indicate modifications.
You can use diff -u file1 file2 for a unified format, showing context around changes.

##

Congratulations, you have learned how to edit files! Now you can see how to connect to other computers including the Tel Aviv University Server in [Tutorial 4](https://github.com/bmd-lab/tutorials/wiki/Tutorial-4)