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
