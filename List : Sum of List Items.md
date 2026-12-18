# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the that accepts N and to create a list with odd numbers from 25 to N, and print the sum of all elements in the list.

## 🧠 Algorithm
1. Start the program.
2. Define a function `createlist(n)` that takes an integer `n` as input.
3. Generate a list `lst` of odd numbers starting from `25` up to `n - 1` using `range(25, n, 2)`.
4. Print the generated list `lst`.
5. Calculate the sum of all elements in `lst` using Python's built-in `sum()` function.
6. Print the sum of the list.
7. Stop the program.
   
## 🧾 Program
def createlist(n):
    
    lst = list(range(25, n, 2))
    
    
    print(f"List = {lst}")
    print(f"Sum of the list = {sum(lst)}")


## Output
<img width="876" height="247" alt="Screenshot 2026-12-18 173004" src="https://github.com/user-attachments/assets/f6e5b686-a336-45d6-834e-18d8fb165f6e" />

## Result
Successfully wrote a Python program to check whether the given calculates the that accepts N and to create a list with odd numbers from 25 to N, and print the sum of all elements in the list.
