# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):   # overriding method
        print("shark")

# Creating objects
obj_goldfish = Fish()
obj_hammerhead = Shark()

# Using loop
for animal in (obj_goldfish, obj_hammerhead):
    animal.type()
## OUTPUT
<img width="626" height="355" alt="WhatsApp Image 2026-12-22 at 2 23 21 PM" src="https://github.com/user-attachments/assets/4a209d68-b704-4a26-994b-668d3866a0f1" />

## RESULT
Thus, the program successfully demonstrates method overriding, where the child class Shark overrides the type() method of the parent class Fish.
