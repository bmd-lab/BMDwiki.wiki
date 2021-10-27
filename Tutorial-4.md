# Automating tasks in the shell

Bash can automate simple tasks in the command line. However, the easiest way to get to grips with coding in shell is to use vim to write bash files and then execute them (see [tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)). 

A bash file is any filename with the extension ``.sh``. To make a file executable on Linux type ``chmod +x <filename>.sh``.

To execute the file make sure you are in the same directory as the shell script and type ``./<filename>.sh``

## For loop 

Iterating a task in bash can be done with a for loop. Bash commands between the do and done use something called a variable (in this case, "i"). Here, the variable i loops through the specified range from 1 to 10. The command ``echo`` simply prints the output to the screen so you can see the result.

```
for i in {1..10}  
do  
echo $i  
done
```

## If condition

Simple logic can be implemented in bash with the if statement. If the condition is wrong, the commands between else and fi are executed. In this case bash is checking if "foo" is the same as "foo", which it is.

```
if [ "foo" = "foo" ]
then
echo "expressions are the same"
fi
```

It's also possible to program a response if the condition is not true using "else":

```
if [ "foo1" = "foo2" ]
then
echo "expressions are the same"
else
echo "expressions are not the same"
fi
```

If you want to compare numbers instead of strings, it's useful to know the various possible conditions.

"-eq" is equal to

```
if [ "$a" -eq "$b" ]
```

"-ne" is not equal to

```
if [ "$a" -ne "$b" ]
```

"-gt" is greater than

```
if [ "$a" -gt "$b" ]
```

"-ge" is greater than or equal to

```
if [ "$a" -ge "$b" ]
```

"-lt" is less than

```
if [ "$a" -lt "$b" ]
```

"-le" is less than or equal to

```
if [ "$a" -le "$b" ]
```

"<" is less than (within double parentheses)

```
(("$a" < "$b"))
```

"<=" is less than or equal to (within double parentheses)

```
(("$a" <= "$b"))
```

">" is greater than (within double parentheses)

```
(("$a" > "$b"))
```

">=" is greater than or equal to (within double parentheses)

```
(("$a" >= "$b"))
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

