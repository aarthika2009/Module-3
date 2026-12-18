# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program For the given list, filter all elements that do not contain e.

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

## 🧠 Algorithm
1. Start the program.
2. Initialize a list `items` containing the given words (`'goal'`, `'new'`, `'user'`, `'sit'`, `'eat'`, `'dinner'`).
3. Create an empty list `result` to store words that do not contain the letter `'e'`.
4. For each word `x` in `items`:
   * Check if `'e'` is not present in `x` (`'e' not in x`).
   * If true, add `x` to `result`.
5. Print the `result` list.
6. Stop the program.

## 🧾 Program

items=['goal','new','user','sit','eat','dinner']

result=[x for x in items if 'e' not in x]

print(result)

## Output

<img width="442" height="138" alt="image" src="https://github.com/user-attachments/assets/a5feedb9-a6f6-421c-b123-91b36a97bd2f" />

## Result
Successfully wrote a Python program to check whether the given  list, filter all elements that do not contain e.
