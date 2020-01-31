# Control Flow
## `If`
```python
if <TestExpression>:
    <Block>
```
## `If-else`
```python
if <TestExpression>:
    <BlockIf>
else:
    <BlockElse>
```
### Or
```python
 <Expression> or <Expression>
```
If the first statement is true the second one is not evaluated. Evaluates left to right.


## Conditional statements
“If” executes the content code when the control expression evaluates to a True boolean value.
```python
dead_parrot = True
if dead_parrot :
  print("This parrot is dead")

if dead_parrot :
  print("This parrot is dead")
else:
  print("No, he's sleeping")

Expected = False 
Surprise = True
if Expected:
  print("Can you start again?")
elif Surprise:
  print("Nobody expected the Spanish Inquisition!!!")
else:
  print("Bring the Comfy Cushions")

```


# Control Optimization
```python
def is_friend(String):
  result = False
  if String[0]=='D':
    result=True
    return result
  if String[0]=='N':
    result=True
    return result
  return result

## Can be combined as
def is_friend(String):
  result = False
  if String[0]=='D' or String[0]=='N':
    result=True
    return result
  return result``` 