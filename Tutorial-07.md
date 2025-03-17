# Automating tasks in the shell

Bash can automate simple tasks in the command line. However, the easiest way to get to grips with coding in shell is to use vim to write bash files and then execute them (see [tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)). 

A bash file is any filename with the extension ``.sh``. To make a file executable on Linux type ``chmod +x <filename>.sh``.

To execute the file make sure you are in the same directory as the shell script and type ``./<filename>.sh``

## For loop 

Iterating a task in bash can be done with a for loop. Bash commands between the do and done use something called a variable (in this case, "i"). Here, the variable i loops through the specified range from 1 to 10. The command ``echo`` simply prints the output to the screen so you can see the result.

```bash
for i in {1..10}  
do echo $i  
done
```

In the above example the step size or 'increment' is assumed to be 1, but it's possible to specify a different value. In the following example the step size is defined as '2':

```bash
for i in {1..10..2}  
do echo $i  
done
```

A loop can be run directly from the command line using ; to indicate separate lines. So the first example can be accomplished by typing

```bash
$ for i in {1..10}; do echo $i; done 
```

However, working in this way quickly becomes confusing. What's more, you risk losing your progress because you don't have the code in saved files. For these reasons I still recommend using vim and creating .sh files. 

## If condition

Simple logic can be implemented in bash with the if statement. If the condition is wrong, the commands between else and fi are executed. In this case bash is checking if "foo" is the same as "foo", which it is.

```bash
if [ "foo" = "foo" ]
then
echo "expressions are the same"
fi
```

It's also possible to program a response if the condition is not true using "else":

```bash
if [ "foo1" = "foo2" ]
then
echo "expressions are the same"
else
echo "expressions are not the same"
fi
```

### Comparison operators
 
In the above examples the "=" sign is providing the equal condition to the if statement. It's possible to change the comparison to NOT equal by using the operator "!=". 
When we compare numbers there are many more operators we can use. See if you can predict how bash will respond to the following examples:

"-eq" is equal to

```bash
if [ 2 -eq 2 ]
```

"-ne" is not equal to

```bash
if [ 2 -ne 2 ]
```

"-gt" is greater than

```bash
if [ 2 -gt -2 ]
```

"-ge" is greater than or equal to

```bash
if [ 2 -ge 2 ]
```

"-lt" is less than

```bash
if [ 2 -lt -2 ]
```

"-le" is less than or equal to

```bash
if [ -2 -le 2 ]
```

"<" is less than (within double parentheses)

```bash
((-2 < 2))
```

"<=" is less than or equal to (within double parentheses)

```bash
((-2 <= 2))
```

">" is greater than (within double parentheses)

```bash
((-2 > 2))
```

">=" is greater than or equal to (within double parentheses)

```bash
((2 >= -2))
```

## For loop \& if condition

For loops and if conditions can be combined to great effect. Here is an example of a for loop and if condition used together:

```bash
for i in {-5..5}
do if [ $i -lt 0 ]
then 
echo "$i is a negative number" 
else
echo "$i is a positive number"
fi 
done
```

## Commenting

An important aspect of good coding practice is commenting to explain what lines of your code do. The more complicated the code, the more necessary it is to comment well. 

Commenting in bash is done with the character #. Anything written after this symbol will be ignored by the computer, allowing you to write anything you like. This only works within  a line however, each new line will need another # if you want to keep commenting. Using the previous example we can comment in the following way. 


```bash
for i in {-5..5}                # for a number between -5 and 5
do if [ $i -lt 0 ]              # if that number is less than 0
then 
echo "$i is a negative number"  # say that the number is negative
else
echo "$i is a positive number"  # otherwise say the number is positive
fi 
done
```

##

Congratulations, you have learned how to use the advanced options of Linux commands. Now you can move on to [Tutorial 8](https://github.com/bmd-lab/tutorials/wiki/Tutorial-8)!