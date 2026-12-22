---
title: "Programming & Automation Foundations"
date: 2026-12-22
tags: ["Programming", "Automation"]
---

# Introduction

## Important Definitions

**Programming** is the process of designing and writing instructions that a computer can execute to perform specific tasks.It involves translating problems and requirements into logical instructions using programming languages, enabling the development of software.

**Automation** involves using computer technology to execute tasks and processes with minimal or no manual intervention. Through programming, repetitive tasks and workflows can be automated to improve efficiency, consistency and reliability.
## Why is programming a fundamental skill in cloud security?

I consider programming a fundamental skill in cloud security, not only because it enables the automation of repetitive tasks and security operations, but also because it develops the technical literacy required to understand how software is built and operates. The ability to read, interpret and assess code is important for identifying insecure implementations, detecting potentially malicious code and recognising unintended software behaviour. Furthermore, familiarity with programming and software development principles facilitates effective communication and collaboration with software engineers and other technical professionals.

For these reasons, I prioritised learning, applying and practising programming to develop practical programming capabilities alongside the technical understanding necessary to work effectively within software development and security engineering environments.

## Choice of Programming Language: Python

Python was selected as the starting programming language based on its readability, relatively straightforward syntax and versatility. It is widely recommended as an entry point into programming because its accessible syntax allows learners to focus on understanding fundamental programming concepts and developing problem-solving skills without initially dealing with excessive language complexity.

# Programming Architecture Overview 

with scroll links

Here is an overall architectural model of programming that I have been developing throughout my learning process. I find that organising programming concepts in this way helps me reason about how they relate to and interact with one another, rather than treating them as isolated topics. 


![[Pasted image 20261207014652.png]]

## The Programming Foundation

represents the fundamental nature of programming: performing computations on data. Computation involves applying different types of operations to manipulate and process data. These include:

- **Arithmetic operations:** Performing mathematical calculations.
- **Comparison operations:** Comparing values to determine their relationship.
- **Logical operations:** Combining or negating Boolean conditions.

Data can take various forms and types, including numerical values, text and collections of values, such as lists and dictionaries.

### Control Flow

In programming, instructions are generally executed sequentially, one at a time, following the order in which they appear in the code. Control flow determines whether particular blocks of code are executed and whether they should be repeated, allowing certain instructions to be skipped or executed multiple times based on specified conditions. This is primarily achieved through two mechanisms:

- **Loops:** Repeat a block of instructions for a specified number of iterations or while a particular condition is satisfied.
- **Conditionals:** Determine whether a block of instructions should be executed based on whether specified conditions are met.

I considered including **comments** in this category, but decided against it because comments are not executable instructions and are ignored by the interpreter during program execution. Unlike loops and conditionals, they do not influence the execution of a program. Instead, comments serve as annotations to explain and document code, making them more appropriately categorised under Development Practices.

### Abstractions

Abstraction helps manage complexity by hiding unnecessary implementation details and exposing only the functionality needed to use a component. When code needs to be reused across a file or project, abstractions such as **functions** and **classes** allow functionality to be organised into reusable components rather than repeatedly writing the same instructions.

These components can be organised into separate files, known as **modules**, and imported wherever needed. Furthermore, abstraction allows developers to use functionality developed by others without necessarily understanding its internal implementation, provided they understand how to interact with it through its exposed interface.

| Concept   | Role                                                                                                                    |
| --------- | ----------------------------------------------------------------------------------------------------------------------- |
| Functions | A reusable unit of code that performs a specific task.                                                                  |
| Classes   | Define structures (blueprints) for creating objects that encapsulate related data (attributes) and behaviour (methods). |
| Modules   | Organise code into separate files that can be imported.                                                                 |

### Execution Environments

Programs may require different package and dependency versions, which can conflict with those installed system-wide. **Virtual environments** isolate project-specific packages and dependencies to prevent such conflicts. Additionally, programs may need restricted access to system resources and permissions, particularly in cases involving AI agents. **Sandboxing** provides an isolated execution environment that restricts access to resources.

### Development Practices 

Development Practices refer to the methods and conventions used to develop, organise and maintain software. 

1. **Styling**: python places strong emphasis on code readability and simplicity, encouraging clear and straightforward solutions over unnecessary complexity. When multiple approaches achieve the same result, preference should generally be given to the simpler and more readable implementation.
	These practices also establish conventions for code formatting and organisation, such as indentation, line length (79 characters under PEP 8), and naming conventions. Variables, constants, functions and classes follow specific capitalisation and naming conventions to maintain consistency and readability across projects.


2. **Methods of Application**: python code can be executed in different ways depending on how it is written and delivered. For example, code can be entered and executed directly in an interactive Python interpreter (REPL) or run from a Python script file (`.py`) through the terminal.

3. **Testing / Debugging**: **:** Involves verifying that code behaves as expected, identifying errors and investigating their causes. This includes testing different inputs and scenarios, using assertions and automated tests to validate functionality, and applying debugging techniques to locate and correct errors.
4. **Implementation**: Involves translating a problem or set of requirements into a working program. This includes planning the solution using techniques such as pseudocode, determining the appropriate logic, tools and programming constructs, and implementing them to achieve the intended results. 

### Programming Language Specific Properties

Programming languages differ in how they operate internally, manage memory and utilise system resources. They also differ in what they abstract, expose and handle automatically, and what responsibilities they leave to the developer.

For example, C generally requires developers to manage memory allocation and deallocation explicitly, whereas Python handles much of this automatically through its memory management system.

I won't explore these differences this learning note. Instead, I'll treat them as a future learning objective to develop a deeper understanding of how programming languages work under the hood.

# Programming Concepts in Depth

## The Programming Foundation
### Data
#### Data Types
 
 Programming involves working with different types of data. Python provides several built-in data types, including:

- Numbers:
    - Integers (`int`): Represent whole numbers without decimal points.
    - Floats (`float`): Represent floating-point numbers, including decimal values.
    - Complex (`complex`): Represent complex numbers consisting of real and imaginary components.
