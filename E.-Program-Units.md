## Extension
`program.py`
## They run with the command line
`python program.py`
`python3 program.py`

## Processes
A program can be subdivided in processes
```python
def get_name():
  user_name = input("Enter name: ")
  return user_name

def Say_Hi(user):
  print("Hello, ", user)
 
def main():
  user = get_name()
  Say_Hi(user)

main()
```