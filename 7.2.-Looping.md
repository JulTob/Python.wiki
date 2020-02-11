###### In Python, we can iterate in different forms.
## While Looping
While the statement is True, the code inside the block will be executed
```python
while <TestExpression>:       0 to ∞ times
    <Block>
```
```python
Romani_ite_domum = 1
while Romani_ite_domum <= 100:
    print("Romani ite domum")
    Romani_ite_domum += 1
print("And don't do it again")
```
***
```python
loop_condition = True

while loop_condition:
    print("Loop Condition True")
    loop_condition = False
else:
    print("Loop Condition False")
```
***
The loop condition is True so it keeps iterating — until we set it to False.
```python
i=0
while i<10:
    print i
    i= i+1
```
```python
def print_numbers(n):
    i=1
    while i<=n:
        print i
        i= i+1
```
```python

def factorial(n):
    fact=1
    i=1
    while i<=n:
        fact=i*fact
        i= i+1
    return fact
```

### While Break
```python
while <TestExpression>:       0 to ∞ times
    <Block>
    if <BreakTest>:
        break
```


***
# For Looping
### Iterates over defined ranges.
```python
for i in range(1, 100):  #  1 .. 99
   print(i)

for i in range(1, 100, 2):   #  1, 3, 5, ..+2.. , 96, 99 
   print(i)

for i in range(100):   #  0 .. 99
   print(i)

for i in range(1, -100, -1):   #  1 , 0, -1 .. -99 
   print(i)

primes = [2, 3, 5, 7]
for number in primes:
    print(number)
```
***
```python
for c in “word”:
   print(c)     
> w
> o
> r
> d
```
***
## Break
Terminates loop.
## Continue
Skip iteration.
## Pass
Null statement.

```python
for i in range(100):   #  0 .. 100
    if  i % 4 = 0:
        continue
    print(i )
    if  i  > 90:
        break
```
***
```python
for n in numbers:
    if n % 2 == 0:
            print (n)
    if n == 237:
            break