- Text:
    - Strings (`str`): Represent sequences of characters used to store text.
    - Formatted strings (f-strings): A string formatting mechanism that allows expressions and variables to be embedded directly within strings. They are not a separate data type.
- Boolean (`bool`): Represent logical values of `True` and `False`. They are primarily used in comparisons and logical operations to evaluate conditions. In Python, `True` and `False` also correspond numerically to `1` and `0`, respectively.
- Collections: Allow multiple values to be grouped and stored within a single data structure
    - Lists (`list`): Ordered, mutable collections of items that can contain different data types.
    - Tuples (`tuple`): Ordered, immutable collections of items whose elements cannot be reassigned after creation.
    - Sets (`set`): Unordered collections of unique elements that do not contain duplicates.
    - Dictionaries (`dict`): Mutable collections of key-value pairs, where each key maps to a corresponding value.

**Mutability:** Describes whether an object can be modified after its creation. Mutable objects, such as lists, dictionaries and sets, can be modified, whereas immutable objects, such as integers, floats, strings and tuples, cannot have their contents changed after creation. However, variables referencing immutable objects can still be reassigned to different objects.
#### Variables and Constants

allowing values to be referenced, reused and reassigned throughout a program. Alternatively, values can be assigned to constants, which are intended to remain unchanged throughout the program's execution (immutable).

Using values directly throughout a program (hardcoding) can make code harder to maintain. If the same value is used in multiple places, changing it requires locating and updating each occurrence individually. This also makes it harder to identify where and how a particular value is used.

Variables address these issues by providing named references to values. Their names can describe the purpose or meaning of the data they represent, improving code readability, maintainability and reusability.

#### Data Type Conversion

Some data types can be converted into other data types using Python's built-in conversion functions.

```python
age = "25"       # String
age = int(age)   # Integer

price = 10       # Integer
price = float(price)  # Float
```

This is particularly relevant when working with user input and automation. In Python, the `input()` function stores user input as a string. However, if we need to perform numerical computations on that input, we must first convert it into an appropriate data type, such as an integer, using the built-in `int()` function.

In automation, data types are also important because automated processes frequently involve retrieving, storing and processing data from different sources, which may require different types of data.

#### Methods

Methods can be called on objects to perform operations specific to their type. Different data types provide different methods depending on the functionality defined by their underlying classes. For example, `.upper()` can be called on a string to return an uppercase version of its contents.

I don't yet fully understand how Python implements this object-based model or why fundamental data types such as strings are represented as objects. I'll explore this further later on.

### Computation
As established in the Programming Architecture Overview, computation involves applying different types of operations to manipulate and process data.

#### Expressions

An expression is a segment of code consisting of values, variables, operators or other components that Python evaluates to produce a value.

**Simple Expressions:** Expressions that directly represent a value or reference a value through a variable, without combining multiple operands through an operator.
- **Literal:** Directly represents a value written into the code.
- **Variable:** A named reference to an object or value.

**Compound Expressions:** Combine multiple components, such as literals, variables and operators, to perform operations and produce a value.

A compound expression can contain:

- **Operands:** Values or expressions on which an operator performs an operation.
- **Operators:** Symbols or keywords that specify the operation to be performed.
- **Operation:** The computation performed using the operator and its operands.
- **Produced Value:** The result obtained when an expression is evaluated.

![[Pasted image 20261209193347.png]]

#### Algorithm

at it's core is a defined sequence of steps for solving a problem or accomplishing a task.

>[!Example]
>Algorithm Schematic:
>
>Objective: Calculate the average of two numbers.
>
>Steps:
>1. Obtain the first number.
>2. Obtain the second number.
>3. Add both numbers together.
>4. Divide the result by 2.
>5. Display the average.
>
>Python implementation:
>```python
># 1
>num1 = 10
># 2
>num2 = 2
># 3
>total = num1 + num2
># 4
>average = total / 2
># 5
>print(average)  
># 6.0
>```

## Control Flow

### Conditionals

As explained in the Programming Foundation overview, conditionals determine whether a block of instructions should be executed based on whether specified conditions are met.

This is primarily achieved through two mechanisms:

**Comparison operators:** Used to compare values and determine whether a particular condition is satisfied. They evaluate to a Boolean result (`True` or `False`), which can then be used to determine whether a code block should execute.

Here are the comparison operators:

```python
==  # Equal to

!=  # Not equal to

<   # Less than

>   # Greater than

<=  # Less than or equal to

>=  # Greater than or equal to
```

**Logical operators:** Useful when we want to combine multiple conditions to determine whether a code block should be executed.

- **AND (**`**and**`**):** Both conditions must be `True` for the overall condition to be `True`.
    
- **OR (**`**or**`**):** At least one of multiple conditions must be `True` for the overall condition to be `True`.
    
- **NOT (**`**not**`**):** Reverses the Boolean result of a condition. This means that a condition evaluating to `False` becomes `True`, and vice versa. This can be a little confusing logically, as it allows us to execute a code block when a condition is _not_ satisfied.

#### Conditional Structure in Python

`if`, `elif` and `else` are Python keywords used to define conditional structures. Keywords are reserved words in Python's syntax that have specific grammatical roles. They tell Python how to interpret different parts of the code. For example, an `if` statement is interpreted differently from a `class` definition because each uses keywords with a different grammatical purpose.

```python
if condition:
    # Execute this code if the condition is True

elif condition:
    # Execute this code if the previous condition was False
    # and this condition is True

else:
    # Execute this code if all preceding conditions were False
```

Putting it all together:

```python
num1 = 10
num2 = 2

total = num1 + num2

if total >= 12 and num2 == 2:
    print("Numbers are well configured")

elif total < 12:
    print("Numbers are misconfigured")

else:
    print("What have you configured?")
    
# Output:
>>> Numbers are well configured
```

### Loops

As established loops are used to repeat code execution. That can be done in multiple ways.
#### 1. For Loops

Repeat a block of code for each item in an iterable (such as a collection). A `for` loop takes an iterable and executes the code block once for each item, allowing us to perform operations on individual items.

