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

## Functions

A **function** in Python is a reusable block of code that performs a specific task. Functions help avoid repetition by allowing you to write code once and use it multiple times. They take **inputs** (called arguments), process them, and return **outputs**.

### Structure of a Function
A function in Python is defined using the `def` keyword, followed by the function name and parentheses. Inside the parentheses, you can specify inputs (parameters). The body of the function contains the instructions, and the result is returned using the `return` keyword.

### Example: A Simple Function
Here’s an example of a basic Python function that calculates the square of a number:

```python
# Define the function
def square(number):
    """Returns the square of a given number."""
    return number ** 2

# Call the function
result = square(5)
print("The square of 5 is:", result)
```

## Classes

A **class** in Python is a blueprint for creating **objects**. Objects are instances of classes, and they bundle together **data** (called attributes) and **behaviors** (called methods). Classes are especially useful for organizing complex programs or modeling real-world entities.

### Structure of a Class
A class is defined using the `class` keyword, followed by the class name. Inside the class, you define:
- **Attributes**: Variables that hold data about the object.
- **Methods**: Functions defined inside the class that describe its behavior.

### Example: A Simple Class
Here’s a basic example of a Python class to represent a `Car`:

```python
# Define the class
class Car:
    """A simple class to represent a car."""
    
    # Constructor method to initialize attributes
    def __init__(self, make, model, year):
        self.make = make      # The manufacturer of the car
        self.model = model    # The model of the car
        self.year = year      # The production year of the car
    
    # Method to describe the car
    def describe(self):
        """Returns a descriptive string about the car."""
        return f"{self.year} {self.make} {self.model}"
    
    # Method to simulate the car starting
    def start(self):
        """Simulates starting the car."""
        return f"The {self.make} {self.model} is now starting!"
        
# Create an instance (object) of the class
my_car = Car("Toyota", "Corolla", 2020)

# Use the methods of the class
print(my_car.describe())  # Output: 2020 Toyota Corolla
print(my_car.start())     # Output: The Toyota Corolla is now starting!
```

## Imports

In Python, "imports" allow you to use code written by others (or yourself in other files) in your current script. For example, pymatgen is a library with pre-written code for materials science applications. To use it, we "import" its modules or specific classes and functions.

Example:
```python
from pymatgen.core import Structure
```

A good idea is to separate your code and have each function written in a different file, with the main program incorporating everything together. this is know as "modular programing". To import your own functions, you should use the following format:

```python
form path.to.file import function
```

Note: if the files are both in the same directory, no path is needed and the format should be:

```python
from filename import function
```