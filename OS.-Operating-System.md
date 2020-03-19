To select paths, filesall OS stuff.

```python
import os

file_location = 'C:\\Users\\Jul\\Desktop
file_name = 'Example.txt'
file_direction = file_location + '\\' + file_name

with open(os.path.join(file_location, file_name) as f:
   print(f.read())



```