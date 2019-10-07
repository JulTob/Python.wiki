## Extension
`program.py`
## They run with the command line
`python program.py`
`python3 program.py`

## Processes
A program can be subdivided in processes. And by <strong> can </strong> I mean <strong> should </strong>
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