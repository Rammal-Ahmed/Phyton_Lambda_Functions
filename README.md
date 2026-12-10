# Python Lambda Functions

### Practical Examples of Lambda Expressions in Python

This repository demonstrates the use of **Python lambda functions** through three simple examples involving mathematical operations and unit conversion.

The project focuses on understanding how lambda expressions work and how they can be used to perform operations with concise function definitions.

## Project Overview

The project covers three practical operations:

- **Multiplication:** Multiply a given number by 10.
- **Subtraction:** Subtract 7 from a given number.
- **Unit Conversion:** Convert kilometers into meters.

## Code Implementation

```python
# Multiply a number by 10
multiply = lambda number: number * 10
print("Multiplication:", multiply(5.5))

# Subtract 7 from a number
subtract = lambda number: number - 7
print("Subtraction:", subtract(9))

# Convert kilometers into meters
convert_to_meters = lambda kilometers: kilometers * 1000
print("Kilometers to Meters:", convert_to_meters(5))
```

## Sample Output

```text
Multiplication: 55.0
Subtraction: 2
Kilometers to Meters: 5000
```

## Concepts Covered

- Python Lambda Functions
- Anonymous Functions
- Function Parameters and Expressions
- Arithmetic Operations
- Unit Conversion
- Basic Python Syntax

## Technologies Used

- **Language:** Python 3
- **Concept:** Lambda Expressions

## How to Run

1. Clone or download this repository.
2. Open the project in Visual Studio Code or any Python-supported editor.
3. Run the Python file using:

```bash
python main.py
```

## Learning Objective

To understand the fundamentals of lambda functions and explore how simple operations can be expressed using concise, single-expression functions in Python.

## Project Status

Completed

---

**Consistent practice, one concept at a time.**

More Python practice projects and programming exercises will be added to this portfolio.











# Python Lambda Functions

A small practice project where I wrote three simple lambda functions in Python. It's part of my ongoing work in Python and data analytics, and a good way to get comfortable with short, one-line functions

## What it does

| Function | Task | Example |
|----------|------|---------|
| `multiply_by_ten` | Multiplies a number by 10 | `5.5` → `55.0` |
| `subtract_seven` | Subtracts 7 from a number | `9` → `2` |
| `km_to_meters` | Converts kilometers into meters | `5` → `5000` |

## Code

```python
multiply_by_ten = lambda n: n * 10
subtract_seven = lambda n: n - 7
km_to_meters = lambda km: km * 1000

print("Multiplication:", multiply_by_ten(5.5))
print("Subtraction:", subtract_seven(9))
print("Conversion:", km_to_meters(5), "meters")
```

## Output

```
Multiplication: 55.0
Subtraction: 2
Conversion: 5000 meters
```

## How to run

1. Clone the repository
   ```
   git clone https://github.com/Rammal-Ahmed/python-lambda-functions.git
   ```
2. Open the folder and run
   ```
   python lambda_functions.py
   ```

Requires Python 3.x. No extra libraries needed.

## What I practiced

- Writing lambda functions
- Passing different values and getting results back
- Keeping names clear and readable

## Author

**Rammal Ahmed**
Dynamics 365 Developer | UI/UX Designer | Graphic Illustrator
Learning AI data science and Python analytics