```python
magicians = ['alice', 'calorine', 'david']
>for magician in magicians:
>	print (f"Hello dear {magician.title()} \n\tYour tricks are impressive.")
>print ("\nThank you for your patience magicians")

```

Alternatively, if we want to repeat a block of code a specific number of times without needing a collection of predefined items, we can use the built-in `range()` function. It generates a sequence of integers within a specified range.

```python
for item in range(1, 4):
    print(item)
    
# output
>>>1
>>>2
>>>3
```

#### 2. While Loops

A `while` loop repeatedly executes a block of code as long as a condition is `True`. The condition is checked before each iteration.
```python

number = 1

while number <= 3:
    print(number)
    # Increment the number variable by 1 after each iteration
    number += 1

# Output:
>>> 1
>>> 2
>>> 3
```

#### 3. Do While Loops

Execute their code block at least once before checking the condition to determine whether the loop should repeat. Unlike a normal while loop, the condition is evaluated after the first execution rather than before it.

Python doesn't have a native `do-while` loop, but languages such as C do.

#### Control transfer 

Control transfer refers to mechanisms that alter the normal flow of program execution by transferring control to a different point in the program. In Python, this is achieved through keywords such as `break`, `continue` and `return`, among others.

These mechanisms are particularly useful in loops and functions, allowing us to change how and when execution proceeds. For example:

- `break`**:** Terminates the current loop immediately and continues execution after the loop.
- `continue`**:** Skips the remainder of the current iteration and proceeds to the next iteration of the loop.
- `return`**:** Exits the current function and optionally returns a value.

## Abstractions
### Functions

A function is a reusable unit of code that performs a specific task. It can optionally accept inputs through its interface and produce an output.

A **function definition** is a statement that creates a function and specifies its name, parameters and code to be executed when called. In Python, this is done using the `def` keyword:

```python
# def function_name(parameters):
#     function body
```

The **function body** contains the instructions that define what the function does. Parameters specify the inputs that the function can receive. It is also good practice to use **docstrings** to explain a function's purpose, parameters and return value, helping others understand how to use its interface.

For example:

```python
def add(a, b):
    """Return the sum of two numbers."""
    return a + b
```

Here, the function is named `add`, and its parameters are `a` and `b`.

We can perform a **function call** to execute a previously defined function and access its functionality through its interface:

```python
total = add(6, 6)

print(total)

#Output:
>>> 12
```

Here, the values `6` and `6` are passed as arguments to the function. Python assigns these values to the corresponding parameters `a` and `b`.

Notice that we didn't need to write the addition computation again when calling the function. The implementation is abstracted behind the function's interface, allowing us to reuse its functionality without needing to repeat or interact directly with its internal instructions.

**Parameters vs Arguments**:

Although the terms are sometimes used interchangeably in informal discussions, they have distinct meanings:
- **Parameters:** The names specified in the function definition that represent the inputs a function can receive.
- **Arguments:** The actual values or expressions supplied when calling the function.

When defining functions, we can specify required and optional parameters.

- **Required parameters:** Parameters that must receive an argument when the function is called.
- **Optional parameters:** Parameters that have default values assigned in the function definition. If no argument is provided, the default value is used.

For example:

```python
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Mustafa")
greet("Mustafa", "Welcome")

# Output:
# Hello, Mustafa!
# Welcome, Mustafa!
```

The order in which arguments are supplied is important when using **positional arguments**, as Python assigns them to parameters according to their position in the function definition. Supplying arguments in the wrong order can result in unexpected behaviour or errors.

Alternatively, we can use **keyword arguments**, specifying the parameter name when passing its value. This allows arguments to be supplied without relying on their positional order.

```python
def describe_product(name, price):
    print(f"{name} costs £{price}.")

describe_product(price=12.99, name="Notebook")

# Output:
>>> Notebook costs £12.99.
```

When documenting functions, it is good practice to use docstrings to explain the purpose of each parameter, including its expected value and whether it is optional.

**Finally, we can collect an arbitrary number of arguments using asterisks:**

- One asterisk (`*args`) collects an arbitrary number of additional positional arguments into a tuple:

```python
def sandwich_content(*content):
    print (f"your sandwich contain the following:\n{content}")

sandwich_content("shawarma", "salad", "onions", "fries")

# output
>>> your sandwich contain the following:
>>> ('shawarma', 'salad', 'onions', 'fries')

```

- Two asterisks (`**kwargs`) collect an arbitrary number of additional keyword arguments into a dictionary:

```python
def make_car(car_manifacturer, car_model, **car_details):
    car_details ["vehicle_manifacturer"] = car_manifacturer
    car_details ["vehicle_model"] = car_model
    return car_details

car = make_car("bmw", "s6", color="blue", print="none")
print (car)

# output
>>>{
   'color': 'blue',
    'print': 'none',
    'vehicle_manifacturer': 'bmw',
    'vehicle_model': 's6'
}
```

### Classes
#### Object-Oriented Programming 

Object-Oriented Programming (OOP) is a programming approach that organises code around **objects**, rather than relying exclusively on functions and sequences of instructions.

Objects are created from **classes**, which act as blueprints defining their attributes (data) and methods (behaviour).

Think of a class as a blueprint for a particular type of entity. It defines the common properties and behaviours that its objects can have.

For example, a `Dog` class could define common attributes (properties) such as:

- **Name:** The dog's name.
- **Legs:** The number of legs.
- **Size:** The dog's physical size.
- **Breed:** The dog's breed.

It could also define methods representing behaviour, such as:

- `bark()`: Makes the dog bark.
- `play()`: Represents the dog playing.
- `roll_over()`: Makes the dog perform a roll-over.

From this blueprint, we can create individual dog objects (instances). Each instance follows the general structure defined by the class but has its own attribute values.

For example, two dog instances could have access to the same attributes and methods while having different names, breeds, sizes and other characteristics.

This allows us to define common structures and behaviours once and reuse them across multiple objects.

#### Class Definition

A class is defined using the `class` keyword, followed by the class name and a colon. The indented block beneath it contains the class body, where attributes and methods can be defined, following a structure similar to a function definition.

