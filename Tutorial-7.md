# Automating tasks in the shell

Bash can automate simple tasks in the command line. However, the easiest way to get to grips with coding in shell is to use vim to write bash files and then execute them (see [tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)). 

A bash file is any filename with the extension ``.sh``. To make a file executable on Linux type ``chmod +x <filename>.sh``.

To execute the file make sure you are in the same directory as the shell script and type ``./<filename>.sh``

## For loop 

Iterating a task in bash can be done with a for loop. Bash commands between the do and done use something called a variable (in this case, "i"). Here, the variable i loops through the specified range from 1 to 10. The command ``echo`` simply prints the output to the screen so you can see the result.

```
for i in {1..10}  
do echo $i  
done
```

In the above example the step size or 'increment' is assumed to be 1, but it's possible to specify a different value. In the following example the step size is defined as '2':

```
for i in {1..10..2}  
do echo $i  
done
```

A loop can be run directly from the command line using ; to indicate separate lines. So the first example can be accomplished by typing

``$ for i in {1..10}; do echo $i; done ``

However, working in this way quickly becomes confusing. What's more, you risk losing your progress because you don't have the code in saved files. For these reasons I still recommend using vim and creating .sh files. 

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

### Comparison operators
 
In the above examples the "=" sign is providing the equal condition to the if statement. It's possible to change the comparison to NOT equal by using the operator "!=". 
When we compare numbers there are many more operators we can use. See if you can predict how bash will respond to the following examples:

"-eq" is equal to

```
if [ 2 -eq 2 ]
```

"-ne" is not equal to

```
if [ 2 -ne 2 ]
```

"-gt" is greater than

```
if [ 2 -gt -2 ]
```

"-ge" is greater than or equal to

```
if [ 2 -ge 2 ]
```

"-lt" is less than

```
if [ 2 -lt -2 ]
```

"-le" is less than or equal to

```
if [ -2 -le 2 ]
```

"<" is less than (within double parentheses)

```
((-2 < 2))
```

"<=" is less than or equal to (within double parentheses)

```
((-2 <= 2))
```

">" is greater than (within double parentheses)

```
((-2 > 2))
```

">=" is greater than or equal to (within double parentheses)

```
((2 >= -2))
```

## For loop \& if condition

For loops and if conditions can be combined to great effect. Here is an example of a for loop and if condition used together:

```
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


```
for i in {-5..5}                # for a number between -5 and 5
do if [ $i -lt 0 ]              # if that number is less than 0
then 
echo "$i is a negative number"  # say that the number is negative
else
echo "$i is a positive number"  # otherwise say the number is positive
fi 
done
```

# Running long scripts on the POWER cluster

Usually it is the case that you need to maintain the connection to the cluster to keep a script running. As you begin to run more advanced codes, you may find that the time they take an inconvenient amount of time to complete. This can become especially frustrating if a random drop in the VPN or wifi causes the code to halt and then has to be started again. 

Luckily it is possible to set codes running on the cluster in the background, so that you may disconnect and leave them running. There are several ways to accomplish this but for the POWER server it is recommended to use the "screen" command.

To start a new screen session type "screen" and press enter. This will start a new screen session with a blank shell. To detach from a screen session type Ctrl+a then Ctrl+d to return to your normal shell, which will keep the new screen session running in the background. To reattach a detached screen type ``$ screen -r``

You can have multiple screens running each with a session name. To identify the name of the session type

 ``$ screen -ls``

Once you know the session ID you can reattach to that specific session by typing ``$screen -r [session name]``. 

You can give a new screen a name with 

``$ screen -S <name>``

Or rename a screen that you are currently inside with Ctrl+A, then capital A. You will see the prompt “Set windows title to: <current name>”. Just use backspace to delete the current name and you can change it to what you want.

You can close a session by typing

``$ screen -XS <session-id> quit``

The rationale for which is "-X" is the option to execute a command, "-S" indicates the session ID to execute on and "quit" terminates the session. For example: ``$ screen -XS 20411 quit``


##

Congratulations, you have learned how to use the advanced options of Linux commands. Now you can move on to [Tutorial 8](https://github.com/bmd-lab/tutorials/wiki/Tutorial-8)!