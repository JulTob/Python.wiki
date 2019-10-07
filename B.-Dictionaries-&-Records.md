## Hash Tables
```python
d = {
  "key1": "value1",
  "key2": "value2",
  "key3": "value3"
}

d["key1"]    # Call
d["key1"] = "value12"   # Set

d.items()
d.keys()
d.values()
len(d)    d.len()
d.update( { “key4” : “value4” } )

d2 = {}
d2["key2_1"] = "value2_1"
d.union(d2)

print(d)
print(d["key2_1"])

del d["key1"] 
d.pop("key1") 
d.clear()




for k in d:
print("%s  : %s" %( k , d[k ]))

for k, val in d.items():
print("%s  : %s" %( k , val ))

for k in d.keys():
print("%s  : %s" %( k , val ))
    print(k, “\t”, d[k])


```
***
```python

player = {
  "Name": "N00b_Master",
  "Character": "Malzahar",
  "Level": 25
}
len( player)   #  3
player[“Name”]   #  "N00b_Master"
player[“Weapon”]=  “Axe”
player[“Level] =+ 1
if “weapon” in player:
    del “weapon”   # Delete
```
***
```python

phonebook = {
"John" : 938477566,
"Jack" : 938377264,
"Jill" : 947662781 }
for name, number in phonebook.items():
    print("Phone number of %s is %d" % (name, number))
del phonebook["John"]
if "John" not in phonebook:
    phonebook["John"] = 938478998

```
# Compare Dictionaries

```python
for k in d1.keys():
if k in d2: 
...
cmp(d1,d2) #  0 if equal


```

## Indexation List
```python
colours = { 1:"red",2:"blue",3:green}
colours[2] = "yellow"
