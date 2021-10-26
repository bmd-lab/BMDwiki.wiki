# Automating tasks in the shell

## Introduction

Bash can automate simple tasks in the command line. However, the easiest way to get to grips with coding in shell is to use vim to write bash files and then execute them (see [tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)). 

A bash file is any filename with the extension ``.sh``. To make a file executable on Linux type ``chmod +x <filename>.sh``.

To execute the file make sure you are in the same directory as the shell script and type ``./<filename>.sh``

## For loop 

Iterating a task in bash can be done with a bash for loop. The variable i loops through the specified range, here from 1 to 10. Bash commands between the do and done use something called a variable (in this case, "i"). The command ``echo`` simply prints the output to the screen so you can see the result.

```
for i in {1..10}  
do  
   echo $i  
done
```

## If condition

Simple logic can be implemented in bash with the if statement. If the condition is true, the commands between then and else are executed. If the condition is wrong, the commands between else and fi are executed. In this illustration case the condition checked in the if statement is the existence of a test.txt file.

```
if [[ -f test.txt ]]; then
echo "file exists"
else
echo "file does not exist"
fi
```

## For loop \& if condition

Here is an example of a for loop and if condition used together:

```
for i in {-5..5}
do if [ $i -lt 0 ]
then echo "$i is a negative number" 
fi 
done
```


##

Congratulations you have finished the BMD bash tutorials! 

