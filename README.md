# 🐍 Python Functions & Code Reusability

## 📌 Project Overview
This project is created to understand the concepts of **Python Functions** and **Code Reusability**. Functions are one of the most important building blocks in Python programming because they help organize code into smaller and reusable parts.

By using functions, programmers can avoid writing the same code repeatedly, improve readability, reduce errors, and make programs easier to maintain.

This notebook contains examples and explanations of different types of Python functions and demonstrates how code reusability improves programming efficiency.

---

# 🎯 Objective

The main objectives of this project are:

- To understand the concept of functions in Python
- To learn how functions improve code reusability
- To reduce duplication of code
- To write modular and maintainable programs
- To improve problem-solving using functions
- To understand different types of arguments and return values

---

# 📚 Introduction to Python Functions

A function is a block of organized and reusable code that performs a specific task.

Functions allow us to:
- Break large programs into smaller modules
- Reuse code multiple times
- Improve readability
- Save development time
- Simplify debugging

### General Syntax

```python
def function_name(parameters):
    # code block
    return value
```

Example:

```python
def greet():
    print("Hello World")

greet()
```

Output:

```
Hello World
```

---

# 📝 Topics Covered

## 1. Function Definition and Scope

Function definition means creating a function using the `def` keyword.

Scope determines where variables can be accessed.

### Types of Scope:
- Local Scope
- Global Scope

Example:

```python
x = 10

def show():
    y = 20
    print(x)

show()
```

---

## 2. Parameters and Arguments

Parameters receive values when a function is called.

Example:

```python
def add(a, b):
    return a + b

print(add(10, 5))
```

Output:

```
15
```

---

## 3. Return Values and Data Types

Functions can return values using `return`.

Example:

```python
def square(n):
    return n*n

print(square(4))
```

Output:

```
16
```

---

## 4. Default Arguments

Default arguments allow predefined values.

Example:

```python
def welcome(name="User"):
    print("Hello", name)

welcome()
```

Output:

```
Hello User
```

---

## 5. Variable Length Arguments (*args and **kwargs)

### *args
Allows multiple positional arguments.

Example:

```python
def total(*numbers):
    return sum(numbers)

print(total(1,2,3))
```

### **kwargs
Allows multiple keyword arguments.

Example:

```python
def details(**data):
    print(data)

details(name="Muskan")
```

---

## 6. Lambda Functions

Lambda functions are small anonymous functions.

Example:

```python
square = lambda x: x*x
print(square(5))
```

Output:

```
25
```

---

## 7. Recursion

Recursion means a function calling itself.

Example:

```python
def factorial(n):
    if n==1:
        return 1
    return n*factorial(n-1)

print(factorial(5))
```

Output:

```
120
```

---

## 8. Local, Global, and Nonlocal Variables

### Local Variable
Accessible only inside function.

### Global Variable
Accessible throughout program.

### Nonlocal Variable
Used in nested functions.

---

# 🚀 Benefits of Code Reusability

- Reduces code duplication
- Saves time
- Easier debugging
- Better maintenance
- Cleaner structure
- Improved scalability

---

# 🛠 Technologies Used

- Python
- Jupyter Notebook
- Google Colab

---

# 📂 Project Files

```
Python-Functions/
│
├── Functions_CodeReusability.ipynb
├── README.md
```

---

# ▶️ How to Run

1. Open Jupyter Notebook or Google Colab
2. Upload the notebook file
3. Run cells one by one
4. Observe outputs

---

# 📖 Learning Outcome

After completing this project, I learned:

✔ Creating reusable functions  
✔ Passing arguments  
✔ Returning values  
✔ Using recursion  
✔ Writing modular Python code  
✔ Improving program structure  

---