Python uses **PascalCase** by convention when naming classes, meaning each word begins with a capital letter.

```python
class Dog:
    """A simple representation of a dog."""

    # Class body
```

#### Class Body

As established, we can define attributes that are shared across instances of a class. These are called **class attributes** and are defined directly inside the class body, outside its methods.

```python
class Dog:
    """A simple representation of a dog."""

    # Shared class attribute
    animal_type = "dog"
```

Next, we use the `__init__` method, which is automatically called when a new instance of a class is created. It allows us to initialise the instance with custom values for its attributes, using the arguments provided when calling the class.

Here we can define our **instance attributes**, which are variables associated with a specific instance and used to store its individual data.

```python
class Dog:
    """A simple representation of a dog."""

    # Shared class attribute
    animal_type = "dog"

    def __init__(self, name, age):
        # Instance attributes
        self.name = name
        self.age = age
```

From there, we can define additional behaviours associated with the class using **methods**. Methods are fundamentally functions; however, functions defined within a class are referred to as methods.

```python
class Dog:
    """A simple representation of a dog."""

    # Shared class attribute
    animal_type = "dog"

    def __init__(self, name, age):
        # Instance attributes
        self.name = name
        self.age = age

    # Instance method
    def bark(self):
        print(f"{self.name} is barking.")
```

#### Creating an Instance of a Class

This can be done through two ways:

1. Assign the instance to a variable
```python
dog1 = Dog("Mario", 3)
```

2. Create an instance without assigning it to a variable
```python
Dog("Mario", 3)
```

Both create an instance. The difference is whether the reference is retained or not.

#### Class Operations

Attributes and methods can also be added to a class after its definition. However, this is less common than defining them directly within the class body, so I won't explore it in further details.

#### Inheritance

Inheritance allows us to create a new class based on an existing class, allowing it to reuse and extend the functionality of the parent class.

- **Parent class (Superclass):** The existing class whose accessible attributes and methods can be inherited.
- **Child class (Subclass):** The new class that inherits from the parent class.

The child class inherits methods and class attributes from the parent class. It can also define its own additional attributes and methods or override inherited methods to provide specialised behaviour.

This is done using the following syntax:

```python
# ChildClassName (ParentClassName)
class ElectricCar(Car):
    """Represent aspects of a car specific to electric vehicles."""
```

A child class does not necessarily need its own `__init__` method. If one is not defined, it automatically inherits and uses the parent's `__init__` method.

However, if we define our own `__init__` method in the child class, we can use `super().__init__()` to explicitly call the parent's initialisation implementation. We can then extend it by adding additional attributes specific to the child class.

```python
class ElectricCar(Car):
    """Represent aspects of a car specific to electric vehicles."""

    def __init__(self, make, model, year, battery_size):
        super().__init__(make, model, year)
        self.battery_size = battery_size
```

#### Composition

Composition is an OOP design principle where a class contains an instance of another class.

Instead of placing all functionality inside one large class, we separate responsibilities into smaller classes.

### Modules

A module extends the idea of abstraction by organising related functionality into a separate unit (file).

To use a module in our code, we first need to define the desired functionality in a Python file. For example, we can create a file named `network.py` containing a function:

```python
# network.py

def connect():
    print("Connecting to network...")
```

#### Import

Once that is done, we can import the module using the `import` keyword in our code file:

```python
import network
```

This imports the module, allowing us to access its functions, classes and variables through the module name.

We can also import all names exposed by a module using:

```python
from network import *
```

However, this approach is generally discouraged because it can cause naming conflicts and make it harder to identify where imported names originate.

Alternatively, we can import specific names from a module:

```python
from network import connect, disconnect
```

We can then call the imported functions directly, without using the module name.

#### Name Call

To call a name defined in an imported module, we use the following syntax:

```python
network.connect()
```

To call a specific name imported from a module, we use the following syntax:

```python
connect()
disconnect()
```

The difference is that importing a module directly retains the module name as a prefix when accessing its contents. This makes it easier to identify where a function originates and helps avoid naming conflicts when different modules contain names that are identical.

When importing specific names, the module name is omitted when calling them. This can make their origin less obvious and potentially cause naming conflicts.

#### Module Aliases

On the other hand, we can give an alias to a module, which is useful when its name is too long:

```python
import network as nw

nw.connect()
```

### Scope

Scope refers to the area of a program where a variable or name is visible and can be accessed.

There are four main scopes in Python, commonly referred to by the LEGB rule.

#### Built-in Scope

Names provided by Python itself, such as `print()`, `len()`, and `sum()`.

These names are available throughout the program without needing to define or import them.

#### Global Scope

Global scope refers to names available at the module level. These include names defined directly in the file and names imported from other modules.

They can be accessed by code throughout the module, including within functions and classes.

#### Local Scope

Refers to the scope within a function. 

Names defined inside a function are generally accessible only within that function. 

#### Enclosing Scope

This occurs when a function is defined inside another function.

The inner function can access names defined in its enclosing function, allowing nested functions to use variables from their outer function.

However, the enclosing function cannot directly access names defined within the scope of the inner function.

## Execution Environments

### Virtual Environments

In Python, a **virtual environment** is an isolated environment created for a specific project. It allows us to install and manage dependencies (external libraries and packages) independently of d the system-wide Python libraries and packages.

#### Why are they important?

Without virtual environments, different projects may require different versions of the same library, potentially causing dependency conflicts.

Example:

- Project A requires Django 4.2.
- Project B requires Django 5.0.

A virtual environment allows each project to maintain its own dependencies without interfering with the other.

### Sandboxing

Sandboxing is a security technique that isolates a program or process within a restricted environment, limiting its access to system resources and other parts of the system.

This allows code to execute without having unrestricted access to the host system, reducing the potential impact of malicious or unintended behaviour.

**Example:** Running untrusted code or an AI agent inside a sandbox can restrict its access to files, network resources and system operations, helping prevent unintended or malicious actions from affecting the host system.

I will explore the different approaches to implementing sandboxing in later editions of this learning note.

## Development Practices
### Methods of Application

This section, refers to the different methods through which Python code can be executed. These can be broadly divided into two approaches:

