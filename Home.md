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

## 10. Random Function

Documentation: [Python_randomisation_documentation](https://docs.python.org/3/library/random.html)

1. The first step is to import the module => `import random`
2. Then according to the type of number we want to generate, one of the functions in the documentation can be used. => `random.randint(0,1)`<br/>
**`random.random()` generates a random number which 0.0 <= X < 1**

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

* % | Modulus | x % y (the remainder after a division)

* ** | Exponentiation | x ** y 

* // | Floor division | x // y

# Comparison operators

* '>' | Greater than

* < | Less than

* '>=' | Greater than or equal to

* <= | Less than or equal to

* == | Equal to

* != | Not equal to

# Conditional Statements

## if/ else

```
if condition:
  do this
else:
  do this
```

> important: don't forget to write the else statement without any indentation, because Python is sensitive to indentations, and if the "else" statement is also indented as the previous if statement commands. It doesn't get recognized and we will get an indentation error.

## Nested if/ else statement

```
if condition:
  if another condition:
    do this
  else:
    do this
else:
  do this
```

## if/ elif/ else

```
if condition1:
  do A
elif condition2:
  do B
else:
  do this
```

## Multiple if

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

# Lists

A list is just a set of square brackets with many items stored inside and those items can be any data type, even mixed data types.<br/>
**random.choice(takes the list variable as input) is useful to generate one item of a list randomly.**<br/>
## Index error
When an index is requested to be shown from a list beyond its length, the index error happens.<br/>
the most common example:<br/>
```
List= [item1,item2,item3]
list_len= len(list)
print(list[list_len] - 1) 
```
The error has been solved using -1 because the index starts from 0 while the length is counted from 1.<br/>
**Negative index offset: in a list the last item index would be also -1 then to trace it from the end we have to count from -1!**
## Nested Lists
An interesting possibility of python is that we can combine two or more lists once again in another list.<br/>
```
fruits=['apple','banana']
vegetables=['spinach','celery']
dozen=[fruits,vegetables]

#output: [['apple','banana'],['spinach','celery']]
```
# Loops
## For Loop
``` 
student_scores = [150,142,185,186,59,47]
max_score = 0
for score in student_scores:
  if score > max_score:
    max_score = score
print(max_score)
```
### Range() function with For loop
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
# Python Features

## 1. F-Strings

Python offers a powerful feature called f-strings (formatted string literals) to simplify string formatting and interpolation.

To create an f-string, prefix the string with the letter “ f ”. The string itself can be formatted as much as you would with [str.format()]. F-strings provide a concise and convenient way to embed Python expressions inside string literals for formatting.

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

**Exercise 4** - BMI elif

```
height = float(input())  # in meters e.g., 1.55
weight = int(input())  # in kilograms e.g., 72
# Your code below this line 👇
bmi = weight / (height * height)
if bmi < 18.5:
  print(f"Your BMI is {bmi}, you are underweight.")
elif bmi < 25:
  print(f"Your BMI is {bmi}, you have a normal weight.")
elif bmi < 30:
  print(f"Your BMI is {bmi}, you are slightly overweight.")
elif bmi < 35:
  print(f"Your BMI is {bmi}, you are obese.")
else:
  print(f"Your BMI is {bmi}, you are clinically obese.")
```

**Exersice 5** - Leap year

Task: 
Write a program that works out whether if a given year is a leap year. A normal year has 365 days, leap years have 366, with an extra day in February. The reason why we have leap years is really fascinating, [this video](https://www.youtube.com/watch?v=xX96xng7sAE) does it more justice.

This is how you work out whether if a particular year is a leap year.

on every year that is divisible by 4 with no remainder

except every year that is evenly divisible by 100 with no remainder

unless the year is also divisible by 400 with no remainder

e.g. The year 2000:

2000 ÷ 4 = 500 (Leap)

2000 ÷ 100 = 20 (Not Leap)

2000 ÷ 400 = 5 (Leap!)

answer:
```
# Which year do you want to check?
year = int(input())
# 🚨 Don't change the code above 👆

# Write your code below this line 👇
leap="leap year"
if year%4==0:
  if year%100==0:
    print("Not leap year")
  else:
    print("Leap year")
elif year%400==0:
  print("Leap year")
else:
  print("Not leap year")
```

**Exersice 6** - Pizza order practice

Task:

Congratulations, you've got a job at Python Pizza! Your first job is to build an automatic pizza order program.

Based on a user's order, work out their final bill.

Small pizza (S): $15

Medium pizza (M): $20

Large pizza (L): $25

Add pepperoni for small pizza (Y or N): +$2

Add pepperoni for medium or large pizza (Y or N): +$3

Add extra cheese for any size pizza (Y or N): +$1

Example Input

L

Y

N

Example Output

Thank you for choosing Python Pizza Deliveries!

Your final bill is: $28.

Answer:
```
print("Thank you for choosing Python Pizza Deliveries!")
size = input()  # What size pizza do you want? "S", "M", or "L"
add_pepperoni = input()  # Do you want pepperoni? "Y" or "N"
extra_cheese = input()  # Do you want extra cheese? "Y" or "N"

# Your code below this line 👇
bill = 0
if size == "S":
  bill += 15
elif size == "M":
  bill += 20
else:
  bill += 25

if add_pepperoni == "Y":
  if size == "S":
    bill += 2
  else:
    bill += 3

if extra_cheese == "Y":
  bill += 1

print(f"Your final bill is: ${bill}.")
```

**Exercise 07** - Rock Paper Scisssors

```
import random

user_choice = int(input("What do you choose? Type 0 for Rock, 1 for Paper and 2 for Scissors!"))
computer_choice = random.randint(0,2)
print(f"Computer chose {computer_choice}")

if user_choice >= 3 and user_choice < 0:
  print("You typed an invalid number. you lose!")
elif user_choice == 0 and computer_choice == 2:
  print("You won!")
elif computer_choice == 0 and user_choice == 2:
  print("You lose!")
elif computer_choice > user_choice:
  print("You lose")
elif user_choice > computer_choice:
  print("You won!")
elif computer_choice == user_choice:
  print("It's a draw!")
```

**Exercise 08** - Random Password Generator
```
import random
letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '#', '$', '%', '&', '(', ')', '*', '+']
print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n")) 
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))
#Eazy Level
# password = ""

# for char in range(1, nr_letters + 1):
#   password += random.choice(letters)

# for char in range(1, nr_symbols + 1):
#   password += random.choice(symbols)

# for char in range(1, nr_numbers + 1):
#   password += random.choice(numbers)

# print(password)

#Hard Level
password_list = []

for char in range(1, nr_letters+1):
  password_list.append(random.choice(letters))

for char in range(1, nr_symbols + 1):
  password_list += random.choice(symbols)

for char in range(1, nr_numbers + 1):
  password_list += random.choice(numbers)

print(password_list)
random.shuffle(password_list)
print(password_list)

password=""
for char in password_list:
  password += char

print(f"Your password is: {password}")
```