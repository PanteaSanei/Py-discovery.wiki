Welcome to the Py-discovery wiki!
# Syntax list
## 1. Print Function
`print ("The text to be printed")`

> A string's beginning and end are identified with double quotations!

**Dealing with single and double quotes in printing strings:**

```
print("A 'single quote' inside a double quote")
print('A "double quote" inside a single quote')
print("Alternatively you can just \"escape\" the quote")
```

**Add new line**

Pringting a string in multiple lines is possible using \n.

`print ("Hello world!\nHello world!")`

**String Concatenation**

Concatenating the strings is possible by using + between different strings.

`print("Hello" + " " + "Pantea")`

> Python is indent-sensitive and codes must be written at the beginning of each line. 

> Since Python is interpreted before running the best practice is to start debugging from the first line, because the other bugs are not shown unless the lines before are faultless.

## 2. Input Function

`input( "A prompt from the user")`

> Nested functionality of input functionality: if we have a line of code as `print("Hello " + input("What is your name?"))`, it will ask the user about their name first and print their names afterward, then there's no need to define the input first and assign it to a variable and put the variable here!

## 3. Comment

Use a # at the beginning of each line, and turn it into a comment.

## 4. Length Calculation of a string

The `len()` function outputs the number of string characters.

```
numOfLetters = len("Angela")
print(numOfLetters)
```

## 5. Variables

Variables create an availability of reference to a specific value. It's like assigning numbers in a phonebook to different names, to know them later on and can refer to them.

**Switching values of two variables:**
```
# There are two variables, a and b
a = input()
b = input()
# Create a third variable to help switch the values
c = a
a = b
b = c
print("a: " + a)
print("b: " + b)
```

> Naming of the variable

the name of the variable has to be one single unit.

it's better to be meaningful.

Numbers can't be at the beginning of a word.

## 6. Type() Function

Python type() is a built-in function used to return the type of data stored in the objects or variables in the program. For example, if a variable contains a value of 45.5 then the type of that variable is float.

## 7. Str() Function

str() is a built-in function in the Python programming language that is used to convert the specified value into a string datatype.

## 8. Float() Function

Float is a function or reusable code in the Python programming language that converts values into floating point numbers.

## 9. Round function

The round() function returns a floating point number that is a rounded version of the specified number, with the specified number of decimals.

The default number of decimals is 0, meaning that the function will return the nearest integer.

Syntax: `round(number, digits)`

# Data types
## 1. String

Strings are a block of letters beginning and ending with a ", and it has the ability of being bisected and we can retrieve an individual letter just by mentioning the [0] number of the letter inside the string array.

## 2. Integers

In Python, integers are zero, positive, or negative whole numbers without a fractional part and having unlimited precision, e.g. 0, 100, -10.

> We can use underscores(_) as a comma(,) between three decimals. For 100,000,000 in Python, it could be written as 100_000_000 and the language interpreter these underscores as commas.

## 3. Float numbers

Floating point numbers are decimal values or fractional numbers like 133.5, 2897.11, and 3571.213, whereas real numbers like 56, 2, and 33 are called integers.

## 4. Boolean

Booleans represent one of two values: True or False

# Mathematical operations

* "+" | Addition | x + y 

* "-" | Subtraction | x - y 

* "*" | Multiplication | x * y 

* / | Division | x / y 

* % | Modulus | x % y 

* ** | Exponentiation | x ** y 

* // | Floor division | x // y

# Python Features

## 1. F-Strings

Python offers a powerful feature called f-strings (formatted string literals) to simplify string formatting and interpolation.

To create an f-string, prefix the string with the letter “ f ”. The string itself can be formatted in much the same way that you would with [str.format()]. F-strings provide a concise and convenient way to embed Python expressions inside string literals for formatting.

```
name = 'Pantea'
age = 24
print(f"Hello, My name is {name} and I'm {age} years old.")
```


# Udemy Course
## Exercises on Auditorium [HERE!](https://app.auditorium.ai/courses/eelyNMYJKXeNJAbjssSEQz0m88XvnhX6)
**Exercise 1**  - Band name generator
```
#1. Create a greeting for your program.
print("Welcome to the Band Name Generator")
#2. Ask the user about the city where they grew up.
city = input("What's the name of the city you grew up in?\n")
#3. Ask the user for the name of a pet.
pet = input("What's your pet's name?\n")
#4. Combine the name of their city and pet and show them their band name.
print("Your band name could be " + city + " " + pet)
#5. Make sure the input cursor shows on a new line: \n
```

**Exercise 2** - BMI calculator
![image](https://github.com/PanteaSanei/Py-discovery/assets/89452040/aaa55f3f-6c8d-44d8-8192-b7269677b7fe)

**Exercise 3** - Tip Calculator
```
#If the bill was $150.00, split between 5 people, with 12% tip. 

#Each person should pay (150.00 / 5) * 1.12 = 33.6
#Format the result to 2 decimal places = 33.60

#Tip: There are 2 ways to round a number. You might have to do some Googling to solve this.💪

#Write your code below this line 👇

print("Welcome to the tip calculator.")
total_bill = input("What was the total bill?")
tip_percentage = input("What percentage tip would you like to give? 10, 12, or 15?")
people_split = input("How many people to split the bill?")
total_bill_float = float(total_bill)
tip_percentage_float = float(tip_percentage)
people_split_float = float(people_split)
tip_percentage_float_final = tip_percentage_float / 100
tip_percentage_float_final_final = tip_percentage_float_final + 1
total_bill_float_final = total_bill_float * tip_percentage_float_final_final
total_bill_float_final_final = total_bill_float_final / people_split_float
total_bill_float_final_final_rounded = round(total_bill_float_final_final, 2)
print(f"Each person should pay: ${total_bill_float_final_final_rounded}")
```