#### Terminal-Based Execution

Python code can be executed through the terminal in two main ways.

*1. Interactive Interpreter (REPL)*

We can launch Python's interactive interpreter by entering the following command in the terminal:

```zsh
python
```

This opens the Python interpreter, allowing us to enter and execute Python statements interactively:

```python
>>> print("hello")
hello
>>> x = 10
>>> x + 5
15
>>> exit()
```

This is called the **REPL (Read-Eval-Print Loop)**. It reads an instruction, evaluates it, displays the result and waits for the next instruction.

*2. Direct Command Execution*

Alternatively, we can execute Python statements directly from the shell using the `-c` option.

```bash
# Single statement
python -c 'print("hello")'

# Multiple statements
python -c 'x = 10; print(x * 2)'
```

This is useful for executing quick commands without creating a `.py` file.

Note: The shell processes the command before passing it to Python. Therefore, quoting matters because it determines how the shell interprets the command and which parts are passed to the Python interpreter.

#### File-Based Execution

Here, we store Python code in `.py` files and execute it through two main approaches.

*1. Executing a Python file*

Given a file named `hello.py` containing:

```python
print("Hello!")
```

We can execute it using:

```shell
python hello.py
```

Alternatively, we can execute a module using Python's `-m` flag:

```shell
python -m module_name
```

This tells Python to locate and execute the specified module.

*2. Executing a Python file directly*

A Python file can also be executed directly by calling its path, provided it has the appropriate permissions and a shebang line specifying the interpreter.

For example, we can add this line at the beginning of `hello.py`:

```python
#!/usr/bin/env python3
```

Then grant it execute permissions:

```shell
chmod +x hello.py
```

Execute it using:

```shell
./hello.py
```

### Implementation

At this stage, my implementation style is still developing. My practical experience so far includes completing all exercises from Python Crash Course, automating my backup process and implementing parts of The Farmer Was Replaced video game.

My current approach to implementation is goal-oriented. I first identify the outcome I want to achieve, then consider how to reach it in the simplest way possible.

While doing so, I aim to keep the code organised and consider modularity and reusability where appropriate. The intention is to avoid unnecessary complexity while producing solutions that are easy to understand, maintain and extend.

This is an area I intend to improve through continued practice and exposure to different programming approaches.

### Styling

#### The Zen of Python

Python has an underlying philosophy that influences how code is written and structured. This philosophy is expressed through **The Zen of Python**, which outlines principles that encourage simplicity, readability and clarity.

It can be accessed directly through the Python interpreter:

```python
import this
```

Some of its principles that I find particularly relevant include:

- Beautiful is better than ugly.
- Explicit is better than implicit.
- Simple is better than complex.
- Readability counts.
- Errors should never pass silently.

My implementation approach is influenced by these principles. I aim to favour straightforward, readable and maintainable code while avoiding unnecessary complexity.

#### PEP 8

While the Zen of Python outlines the philosophy behind Python's design, PEP 8 provides concrete style guidelines for writing consistent and readable Python code.

It covers conventions such as:

- Naming: `snake_case` for functions and variables, `PascalCase` for classes and `UPPER_CASE` for constants.
- Indentation: Using four spaces per indentation level.
- Whitespace: Maintaining consistent spacing around operators and within expressions.
- Line Length: Generally limiting code lines to 79 characters.
- Comments Writing clear and useful comments where necessary.

Following these conventions helps maintain consistency, improves readability and makes code easier to work with across projects.

### Testing 

Testing is an essential part of software development. It helps ensure that a program behaves as expected and continues to function correctly, particularly after changes or new features have been introduced.

When testing, we need to consider how the program should behave under different circumstances, including normal and unexpected conditions.

For example, if we have a function that adds two numbers, we might want to test:

- Whether it correctly adds two positive numbers.
- Whether it handles negative numbers.
- Whether it handles zero.
- Whether it handles unexpected inputs.

```python
def add(a, b):
    return a + b
def test_add():
    assert add(2, 3) == 5
    assert add(-2, -3) == -5
    assert add(0, 5) == 5
```

#### Unit Testing

There are several approaches to testing software, each serving a different purpose. One of the approaches taught in _Python Crash Course_ is **unit testing**, which focuses on testing individual components of a program.

#### Test Cases

A test case defines a specific scenario used to verify that a piece of code behaves as expected. It typically involves providing an input, defining the expected result and checking whether the actual output matches that result using an assertion.

Multiple test cases can be used to test different inputs, conditions and scenarios, helping ensure that a function behaves correctly across its expected range of use.

#### Python Testing Framework

`pytest` is a third-party testing framework used to write and run tests for Python code. It allows us to create test functions that verify whether the output of our code matches the expected results using `assert` statements.

I will demonstrate how this works in Python in the following sections.

Third-party means that a library or framework is developed and maintained outside Python's standard library. It may be maintained by an independent developer, a company, an organisation or a community.

#### Assertions

An assertion is a statement used to check whether a condition is true. In Python, we use the `assert` keyword to verify that an expression evaluates to `True`.

If the condition is `True`, execution continues. If it is `False`, Python raises an `AssertionError`.

```python
age = 25
assert age >= 18
```

If the condition is false:

```python
age = 15
assert age >= 18

#output
>>>AssertionError
```

#### Creating Tests with `pytest`

To create and run tests using `pytest`, we generally follow these steps:

1. **Create a test file:** Pytest automatically discovers test files whose names start with `test_` or end with `_test.py`.
2. **Import the code:** Import the function, class or module we want to test. 
3. **Define test functions:** Create functions whose names start with `test_`.
4. **Define the expected behaviour:** Determine what the code should return or how it should behave under different conditions.
5. **Use assertions:** Use `assert` statements to compare the actual result against the expected result.
6. **Run the tests:** Execute `pytest` in the terminal to run the discovered tests.

Suppose we have a file called `calculator.py`:

```python
def add(a, b):
    return a + b
```

We create a test file called `test_calculator.py`:

