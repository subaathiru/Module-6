# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
from abc import ABC, abstractmethod
import math

# Abstract Class
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

# Subclass Rectangle
class Rectangle(Shape):
    def __init__(self, length=5, breadth=10):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        area = self.length * self.breadth
        print(f"Area of Rectangle: {area}")

# Subclass Circle
class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        area = math.pi * self.radius * self.radius
        print(f"Area of Circle: {area:.2f}")

# Create Objects & Call Methods
rect = Rectangle()
rect.calculate_area()

circle = Circle()
circle.calculate_area()

```

## Output
<img width="1600" height="731" alt="WhatsApp Image 2026-12-20 at 16 00 07" src="https://github.com/user-attachments/assets/7fe172b7-a6c9-483e-ae45-b7f20c68975a" />

## Result
Program has been executed successfully.
