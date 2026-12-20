🐍 Python OOP: Abstract Class & Method Example
🎯 AIM
To create an abstract class named Shape with an abstract method calculate_area, and implement this method in two subclasses: Rectangle and Circle.

🧠 ALGORITHM
Import ABC module:

Use from abc import ABC, abstractmethod to define abstract classes and methods.
Create Abstract Class Shape:

Define an abstract method calculate_area() with @abstractmethod.
Create Subclass Rectangle:

Set default values for length and breadth.
Override calculate_area() to compute the rectangle area.
Create Subclass Circle:

Set default value for radius.
Override calculate_area() to compute the circle area.
Create Objects & Call Methods:

Instantiate Rectangle and Circle.
Call their calculate_area() methods.

💻 Program
from abc import ABC, abstractmethod
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass
class Rectangle(Shape):
    def __init__(self, length=10, breadth=5):
        self.length = length
        self.breadth = breadth
    def calculate_area(self):
        return self.length * self.breadth
class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius
    def calculate_area(self):
        return 3.14 * self.radius * self.radius
r = Rectangle()
c = Circle()
print("Area of Rectangle:", r.calculate_area())
print("Area of Circle:", c.calculate_area())

Output
Area of Rectangle: 50
Area of Circle: 153.86

Result
Thus, the abstract class Shape was created successfully with the abstract method calculate_area().
The method was implemented in the Rectangle and Circle subclasses, and their respective areas were calculated successfully.


