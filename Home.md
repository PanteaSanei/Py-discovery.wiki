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

## Data types
### 1. String

Strings are a block of letters beginning and ending with a ", and it has the ability of being bisected and we can retrieve an individual letter just by mentioning the [0] number of the letter inside the string array.

## 2. Integers

In Python we can use underscores(_) as a comma(,) between three decimals. For 100,000,000 in Python, it could be written as 100_000_000 and the language interpreter these underscores as commas.

## 3. Float numbers



# Udemy Course
## Exercises on Auditorium [HERE!](https://app.auditorium.ai/courses/eelyNMYJKXeNJAbjssSEQz0m88XvnhX6)
**Exercise 1**
```
#1. Create a greeting for your program.
print("Welcome to the Band Name Generator")
#2. Ask the user for the city that they grew up in.
city = input("What's the name of the city you grew up in?\n")
#3. Ask the user for the name of a pet.
pet = input("What's your pet's name?\n")
#4. Combine the name of their city and pet and show them their band name.
print("Your band name could be " + city + " " + pet)
#5. Make sure the input cursor shows on a new line: \n
```
