## `import csv`

```python
file = open (“Stars.csv”,“w”)
newRecord = “Brian,73,Taurus\n”
file.write(str(newRecord))
file.close()
```
This will create a new file called “Stars.csv”, overwriting any
previous files of the same name. It will add a new record and
then close and save the changes to the file.

```python
file = open (“Stars.csv”,“a”)
name = input(“Enter name: ”)
age = input(“Enter age: ”)
star = input(“Enter star sign: ”)
newRecord = name + “,” + age + “,” + star + “\n”
file.write(str(newRecord))
file.close()
```
This will open the Stars.csv file, ask the user to enter the name, age
and star sign, and will append this to the end of the file.

```python
file = open(“Stars.csv”,“r”)
for row in file:
print(row)
```
This will open the Stars.csv file in read
mode and display the records one row at

```python
file = open(“Stars.csv”,“r”)
reader = csv.reader(file)
rows = list(reader)
print(rows[1])
```
This will open the Stars.csv file and
display only row 1. Remember, Python

```python
file = open (“Stars.csv”,“r”)
search = input(“Enter the data you are searching for: ”)
reader = csv.reader(file)
for row in file:
if search in str(row):
print(row)
```
Asks the user to enter the data they are searching for. It will display all rows that contain
that data anywhere in that row.
starts counting from 0.
a time.