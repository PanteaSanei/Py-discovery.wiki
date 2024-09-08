Welcome to the Py-discovery wiki!
# Basic Foundations

## Python Features

### 1. F-Strings

Python offers a powerful feature called f-strings (formatted string literals) to simplify string formatting and interpolation.

To create an f-string, prefix the string with the letter “ f ”. The string itself can be formatted as much as you would with [str.format()]. F-strings provide a concise and convenient way to embed Python expressions inside string literals for formatting.

```
name = 'Pantea'
age = 24
print(f"Hello, My name is {name} and I'm {age} years old.")
```

### 2. Add New Line

Pringting a string in multiple lines is possible using \n.

`print ("Hello world!\nHello world!")`

### 3. String Concatenation

Concatenating the strings is possible by using + between different strings.

`print("Hello" + " " + "Pantea")`

> Python is indent-sensitive and codes must be written at the beginning of each line. 

> Since Python is interpreted before running the best practice is to start debugging from the first line, because the other bugs are not shown unless the lines before are faultless.

### 4. Comment

Use a # at the beginning of each line, and turn it into a comment.

## Defining Variables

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

## Data types
### 1. String

Strings are a block of letters beginning and ending with a ", and it has the ability of being bisected and we can retrieve an individual letter just by mentioning the [0] number of the letter inside the string array.

### 2. Integers

In Python, integers are zero, positive, or negative whole numbers without a fractional part and having unlimited precision, e.g. 0, 100, -10.

> We can use underscores(_) as a comma(,) between three decimals. For 100,000,000 in Python, it could be written as 100_000_000 and the language interpreter these underscores as commas.

### 3. Float numbers

Floating point numbers are decimal values or fractional numbers like 133.5, 2897.11, and 3571.213, whereas real numbers like 56, 2, and 33 are called integers.

### 4. Boolean

Booleans represent one of two values: True or False

## Import

### Import python modules
`import module_name`
### Import an external module 
`from source_module import module_name`
# Mathematical operations

* "+" | Addition | x + y 

* "-" | Subtraction | x - y 

* "*" | Multiplication | x * y 

* / | Division | x / y 

* % | Modulus | x % y (the remainder after a division)

* ** | Exponentiation | x ** y 

* // | Floor division | x // y

## Comparison operators

* '>' | Greater than

* < | Less than

* '>=' | Greater than or equal to

* <= | Less than or equal to

* == | Equal to

* != | Not equal to

## in and not in Operators
Python’s in and not in operators allow you to quickly determine if a given value is or isn’t part of a collection of values. This type of check is common in programming, and it’s generally known as a membership test in Python. Therefore, these operators are known as membership operators.
| Operator | Description                                                                 | Syntax                    |
|----------|-----------------------------------------------------------------------------|----------------------------|
| `in`     | Returns `True` if the target value *is* present in a collection of values. Otherwise, it returns `False`.  | `value in collection`       |
| `not in` | Returns `True` if the target value is *not* present in a given collection of values. Otherwise, it returns `False`. | `value not in collection`   |

[python-in-operator-reference](https://realpython.com/python-in-operator/)
## Conditional Statements

### if/ else

```
if condition:
  do this
else:
  do this
```

> important: don't forget to write the else statement without any indentation, because Python is sensitive to indentations, and if the "else" statement is also indented as the previous if statement commands. It doesn't get recognized and we will get an indentation error.

### Nested if/ else statement

```
if condition:
  if another condition:
    do this
  else:
    do this
else:
  do this
```

### if/ elif/ else

```
if condition1:
  do A
elif condition2:
  do B
else:
  do this
```

### Multiple if

```
if condition1:
  do A
if condition2:
  do B
if condition3:
  do C
```

> The difference between multiple if and elif statements is that, in multiple if, several conditions are checked, but in elif, just one of the conditions will be true. The indentation plays a very critical role here.

Example:

![image](https://github.com/PanteaSanei/Py-discovery/assets/89452040/b3050e59-28dc-4695-a60d-459b91728363)
```
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))
bill = 0

if height >= 120:
  print("You can ride the rollercoaster!")
  age = int(input("What is your age? "))
  if age < 12:
    bill = 5
    print("Child tickets are $5.")
  elif age <= 18:
    bill = 7
    print("Youth tickets are $7.")
  else:
    bill = 12
    print("Adult tickets are $12.")
  
  wants_photo = input("Do you want a photo taken? Y or N. ")
  if wants_photo == "Y":
    bill += 3
  
  print(f"Your final bill is ${bill}")

else:
  print("Sorry, you have to grow taller before you can ride.")
```

## Lists
[Google for education> Python Lists](https://developers.google.com/edu/python/lists#for-and-in)

A list is just a set of square brackets with many items stored inside and those items can be any data type, even mixed data types.<br/>
**random.choice(takes the list variable as input) is useful to generate one item of a list randomly.**<br/>
### Index error
When an index is requested to be shown from a list beyond its length, the index error happens.<br/>
the most common example:<br/>
```
List= [item1,item2,item3]
list_len= len(list)
print(list[list_len] - 1) 
```
The error has been solved using -1 because the index starts from 0 while the length is counted from 1.<br/>
**Negative index offset: in a list the last item index would be also -1 then to trace it from the end we have to count from -1!**
### Nested Lists
An interesting possibility of python is that we can combine two or more lists once again in another list.<br/>
```
fruits=['apple','banana']
vegetables=['spinach','celery']
dozen=[fruits,vegetables]

#output: [['apple','banana'],['spinach','celery']]
```
## Loops
### For Loop
``` 
student_scores = [150,142,185,186,59,47]
max_score = 0
for score in student_scores:
  if score > max_score:
    max_score = score
print(max_score)
```
**Range() function with For loop**
```
for number in range(1,10):
    print(number)
#output: 1,2,3,4,5,6,7,8,9
```
```
for number in range (1,11,3):
    print(number)
#output: 1,4,7,10
```
### While Loop
```
While something_is_true:
    #Do Something repeatedly
```
`While not something_is_true:`<br/>
by adding this not, while is being reversed and it means while the condition is not true!<br/>
Be careful not to turn a while loop to an infinite loop, if the condition never changes its boolean state(T/F), it will be performed infinite times.<br/>

