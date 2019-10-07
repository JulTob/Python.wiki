# Class
Self-made types that can contain variables (Properties) and processes (methods). 

In Python, all inner values (properties) and processes (methods) are public. 
Should-be-Restricted elements start with underscore [_]

```python
class class_name:
    #Constructor
def __init__(self, parameters):
        #Code 
    #Properties
    #Methods
```
***
```python
fname.__doc__ 
>>> doc string
```
***
```python
class triangle:
  def __init__(self, base, height):
    self.area = area(base,height)
  def area(self, base, height):        
    a= 0.5 * base * hight 
    return a
  def get_area(self, base, height):        
    return self.area
```
***
```python
class dummy:
    variable = "blah"
    def function(self):        
        print("A message in the class")
```
***
## Properties & Methods
"Properties" are objects (variables) inside the object. They exist when initialized.
Methods are actions subjected to an object.
```python
class MyClass:
    x = 5
    _x = 4  #   "private" 
    def Put(my):
        print(my.x)
#---------
obj = MyClass()  # constructor
print(obj.x)
print(obj._x)   #   it does work 
obj.Put()
del obj.x
del obj
```
***
## Constructor
the constructor __init__ (with two underlines each side)
```python
class User:
  def __init__(self, name, ID, access_level):
    self.name = name
    self.ID = ID
    self.access_level = access_level
  #Method
  def Present(self):
     print(self.name + " reporting for duty.")

User_1 = User("Jane Doe", "007", "Agent")
User_1.Present()
 ```
***
## Self referencing
The first parameter of a method is the alias to the object itself.  The User class can be rewritten as:
```python
class User:
  def __init__(stupid, name, ID, access_level):
    stupid.name = name
    stupid.ID = ID
    stupid.access_level = access_level
  #Method
  def Present(dumb):
     print(dumb.name + " reporting for duty.")

User_1 = User("Jane Doe", "007", "Agent")
User_1.Present()
```
***
##  Inheritance
```python
class Shape:
    def __init__(shape, Sides, Area):
     shape.Sides = Sides
    shape.Area= Area

class Square(Shape):
def __init__(square, l):
 Shape.__init__(    square, 4, l*l)

sq = Square(12)
print (sq.Sides)
print (sq.Area)
```


