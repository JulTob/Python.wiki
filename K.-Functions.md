###### Statements that perform a task.
```python
def fname(parameters):
    ‘’’doc string’’’
    **statements**
    **return expression**

‘’’Call to function’’’
fname(parameters values)

fname.__doc__ 
>>> doc string

def triangle_area(base, height):
    ‘’’Returns the Area’’’
    area = 0.5 * base * height 
    return area

triangle_area(base=3, height=4)
triangle_area(3, 4)




def set_global_var:
    global global_var 
    f = 101


```

A function does not change the external values of the variables.
The internal variables only exist in execution.
```python
def sum (a,b):
    print “a is”,a 
          a= a+b
    print “a is”,a 
    return a
a=2
b= 123
print (sum (a,b) )


print(a)
# a doesn’t change 








>> a is 2
a is 125
125

>> 2




def sounds( vocal = 'a', length = 1):
    print (vocal*length)

```

```python
# Why Python Is Great:
# Function argument unpacking

def myfunc(x, y, z):
    print(x, y, z)

tuple_vec = (1, 0, 1)
dict_vec = {'x': 1, 'y': 0, 'z': 1}

>>> myfunc(*tuple_vec)
1, 0, 1

>>> myfunc(**dict_vec)
1, 0, 1
```