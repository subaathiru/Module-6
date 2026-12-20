# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
class Rectangle:
    def __init__(self, length=5, breadth=10):
       
        self.__length = length
        self.__breadth = breadth
        
      
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")


rect = Rectangle()
```
## Output

<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/95a3f518-b53c-4c2a-ae75-86f81886b2a4" />

## Result
Program has been executed succcessfully.
