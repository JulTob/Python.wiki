# Open
```python
with open('photo.jpg', 'r+') as file_handle:
jpg_data = file_handle.read()
file_handle.close
```
***
```python
f = open("demofile.txt")
# Same as
f = open("demofile.txt", "rt")
```
### Modes
```python
 If you want to read the file, pass in               r
 If you want to read and write the file, pass in     r+
 If you want to read the binary file, pass in        rb
 If you want to read the text file, pass in          rt
 If you want to overwrite the file, pass in          w
 If you want to append to the file, pass in          a
 If you want to create a file, error if exist        x
```
 ***
```python
f = open("demofile.txt", "wb")
f.mode
f.name
f.write(bytes("Write me to your leaders\n", 'UTF-8'))
f.close()
```
 ***
```python
f = open("demofile.txt", "r+")
text = f.read
print(text)
f.close()
```
 ***
```python
import os
os.remove("demofile.txt")
```

