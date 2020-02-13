# Random
## `import random`
```python
import random

num = random.random()           # 0..1   float
num = random.random() * 100     # 0..100 float
num = random.randint(0,9)       # 0..9   int
num = random.randrange(0,100,5) # 0,5,10,15,20.,.100

colour = random.choice(["red","black","green"])