```python
from calculator import add

def test_add_positive_numbers():
    assert add(2, 3) == 5

def test_add_negative_numbers():
    assert add(-2, -3) == -5

def test_add_zero():
    assert add(5, 0) == 5
```

Run the tests in the terminal:

```zsh
pytest
```

If an assertion evaluates to `False`, pytest reports the test as failed and provides information about the failure. If it evaluates to `True`, the test passes.

#### Tests Organisation

Usually, we organise tests into separate files based on the functionality or component being tested.

```dir
calculator_project/
│
├── calculator.py
│
└── tests/
    ├── test_addition.py
    ├── test_subtraction.py
    └── test_multiplication.py
```

However, the organisation of tests also depends on the size and complexity of the project. If a particular component, such as multiplication, has many different behaviours and test cases, it may be useful to divide its tests into multiple files to keep them organised and maintainable.

#### Fixtures

A **fixture** is a reusable resource that can be shared across multiple tests. It allows us to define resources once and provide them to different test functions whenever needed. fixtures are not necessarily limited to one test file.

Fixtures can be defined in different locations depending on where they need to be available:

|Location|Purpose|
|---|---|
|Test file (`test_*.py`)|Fixtures intended for tests within that file.|
|`conftest.py`|Fixtures shared across multiple test files within its directory and subdirectories.|

In `pytest`, fixtures are defined using the `@pytest.fixture` decorator. Tests can request a fixture by including its name as a function parameter.

```python
import pytest

@pytest.fixture
def numbers():
    return [1, 2, 3]

def test_length(numbers):
    assert len(numbers) == 3

def test_sum(numbers):
    assert sum(numbers) == 6

def test_max(numbers):
    assert max(numbers) == 3
```

Here, each test requests the `numbers` fixture. Pytest automatically executes the fixture and passes its returned value to the corresponding test function.

### Debugging

Debugging is the process of identifying, investigating and correcting errors or unexpected behaviour in a program. It involves examining how a program executes, analysing its state and tracing the source of a problem to determine why the program is not behaving as intended.

#### Types of errors

**Syntax Error**

A syntax error occurs when code violates Python's grammatical rules. Python detects these errors when parsing the code and reports them before the affected code can execute.

```python
if age >= 18
    print("Adult")
```

The missing colon after the condition causes a `SyntaxError`.

**Runtime Error**

A runtime error occurs while a program is executing. These errors arise when an operation cannot be completed as intended, often causing the program to raise an exception and potentially terminate.

```python
number = 10 / 0
```

This raises a `ZeroDivisionError` because division by zero is not permitted.

**Logical Error**

A logical error occurs when a program executes without raising an error but produces an incorrect or unintended result. These are often harder to identify because Python does not necessarily report that anything is wrong.

```python
math_score = 80
english_score = 70
science_score = 90

average = math_score + english_score + science_score / 3

print(average)

#output
>>>180.0
```

The intended result is `80`, but Python follows operator precedence rules and performs division before addition. Therefore, `science_score` is divided by three first, followed by the addition of the other scores.

```python
average = (math_score + english_score + science_score) / 3

print(average)

#output
>>>80
```

As demonstrated, both pieces of code execute without raising an error, but only the second produces the intended result. This illustrates how logical errors can occur even when the syntax is valid and the program executes successfully.

#### Debugging Techniques

**Print debugging**

Using `print()` to display variable values and observe program execution at particular points. This helps us inspect the program's internal state and narrow down the source of unexpected behaviour.

For example, while playing _The Farmer Was Replaced_, I encountered an issue where water was not being applied as expected. To investigate the problem, I inserted a `print()` statement inside the program's `while` loop to display the current water value.

This allowed me to check whether the water value was reaching the threshold required for the watering operation. If the threshold was being met, I could rule out the water level condition as the source of the problem and investigate other parts of the code.

**Tracebacks**

When an exception occurs, Python produces a traceback that helps us trace where the error originated. It provides information such as the sequence of function calls leading to the exception, the file and line where it occurred, the type of exception and an accompanying error message describing the problem.

This information helps us understand what went wrong and identify where to investigate or make corrections.

**Using a Debugger**

I have not yet used a debugger or explored these tools in depth. I intend to revisit and expand this section in a future edition as I gain practical experience with them.

A debugger is a tool that allows developers to inspect and control program execution.

#### Debugging Methodology

Debugging, much like troubleshooting in other fields, is fundamentally a problem-solving process. A general methodology I like to follow is:

**1. Identify the source of the problem**

- Determine under what conditions the problem occurs.
- Identify its symptoms and how they affect the program's behaviour.
- Isolate the problem to narrow down its possible source.

**2. Correct the underlying cause**

Once the problem has been identified, investigate what caused it and implement a correction that addresses the underlying issue rather than just its symptoms.

**3. Verify the correction**

Test the program again to determine whether the correction has resolved the problem. If the issue persists or introduces new problems, repeat the process until the expected behaviour is achieved.

The important thing is to fix the underlying cause of a problem rather than merely addressing its symptoms.

## Other Functionalities & Concepts

This section covers additional Python functionalities and concepts that have not yet been incorporated into my general Programming Architecture. These topics will be explored and organised further in future editions of this learning note.

### File Handling

Python provides several tools for working with files. We can read, create, modify and delete files.

This section introduces some fundamental file-handling operations, including reading file contents, processing text and working with filesystem paths.

A **path** is the location used to identify a file or directory within a filesystem.

#### Absolute Path

An absolute path specifies the complete location of a file or directory, starting from the root of the filesystem.

It does not depend on the current working directory.

Example (Linux):

```bash
/home/mustafa/Documents/notes.txt
```

- `/` represents the root directory.
- home/mustafa/Documents/ represents the directory structure.
- notes.txt is the file.

An absolute path always identifies the same location, regardless of your current working directory.

#### Relative Path

A relative path specifies the location of a file or directory in relation to the current working directory.

It does not start from the root directory. Its meaning depends on where you currently are in the filesystem.

Suppose our current working directory is:

```
/home/mustafa/Documents/
```

And we want to access:

```
/home/mustafa/Documents/notes.txt
```

We can simply use:

