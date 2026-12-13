## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="657" height="277" alt="image" src="https://github.com/user-attachments/assets/f24c60ef-7872-43e0-8430-03d27d2908cb" />

## Output
<img width="871" height="243" alt="image" src="https://github.com/user-attachments/assets/8104e69e-5b6e-4d5c-9499-aa6517f6822f" />


## Result
Thus,the Python program that checks whether a given number is a palindrome using loops is created successfully.
