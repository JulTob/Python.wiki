## `import turtle`
```python
import turtle

#  Screen
screen = turtle.screen()
screen.bgcolor("yellow")
  # Back Ground COLOR

# Trace
turtle.up()
turtle.penup()   # Pen up, it does not write

turtle.down()
turtle.pendown()   # Pen down, it does write. Default

turtle.pensize(3)

# Route
turtle.right(120)  # Turns right 120ª
turtle.left(90)    # Turns left 90ª

turtle.forward(50) # FOrward 50 steps

# Turtle's aspect
turtle.shape("turtle")  
turtle.color("red","back")   # Red outline and black inline 
turtle.hideturtle()
turtle.showturtle()

# Area filling
turtle.begin_fill()  # Fills the shape
turtle.end_fill()    # Stops filling

turtle.exitonclick() 

