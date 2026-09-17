As programs start to get bigger and more complex, some of your code will be repetitive, writing the same code to do the same calculations, and this is where functions come in. A function is a block of code that can be called at different places in your program.

You could have a function to work out a calculation, such as the distance between two points on a map, or output formatted text based on certain conditions. Having functions removes repetitive code, as the function's purpose can be used multiple times throughout a program.

```python
def sayHello(name):
     print("Hello " + name + "! Nice to meet you.")

sayHello("ben") # Output is: Hello ben! Nice to meet you
```

There are some key components we can note from this function:

- The `def` keyword indicates the beginning of a function. The keyword is followed by a name that the programmer defines and can be used to call the function. In our example, it's `sayHello`.
- Following the function name is a pair of parentheses `()` that hold input values, data that we can pass into the function. In our example, it's a variable called `name`.
- A colon `:` marks the end of the function header.

In the function, notice the **indentation**. Similar to if statements, anything after the colon that is indented is considered part of the function.

A function can also return a result, see the code block below:

```python
def calcCost(item):
     if(item == "sweets"):
          return 3.99
     elif (item == "oranges"):
          return 1.99
     else:
          return 0.99

spent = 10
spent = spent + calcCost("sweets")
print("You have spent:" + str(spent))
```

If we call the `calcCost` function and pass in "sweets" as the item parameter, the function will return a decimal number (float). In the code above, we take a variable called spent and add the cost of "sweets" through the `calcCost` function. When we call `calcCost`, it will return the number 3.99; this number will be added to the `spent` variable, returning a total of 13.99.