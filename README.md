# Python Lambda Functions

A small practice project where I wrote three simple lambda functions in Python. It's part of my ongoing work in Python and data analytics, and a good way to get comfortable with short, one-line functions.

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
