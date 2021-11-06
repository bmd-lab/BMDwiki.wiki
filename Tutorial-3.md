# Reading/editing text files

Now that you can navigate around your computer, you may want to see what is written in a file, or change it ourselves.

## Reading files

### Cat
Cat is short for “concatenate” and is used to print the contents of a file to the screen 

``cat filename``

### Head
Head is like cat but only shows the first 10 lines of a file. If you would like to show more lines, for example 15, you can use the option -n followed by your desired number like this: 

``head -n 15 filename``

### Tail
Tail is like head but for the final few lines of a file. Again, it shows 10 lines by default but can be changed the same way as head:

``tail -n 15 filename``

If a file is in the process of being written you can follow the process with the -f option:

``tail -f filename``

### Grep

Grep or “global regular expression print” is a command that searches files for strings. To search a string, execute 

``grep searchstring filename`` 

This command will return filename: line with searchstring. To search for a string with more than one word, just add quotes around the string: “I am looking for this search string”  

## Editing files

### Vim

Vim is the improved version of Vi or “visual improved”- a Unix text editor.

Vim is a command like cd, but when you use it to target a file you open it in a text editor in which you can see the content of the file. Again it is free and distributed with linux so you will find it almost everywhere.

``vim filename``

If the file already exists, vim will open it. If no file with the name currently exists, vim will create one and open it as a blank document.

Vim has two modes: command and insertion. It begins in command mode, so initially you are not able to edit the file.  

To start insertion mode press the 'i' key. In insertion mode you can move with the arrow keys, copy and paste, delete and type, similar to how you would in any other document editor you may have used. 

Pressing the [ESC] key ends insertion mode and returns you back to command mode. 

In command mode typing ``u`` will undo previous edits.

In command mode you can find a character string by typing /<string>. For example if you want to find 007 in your file type ``/007``.

In command mde you can go to a specific line number by typing '<number>G'. For example if you want to go to line 20 in your file type ``20G``.

You can also save by typing ':w', save and quit by typing ':wq', or quit without saving with ':q!' (executed as soon as you press the return key). 

Once you're comfortable with vim you can start using command mode to do powerful things. For example ":sort" sorts all lines of a file alphabetically and ":sort u"  sorts all lines \textit{and} removes any duplicate lines.

There are a LOT of powerful things you can do with vim, I wont discuss any more here but trust me when I say that vim is worth the time and effort it takes to learn how to use it. 

### Sed

Files can also be edited automatically from the command line using sed. Sed is short for "stream editor" and can be used in the following way.

``sed 's/oldstring/newstring/' filename > newfilename``

##

Congratulations, you have learned how to edit files! Now you can move on to [Tutorial 4](https://github.com/bmd-lab/tutorials/wiki/Tutorial-4)