```
notes.txt

# or

./notes.txt
```

Special directory references:

| Symbol | Meaning                                         |
| ------ | ----------------------------------------------- |
| `.`    | Current directory                               |
| `..`   | Parent directory                                |
| `~`    | Current user's home directory (shell expansion) |
| `/`    | Root directory                                  |

Concrete Examples:

```
# Access notes.txt in the current directory.
./notes.txt

# Access notes.txt in the parent directory (/home/mustafa/).
../notes.txt

# Move up two directory levels and access notes.txt (/home/).
../../notes.txt
```

#### `pathlib`

Python provides the `pathlib` module as part of its standard library for working with file system paths and accessing files.

```
from pathlib import Path

path = Path("pi_digits.txt")
```

The `Path` class allows us to work with both relative and absolute paths.

#### Read File

The `read_text()` method reads the contents of a file and returns them as a string.

```python
from pathlib import Path

path = Path('pi_digits.txt')
contents = path.read_text()
contents = contents.rstrip()
print(contents)
```

The preceding code prints the file content to the shell.

#### File Initiation and Overwriting

In the `write_text()` method allows us to write a string to a file. The method takes a string as an argument and writes its contents to the file.

```python
from pathlib import Path

path = Path('message.txt')
path.write_text('Hello, world!')
```

This performs the following operations:

1. If `message.txt` does not exist, Python creates it.
2. If the file already exists, its existing contents are overwritten.
3. The supplied string is written to the file.
4. The file is automatically closed once the operation is complete.

`write_text()` expects a **string**, so you cannot pass a list, tuple, set or dictionary directly.

#### Replace File Substrings

The `replace()` method replaces occurrences of a specified substring with another substring and returns a new string.

It takes two positional arguments:

1. `old`: The substring to replace.
2. `new`: The replacement substring.

```python
message = "I really like dogs."

message = message.replace("dogs", "cats")

print(message)
>>> I really like cats.
```

We can also use `replace()` to modify the contents of a text file. After reading the file, we replace the specified substring and write the modified contents back into the file using `write_text()`.

```python
from pathlib import Path

path = Path("ch10_learning_python.txt")

contents = path.read_text()

modified_contents = contents.replace("Python", "Programming")

path.write_text(modified_contents)
```

#### Storing and Retrieving Data with JSON

JSON stands for **JavaScript Object Notation**. It is a text-based format used to store and exchange structured data.

Python provides a built-in module called `json` that allows us to convert Python objects into JSON data and convert JSON data back into Python objects.

This is particularly useful when we want a program to remember information between executions.

For example, imagine a program that asks a user for their name. Without saving that information, the program loses it when it closes. By storing the name in a JSON file, the program can retrieve it the next time it runs.

Not all Python data types are supported by the JSON format. The following table shows the supported JSON data types and their Python equivalents:

| JSON data type | Python equivalent |
| -------------- | ----------------- |
| String         | `str`             |
| Number         | `int`, `float`    |
| Boolean        | `bool`            |
| Null           | `None`            |
| Array          | `list`            |
| Object         | `dict`            |
#### Storing information in a JSON file

First, import Python's built-in `json` module, then we use `json.dump()` to convert Python data into JSON format and write it to a file.

```python
import json

numbers = [1, 2, 3, 4, 5]

path = "numbers.json"

with open(path, "w", encoding="utf-8") as file:
    json.dump(numbers, file)
    
```

- `open(path, "w")` opens the file in write mode (overwrites existing file contents. If the file does not exist, Python creates it).
- `with` manages the file, automatically closing it when the block finishes.
- `json.dump(numbers, file)` converts the Python list into JSON format and writes it to the file.

The resulting `numbers.json` file contains:

```python
[1, 2, 3, 4, 5]
```

#### Loading information from a JSON file

We use `json.load()` to read JSON data from a file and convert it back into a Python object.

```python
import json

path = "numbers.json"

with open(path, encoding="utf-8") as file:
    numbers = json.load(file)

print(numbers)
```

Output:

```
[1, 2, 3, 4, 5]
```

Python has reconstructed the original list.


### Exceptions

An exception is an event that occurs during program execution when Python encounters an error or an unexpected condition that interrupts the normal flow of the program.

Exception handling allows us to detect and respond to these exceptions by executing predefined instructions, rather than allowing the program to terminate unexpectedly.

```python
print(10 / 0)
print("Hello")
```

The following code raises a `ZeroDivisionError` because division by zero is not allowed and the program will terminate execution before the second line.

#### `try` and `except` Blocks

Python provides `try` and `except` to handle exceptions.

- `try`: Contains code that might raise an exception.
- `except`: Contains code that executes if a matching exception occurs.

```python
try:
    print(10 / 0)
    
except ZeroDivisionError:
    print("Division by zero is not allowed.")

print("Hello")

#Output
>>>Division by zero is not allowed.
>>>Hello
```

Here, instead of terminating the program when the `ZeroDivisionError` occurs, Python executes the instructions inside the matching `except` block. Once the exception has been handled, program execution continues with the remaining code.

#### `else` and `finally` Blocks

The `else` block executes only when the `try` block completes without raising an exception.

The `finally` block executes regardless of whether an exception occurred.

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except ValueError:
    print("Invalid integer.")

except ZeroDivisionError:
    print("Cannot divide by zero.")

else:
    print(f"Result: {result}")

finally:
    print("Operation finished.") 
```

#### Handling Multiple Exceptions

A single `try` block can have multiple `except` blocks, allowing us to handle different exception types separately.

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except ValueError:
    print("You must enter a valid integer.")

except ZeroDivisionError:
    print("You cannot divide by zero.")
```

Each `except` block handles a specific exception type. This allows us to provide different responses depending on which exception occurs.

#### Handling Multiple Exception Types Together

We can also handle multiple exception types using a tuple:

```python
try:
    result = 100 / int(input("Enter a number: "))

except (ValueError, ZeroDivisionError):
    print("Invalid input or division by zero.")
```

Both exception types are handled by the same `except` block.

It's better to use this format when multiple exception types require the same handling logic, reducing code repetition.

