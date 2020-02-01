# Error control
```python
try:
   print("Try this")
except:
   print("Error Execution")



try: 
  inpt = int(input("What?"))
  result = 12/inpt
except ZeroDivisionError:
  print("Nope")
except ValueError:
  print("Uh?")
except Exception as e:
  print("So... ", e)


IOError
ImportError
IndexError
KeyError
NameError
TypeError