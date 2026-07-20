# Smart Device Management System

## Student Information
**Name:** Abdul Mumin Hidir

**Course:** EL
---

# Project Description

This project is a simple Python Object-Oriented Programming (OOP) application that manages smart home devices. It demonstrates the use of classes, objects, inheritance, encapsulation, constructors, methods, loops, conditional statements, getters and setters, and the `super()` function.

The system contains one parent class called **SmartDevice** and three child classes:

- TemperatureSensor
- SmartLight
- SecurityCamera

---

# Features

## Parent Class (SmartDevice)

The parent class contains:

- Device Name
- Device ID
- Power Status

Methods:

- Turn Device On
- Turn Device Off
- Display Device Information

Private attributes are protected using encapsulation.

---

## Child Classes

### TemperatureSensor

Additional Attribute:
- Temperature

Method:
- Read Temperature

---

### SmartLight

Additional Attribute:
- Brightness

Methods:
- Increase Brightness
- Decrease Brightness

Brightness is validated to stay between **0 and 100**.

---

### SecurityCamera

Additional Attribute:
- Recording Status

Methods:
- Start Recording
- Stop Recording

---

# Object-Oriented Programming Concepts Used

This project demonstrates:

- Variables and Data Types
- Input and Output
- Conditional Statements
- Loops
- Functions
- Classes and Objects
- Constructors (`__init__`)
- Methods
- Inheritance
- Encapsulation
- Getters and Setters (`@property`)
- Using `super()`

---

# Menu Options

The program provides the following menu:

1. Display Device Information
2. Turn Device On
3. Turn Device Off
4. Read Temperature
5. Adjust Brightness
6. Start Recording
7. Exit

---

# How to Run the Program

1. Open the Jupyter Notebook.
2. Run all notebook cells.
3. Execute the last cell.
4. Use the menu by entering the number of your preferred option.

---

# Files Included

```
Smart_Device_Management_System.ipynb
README.md
```

---

# Author

Prepared by:
Abdul Mumin Hidir
_______________________