#### Catching General Exceptions

Python also allows us to catch general exceptions using `Exception`:

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except Exception:
    print("Something went wrong.")
```

Here, `except Exception` catches exceptions derived from the `Exception` class, including `ValueError` and `ZeroDivisionError`, without requiring us to specify each type individually.

Catching general exceptions can make debugging more difficult because it can hide the specific cause of an error. Therefore, it is generally preferable to catch specific exception types when possible.

#### Concrete Example: Handling Missing JSON Files

When retrieving information, the file might not exist yet. We can use exception handling to detect this and create the file when necessary.

```python
import json
from pathlib import Path

path = Path("username.json")

try:
    contents = path.read_text(encoding="utf-8")
    username = json.loads(contents)

except FileNotFoundError:
    username = input("What is your name? ")

    contents = json.dumps(username)
    path.write_text(contents, encoding="utf-8")

    print(f"We'll remember you when you come back, {username}!")

else:
    print(f"Welcome back, {username}!")

finally: 
	print("Program execution finished.")

```

**Serialisation** is the process of converting a Python object into a format that can be stored or transmitted, such as JSON.

**Deserialisation** is the process of converting stored data, such as JSON, back into a Python object.

1. Python attempts to read the JSON file using `read_text()`.
2. If the file exists, its contents are read as a string.
3. `json.loads()` deserialises the JSON string into a Python object, which is assigned to `username`.
4. If the file does not exist, a `FileNotFoundError` is raised.
5. The `except` block asks for the user's name using `input()`.
6. `json.dumps()` serialises the username into a JSON-formatted string, which is then written to a new file using `write_text()`.
7. The `else` block executes only when the file is successfully read and its JSON contents are successfully deserialised.
8. The `finally` block executes regardless of whether an exception occurred.

The `input()` function takes user input and returns it as a string, which can then be assigned to a variable. In this example, the returned string is assigned to `username`.

#### Intentionally Raising Exceptions

The `raise` keyword allows us to deliberately trigger an exception. This is useful when we want to enforce conditions or reject invalid data.

```python
age = -5

if age < 0:
    raise ValueError("Age cannot be negative.")
    
#Output
>>>ValueError: Age cannot be negative.
```

Here, we manually raise a `ValueError` because a negative age is invalid. Although the code is syntactically valid and can execute, the age value is logically invalid. By raising an exception, we prevent the program from continuing with invalid data.

## Automation Through Programming

At its core, automation involves using technology to execute tasks and processes with minimal manual intervention. 

Automation can target different aspects of software and computing environments. The following are some fundamental categories.

### File Automation

File automation involves using programming to automate operations performed on files, such as renaming, moving, copying and organising them.

For example, renaming eight files manually might be relatively straightforward. However, when dealing with 200 files, performing the same operation individually becomes tedious and time-consuming.

Instead, we can write a Python script to automate the renaming process, applying a consistent naming convention to all the files.

```python
from pathlib import Path

directory = Path("files")

for file in directory.iterdir():
    if file.is_file():
        words = file.stem.split()

        new_name = words[0].lower() + "".join(
            word.capitalize() for word in words[1:]
        )

        new_file = new_name + file.suffix
        file.rename(new_file)
```

We create a loop that iterates over the contents of the target directory (`files`) using the `iterdir()` method.

For each item, we use `is_file()` to determine whether it is a file. If the condition evaluates to `True`, we proceed with the renaming process. Directories are skipped because we don't want the operation to affect them.

For each file, we access its `stem` property, which returns the filename without its final suffix (extension). We then apply the `split()` method to separate the filename into a list of words.

Next, we apply our naming convention:

- We target the first word using index `0` and convert it to lowercase.
- We retrieve the remaining words using slicing (`words[1:]`) and capitalise each one.
- We use `join()` with an empty string as the separator to combine the remaining words without spaces.

Finally, we append the original file suffix to preserve its extension, producing the new filename. We then use `rename()` to perform the actual renaming operation.

### Data Automation

Data automation involves using programming to perform operations on data, such as validating, analysing, extracting and transforming information.

For example, we could write a Python script that extracts the text from an article, counts the number of words and calculates its estimated reading time based on an average reading speed per minute.

This allows us to process information and derive useful results automatically, without having to perform each operation manually.

```python
from pathlib import Path

file = Path("article.txt")

text = file.read_text(encoding="utf-8")

words = text.split()
word_count = len(words)

reading_speed = 200
reading_time = word_count / reading_speed

print(f"Word count: {word_count}")
print(f"Estimated reading time: {reading_time} minutes")
```

First, we read the contents of the target file using `read_text()`, which returns the file's contents as a string.

We then use `split()` to separate the string into individual words, producing a list.

Next, we use the `len()` function to count the number of items in the list and assign the result to `word_count`.

We define an average reading speed in words per minute (`reading_speed`).

We divide the word count by the reading speed to calculate the estimated reading time in minutes (`reading_time`).

Finally, we use `print()` and formatted strings to display the word count and estimated reading time.

### System Automation


System automation involves using programming to automate tasks related to system management, configuration, maintenance and process management.

For example, we can automate system backups, schedule shutdowns and restarts, monitor running processes, or modify system settings under specific conditions.

Python provides modules that allow us to interact with the underlying operating system and its resources. One particularly useful module is `subprocess`, which enables us to launch and interact with external programs and system utilities directly through Python.

This allows us to combine Python's programming capabilities with existing system tools, creating automated workflows that can perform and manage tasks within the computing environment.

I have already explored system automation in greater detail through a practical backup automation project, which is documented in a separate write-up. Therefore, I won't be covering the implementation details here.

### The General Process of Programming Automation

As we've seen, when approaching an automation task, we first identify what we want to automate and what we want to achieve.

The general process can be divided into four stages:

1. **Identify the task:** Determine what needs to be automated and the intended outcome.
2. **Define the instructions:** Establish the operations, conditions and execution order required.
3. **Implement the automation:** Translate these instructions into executable code.
4. **Evaluate the results:** Check whether the automation performed as intended and make adjustments if necessary.

# Conclusion


