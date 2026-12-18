# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether an entered string is a palindrome or not without using built-in functions Available in Python

## 🧠 Algorithm
1. Start the program.
2. Read an input string `a` from the user.
3. Initialize an empty string `rev` to store the reversed string.
4. For each character `i` in `a`:
   * Prepend `i` to `rev` (`rev = i + rev`) to build the reversed string character by character.
5. Check if `a` is equal to `rev` (`a == rev`):
   * If true, print `"The entered string is palindrome"`.
   * Otherwise, print `"The entered string is not palindrome"`.
6. Stop the program.
   
## 🧾 Program

a=input()

rev=""

for i in a:

    rev=i + rev
    
if a==rev:

    print("The entered string is palindrome")
    
else:

    print("The entered string is not palindrome")

## Output
<img width="937" height="198" alt="Screenshot 2026-12-18 180017" src="https://github.com/user-attachments/assets/e49a6a51-780e-4c08-98a1-c5a68677a806" />

## Result
Successfully wrote a Python program to check whether the an entered string is a palindrome or not without using built-in functions Available in Python
