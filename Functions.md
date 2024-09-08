# Functions
## Built-in Functions
[Python Built-in functions resource](https://docs.python.org/3/library/functions.html)

### Print Function
`print ("The text to be printed")`

> A string's beginning and end are identified with double quotations!

**Dealing with single and double quotes in printing strings:**
```
print("A 'single quote' inside a double quote")
print('A "double quote" inside a single quote')
print("Alternatively you can just \"escape\" the quote")
```

### Input Function
`input( "A prompt from the user")`

> Nested functionality of input functionality: if we have a line of code as `print("Hello " + input("What is your name?"))`, it will ask the user about their name first and print their names afterward, then there's no need to define the input first and assign it to a variable and put the variable here!


### Length Calculation of a string
The `len()` function outputs the number of string characters.

```
numOfLetters = len("Angela")
print(numOfLetters)
```
### Type() Function

Python type() is a built-in function used to return the type of data stored in the objects or variables in the program. For example, if a variable contains a value of 45.5 then the type of that variable is float.

### Str() Function

str() is a built-in function in the Python programming language that is used to convert the specified value into a string datatype.

### Float() Function

Float is a function or reusable code in the Python programming language that converts values into floating point numbers.

### Round function

The round() function returns a floating point number that is a rounded version of the specified number, with the specified number of decimals.

The default number of decimals is 0, meaning that the function will return the nearest integer.

Syntax: `round(number, digits)`

### Random Function

Documentation: [Python_randomisation_documentation](https://docs.python.org/3/library/random.html)

1. The first step is to import the module => `import random`
2. Then according to the type of number we want to generate, one of the functions in the documentation can be used. => `random.randint(0,1)`<br/>
**`random.random()` generates a random number which 0.0 <= X < 1**

## User-defined-functions (UDF)
**1. Defining the Function**
* Using the keyword "def" to define the function
* The parenthesis after the function name initiates the inputs of a function.
* Don't forget to use ":" after the function!
* The function content has to be indented accordingly, this is how we can differentiate the content of a function from other lines of code.

**2. Calling the function**
* specify the name of the function and its inputs.
```
def my_function():
    #Do this
    #Then do this
    #Finally do this

my_function()
```
### Functions with Inputs
```
def my_function(*parameter1*, *parameter2*):
    #Do this
    #Then do this with *parameters*
    #Finally do this

my_function(*argument1, argument 2*)
```
**Arguments are positional, meaning their order is important and compatible with the function's parameters. **
> **Keyword arguments**<br/>
Using keyword arguments, we can have a less error-prone code, although it might be longer.<br/>
```
def my_function(p1,p2):
    print(f"p1 is {p1} and p2 is {p2}")

my_function(p1=2, p2=3)
``` 