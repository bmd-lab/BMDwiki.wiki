# Using Python

Let's test that your python install was succesful and perform some basic exercises to get used to python. 

First, you should activate Mamba. This depends on what you called your environment in the previous section"

```
mamba activate default
```

Then, these are some basic examples to introduce you to basic Python syntax.

```
# This program prints "Hello, World!"
print("Hello, World!")
```


This is how to use the print() function to display output.


This program takes user input and performs basic addition.

```
# Get two numbers from the user
num1 = float(input("Enter the first number: "))
num2 = float(input("Enter the second number: "))

# Add the two numbers
result = num1 + num2

# Display the result
print("The sum is:", result)
```

This is how to use input() to take user input and shows how to perform basic data conversion with (float()).

This next program checks if a number is even or odd.

```
# Ask the user for a number
number = int(input("Enter a number: "))

# Check if the number is even or odd
if number % 2 == 0:
    print(number, "is even.")
else:
    print(number, "is odd.")
```

This small code shows how to use if/else statements for decision-making in Python and the modulo operator `%` to find remainders.