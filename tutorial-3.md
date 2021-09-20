# Editing text files 
## Vim

Vim is the improved version of Vi or “visual improved”- a Unix text editor.

Vim is a command like cd, but when you use it to target a file you open it in a text editor in which you can see the content of the file. Again it is free and distributed with linux so you will find it almost everywhere.

Vim has two modes: command and insertion. It begins in command mode, so initially you are not able to edit the file.  

To start insertion mode press the 'i' key. In insertion mode you can move with the arrow keys, copy and paste, delete and type, similar to how you would in any other document editor you may have used. 

Pressing the [ESC] key ends insertion mode and returns you back to command mode. 

In command mode you can find a <string> by typing '/<string>' or go to a specific line number by typing '<number>G'.

You can also save by typing ':w', save and quit by typing ':wq', or quit without saving with ':q!' (executed as soon as you press the return key). 

Once you're comfortable with vim you can start using command mode to do powerful things. For example ":sort" sorts all lines of a file alphabetically and ":sort u"  sorts all lines \textit{and} removes any duplicate lines.

There are a LOT of powerful things you can do with vim, I wont discuss any more here but trust me when I say that vim is worth the time and effort it takes to learn how to use it. 

Congratulations, you have learned how to edit files with vim! Now you can move on to [Tutorial 4](https://github.com/bmd-lab/tutorials/wiki/Tutorial-4)

## Advanced text editing 

### Sed command

A commonly encountered text editing task is the replacement of specific works in a text file. This can be one with the bash command sed. The following sed command replaces any occurrence of oldvalue in the file test.txt with the newvalue.

``sed -i -e "s/oldvalue/newvalue/g" test.txt``