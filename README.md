# Question-1:
# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program
```
a = 16
print(bin(a))
```

## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 183302" src="https://github.com/user-attachments/assets/2701a90e-55b9-4c88-a067-77bc56fea87b" />

## Result
The program converted 16 to binary using bin(), which returns 0b10000.

# Question-2:

# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

```
def result(a, b):
    print(a % b)

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
result(a, b)
```

## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 183405" src="https://github.com/user-attachments/assets/d51a0103-0e6f-4d2d-9287-288a64dae79f" />

## Result
The function result(a, b) returned the remainder of 17 ÷ 5, which is 2.

# Question-3:
# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```
f = lambda a, b: a + b

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
print(f(a, b))
```

## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 183440" src="https://github.com/user-attachments/assets/caf5e799-88bb-4c16-b7a8-a073d79d340d" />

## Result
The lambda function added the two inputs and printed their sum, 30.

# Question-4:
# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
import math

n = int(input("Enter the number of rows: "))
for i in range(n):
    print(" " * (n - i - 1), end="")
    for k in range(i + 1):
        print(math.comb(i, k), end=" ")
    print()
```

## Sample Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 183602" src="https://github.com/user-attachments/assets/1a27d264-5e01-4f19-9aae-70827d6c8bfb" />

## Result
The program printed the first 5 rows of Pascal's Triangle, with each value computed as a binomial coefficient.

# Question-5:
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
```
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("The number is a palindrome.")
else:
    print("The number is not a palindrome.")
```
## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 183708" src="https://github.com/user-attachments/assets/25adb506-6d51-4ecb-90b6-5a037926f9a1" />

## Result
The reversed number, 121, matches the original, so the program reports a palindrome.
