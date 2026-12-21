# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

*AI-assisted reference solution for learning and practice.*

```python
from math import pi

radius = float(input("Radius: "))

class cse:
    def mech(self, r):
        if r < 0:
            raise ValueError("Radius cannot be negative")
        return pi * r ** 2

circle = cse()
try:
    print(f"Area: {circle.mech(radius):.2f}")
except ValueError as error:
    print(error)
```

## Output

```text
Radius: 4
Area: 50.27
```

Additional test case:

```text
Radius: -1
Radius cannot be negative
```

## Result

The instance method uses the area formula and formats the answer to two decimal places.
