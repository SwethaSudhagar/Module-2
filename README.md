# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program

## a = 16
## b = bin(a)
## print("Binary representation:", b)

## Output
<img width="1018" height="146" alt="image" src="https://github.com/user-attachments/assets/ac55f78b-1deb-450e-b676-0aafc98e7165" />


## Result


Thus, the Python program was successfully executed, and the decimal number **16** was converted into its binary representation **0b10000** using the built-in `bin()` function.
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

## def result(a, b):
##    print("Modulo:", a % b)

## a = int(input("Enter first number: "))
## b = int(input("Enter second number: "))

## result(a, b)

## Output
<img width="992" height="277" alt="image" src="https://github.com/user-attachments/assets/739fb833-be41-4ce3-82cd-73744b56cb7b" />


## Result

Thus, the Python program was successfully executed by defining a function that accepts two numbers and calculates their modulo using the `%` operator. The remainder was displayed as the output.
# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
## a = int(input("Enter first number: "))
## b = int(input("Enter second number: "))

## f = lambda a, b: a + b

## print("Sum:", f(a, b))

## Output
<img width="1010" height="237" alt="image" src="https://github.com/user-attachments/assets/4af263a4-5552-4f35-8d84-2f5ea8d4760a" />


## Result


Thus, the Python program was successfully executed using a lambda function to accept two numbers and return their sum. The sum was displayed as the output.
# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.



## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.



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
## n = int(input("Enter number of rows: "))

## for i in range(n):
 ##   print(" " * (n - i), end="")
 ##  num = 1

 ##   for j in range(i + 1):
 ##       print(num, end=" ")
 ##       num = num * (i - j) // (j + 1)

 ##   print()

## Sample Output

<img width="1012" height="307" alt="image" src="https://github.com/user-attachments/assets/4fc9ab81-f87f-47d6-be33-df6afb855a70" />

## Result



Thus, the Python program was successfully executed to generate Pascal's Triangle based on the number of rows entered by the user. The triangle was displayed in the correct triangular format using loops and arithmetic operations.


