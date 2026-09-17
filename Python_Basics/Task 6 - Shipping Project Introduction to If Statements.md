Using "if statements" allows programs to make decisions. They let a program make a decision based on a condition. Below is an example of how an if statement can be used to determine the section of code (which print statement) to use.

```python
if age < 17:
    print('You are NOT old enough to drive')
else:
    print('You are old enough to drive')
```

In the example, if you are younger than 17, the program will output the text "You are NOT old enough to drive"; however, if you are over the age of 17, the program will output "You are old enough to drive". Depending on a condition (in this example, it's the `age` variable), the program will run different code sections.

There are some key components we note from our code example above:

- The `if` keyword indicates the beginning of the if statement, followed by a set of conditions.
- The if statement is only run if the condition (or set of conditions) is true. In our example, it's `age < 17`; if that condition is true (age is below 17), the code within the if statement runs. If the conditions are not met, the program will default to running the code shown in the `else` part of the if statement.
- A colon `:` marks the end of the if statement.
- Note the **indentation**. Anything after the colon that is indented, is considered part of the if statement, which the program will execute.

![](https://cdn-images.tryhackme.com/user-uploads/5bec5dfd73790a7d06282266/room-content/24fbdd3df0afe5215613d6be2f328f45.png)

If statements are essential in programming and will be something you use a lot.