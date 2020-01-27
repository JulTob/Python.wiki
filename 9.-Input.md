Will read as a string.
```python
input()
input("Write something: ")

name = sys.stdin.readline()
print('Hello', name)

name = input("What's your name? ")

number = int(input("Enter a number: "))

print("Hello ", input("What's your name? "))

selection = input("You wanna continue? Y/y")
selection.lower()
if selection == y:
   print("ok")



```