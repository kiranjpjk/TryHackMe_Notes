Now we are moving onto variables, in bash these are quite simple and we create them like so:

`name="Jammy"`

- Where we give the value of `Jammy` and assign it to the variable `name`.
- Please note that for variables to work you cannot leave a space between the variable name, the ”=” and the value. They cannot have spaces in.
- So how would we now use our variable? Well its also very simple.
- We have to add a `$` onto front of our variable name in order to use it.

	`name="Jammy"
	`echo $name`

If we test this out in our own terminal we get something like this:

`$ name="Jammy"`

`$ echo $name`

`Jammy`

This would output “`Jammy`” to the screen.

* Variables make it much easier to store data and rather than typing out the same thing in multiple places we could simply insert our variable with $var and then declare that to a certain value making it easier to fall back on if you do something wrong and need to change it. So how can we debug our code?
- Debugging is a very important part of programming so we should get used to problem solving and fixing errors as early as possible. And bash has a few built in features that make our life simple.

When running at the command line you can do:
`bash -x ./file.sh`

You can make a simple bash script(now you know some basic syntax) and make something completely wrong. Then step through your program with debug mode and see what it looks like when it throws errors!
\\
This tells you which lines are working and which lines are not. If you want to debug at a certain point you can insert `set -x `into your script and `set +x` to end the section like the following:
                                                                        
`echo`
`"hi"`
`set -x`
`#this section will be debugged`
`set +x`

So lets look at an example. This is our script from earlier being ran with `bash -x ./example.sh`
`+ echo "Hello World"`
`"Hello World"`
`+whoami`
`root`
`+id`
`uid=0(root) gid=0(root) groups=0( root) , 141( kaboxer )`
                                                       
You can see its outputting a + for the command and then the output of what that command executed. If there was an error it would output a - on that line this makes it easy to spot where you have gone wrong so you can fix them.

We can also use multiple variables in something like an echo statement. You aren't just limited to using 1!
Answer the following questions and use this piece of code to guide you.

`name="Jammy"`
`age=21`
`echo "$name is $age years old"`
`city="Parts"`
`country="France"`
                                                                         
***Answer the questions below***

What would this code return?
	`Jammy is 21 years old
Correct Answer

How would you print out the city to the screen?
	`echo $city`
Correct Answer
How would you print out the country to the screen?
	`echo $country`
Correct Answer