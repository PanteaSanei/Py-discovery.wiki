# Examples

**Udemy Course**
> **Exercises on Auditorium [HERE!](https://app.auditorium.ai/courses/eelyNMYJKXeNJAbjssSEQz0m88XvnhX6)**

### **Exercise 1**  - Band name generator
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

### **Exercise 2** - BMI calculator
![image](https://github.com/PanteaSanei/Py-discovery/assets/89452040/aaa55f3f-6c8d-44d8-8192-b7269677b7fe)

### **Exercise 3** - Tip Calculator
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

### **Exercise 4** - BMI elif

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

### **Exersice 5** - Leap year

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

### **Exersice 6** - Pizza order practice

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

### **Exercise 07** - Rock Paper Scisssors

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

### **Exercise 08** - Random Password Generator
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
### **Exercise 09** - Reeborg's world Hurdles race
Reference: [Here.](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Hurdle%201&url=worlds%2Ftutorial_en%2Fhurdle1.json)

```
def turn_right():
    turn_left()
    turn_left()
    turn_left()
    
def jump():
    turn_left()
    move()
    turn_right()
    move()
    turn_right()
    move()
    turn_left()

move()
for i in range(1,7):
    jump()
    if i<6:
        move()
```
![image](https://github.com/user-attachments/assets/bd428edf-e063-4018-a076-a6d2a6e53c4c)

### **Exercise 10** - Reeborg's world Hurdles race II
```
def turn_right():
    turn_left()
    turn_left()
    turn_left()
    
def jump():
    turn_left()
    move()
    turn_right()
    move()
    turn_right()
    move()
    turn_left()

while not at_goal():
    if front_is_clear():
        move()
    else:
        jump()
```
![image](https://github.com/user-attachments/assets/89a3783e-9242-4f54-8a2b-99cafc7a26c8)

### **Exercise 10** - Reeborg's world Hurdles race IV
```
def turn_right():
    turn_left()
    turn_left()
    turn_left()
    
def jump():
    turn_left()
    while wall_on_right():
        move()
    turn_right()
    move()
    turn_right()
    while front_is_clear():
        move()
    turn_left()

while not at_goal():
    if wall_in_front():
        jump()
    else:
        move()
```
![image](https://github.com/user-attachments/assets/2256ff36-e69c-4e2b-8407-dd92235b4437)

### **Exercise 10** - Reeborg's world maze
**My Solution**
```
def turn_right():
    turn_left()
    turn_left()
    turn_left()
        

while not at_goal():
    if wall_on_right():
        if wall_in_front():
            turn_left()
        else:
            move()
    elif front_is_clear():
        while not wall_on_right():
            if wall_in_front():
                turn_right()
                move()
            else:
                move()
    else:
        turn_right()
        move()
```
**Lecture Solution**
```
def turn_right():
    turn_left()
    turn_left()
    turn_left()

while front_is_clear():
    move()
turn_left()

while not at_goal():
    if right_is_clear():
        turn_right()
        move()
    elif front_is_clear():
        move()
    else:
        turn_left()
```
### **Exercise 11** - Hangman Game
```
HANGMANPICS = ['''
  +---+
      |
      |
      |
      |
      |
=========''','''
  +---+
  |   |
      |
      |
      |
      |
=========''', '''
  +---+
  |   |
  O   |
      |
      |
      |
=========''', '''
  +---+
  |   |
  O   |
  |   |
      |
      |
=========''', '''
  +---+
  |   |
  O   |
 /|   |
      |
      |
=========''', '''
  +---+
  |   |
  O   |
 /|\  |
      |
      |
=========''', '''
  +---+
  |   |
  O   |
 /|\  |
 /    |
      |
=========''', '''
  +---+
  |   |
  O   |
 /|\  |
 / \  |
      |
=========''']
import random
word_list = ['yoohoo', 'vibe', 'first']
guess_count = 0

chosen_word = random.choice(word_list)
print(chosen_word)

place_holder=""
for position in range(len(chosen_word)):
  place_holder += "-"
print(place_holder)

correct_letters = []
game_over = False

while not game_over:
  guess = input("Guess a letter: ").lower()
  display = ""
  
  for letter in chosen_word:
    if letter == guess:
      display += letter
      correct_letters.append(guess)
    elif letter in correct_letters:
      display += letter
    else:
      display += "-"

  print(display)
  

  if guess not in chosen_word:
    guess_count += (+1)
    if guess_count == 6:
      game_over = True
      print("You lose!")
    

  if "-" not in display:
    game_over = True
    print("You won!")

  print(HANGMANPICS[guess_count])  
```