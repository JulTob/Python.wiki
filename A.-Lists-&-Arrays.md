```python
my_list = [‘1’, ’2’, ‘3’, ‘4’, ‘5’ ]
my_list[0]     #  1
my_list[1:3]   #  2, 3 (3rd = 4, not included)

my_list.pop()   #  Eliminates last, 5, and returns the value
my_list.pop(2)  #  Eliminates at 2, and returns the value
my_list.append(‘5’)     #  Appends last, 5
my_list.insert(4, '7')  #  Insert the 4th, 7, and pushes back
my_list.remove('7')     #  Eliminates 7
my_list.sort()     #  Sorts
my_list.reverse()  # Reverse Sorts
len(my_list)       #Length

print(my_list )

del my_list[4]  #  Deletes 4yh
del my_list  #  Deletes list


for item in my_list:   # items is a variable that only exist in the for
    print(“Number “ + item)

if item in my_list:
   print("Is inside")

[“number “+ item for item in my_list]
>>> [‘number 1’,’number 2’, ‘number 3’, ‘number 4’, ‘number 5’ ]

my_list.insert(3, 3.14)  # [‘1’,’2’, ‘3’, 3.14 ,‘4’, ‘5’ ]
my_list.extend([‘6’,’7’,’8’])
my_list[0:2]=[‘0’,’1’,’2’]  # [‘0’,1’, ‘2’, 3.14 ,‘4’, ‘5’,‘6’,’7’,’8’ ]
my_list.remove(‘1’)
my_list.sort(*,key=None, reverse = False)
```
***
```python

my_integers = [1, 2, 3, 4, 5]
for n in my_integer:
print(n)
```
***
```python
#  List Concatenation
even_numbers = [2,4,6,8]
odd_numbers = [1,3,5,7]
all_numbers = odd_numbers + even_numbers
#   [1, 3, 5, 7, 2, 4, 6, 8]
repeat = even_numbers * 3
#   [2,4,6,8,2,4,6,8,2,4,6,8]
```
***
```python
kingslayers = [
"Jamie",
"Drogo",
"Little_Finger",
"Tommen" 
]
kingslayers.append("Jon")
for ks in kingslayer:
    print ("The curse of the Kingslayer got " + kingslayers[ks])
```
***
```python
fruits=[]
fruits.append(‘Apple’)
fruits.append(‘Mango’)
fruits.append(‘Orange’)
print(fruits)
```
***
```python
L = [1, 'a', max, 3 + 4j, 'Hello, world!']