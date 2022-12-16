# Java Basics
Like learning any skill, programming comes with a lot of jargon.  Java is an `object-oriented` programming language, wherein we create `classes` of `objects` that contain `methods` and `variables`, then `import` these classes from `packages` in order to make the robot... do stuff.  Plus, there's all that documentation to read.  The goal here is to just give you a brief primer to get started.  Practice helps it make sense.


## Variables

Variables are the back bone of programming in any language, not just Java. They are the pieces of information that we interact with, define, name, and more. To effectively use variables, you need to know what types of variables exist and how to effectively use them. 

### Variable Creation and Declaration
You can create a variable in a couple of ways. Each type of variable follows the same structure, where you say what type of variable you want to make and the name of the variable. After that, you can leave it blank or assign the variable a value. A blank variable is just that, blank. If you were to try to interact with a blank variable other than to assign it a value (for example use it in a math equation), then you would get an error. Once you create a variable, you can change it as well. A variable is not locked in to the value you initially assign it (for the most part, there are some exceptions). Also, variables don't have to be assigned an arbitrary value at start or when modified. This means that you can use expressions to create a variable. For example `int number = 12 + 3` is a totally valid way to create a variable. You can even use other variables to define variables.

### Variable types
There are four main variable types (also known as primitive data types) used in java. They are
* `int` An **int**eger is any whole number, positive or negative. An integer cannot be a fraction or decimal.  Some examples of an integer are `0` `-123456789` `50`, and `1`. An example of creating and declaring an integer would be `int coolNumber = 69`. With this created variable, anytime I wish to use the number 69, I could instead use the variable `coolNumber`.

* `double` A double is like an integer, except it is a decimal number instead of a whole number. Some examples of doubles include `3.1415926535` `4.0` `6.66`. An example of creating and declaring a double would be `double otherCoolNumber = 69.69`. 

**A note on integers and doubles** For the most part, integers and doubles are not very compatible. For example, if you tried to set an integer equal to a double or vice versa, the program would crash.

* `char` A **char**acter is what it sounds like, a single character on a key board. This can be a letter, number, or symbol. You know something is a character when it is between single quotes. Some examples of a character include `'9'`, `'c'` `'H'`, `'}'`, `'!'`, and `' '`. Yes, white space can be a character.

* `boolean` A boolean is a simple true or false statement. It can store 2 values: `true` and `false`. Remember how I said that variables can be set equal to expressions? This is where booleans shine. For example, you could write `boolean isTrue = true` OR `boolean mightBeTrue = bigNumber > 10`. `bigNumber` is a number that you can assign a value, so when you declare `mightBeTrue` it will be true ONLY IF `bigNumber` is larger than 10. 

### Good Practices with Variables

Variables are a representation of a stored value. This means that any time you use a variable, you actually use the data stored inside the variable. However, naming a variable is extremely important in writing readable code. A meaningful name means everything. For example, if I were to create a variable that stores the value of how many cakes I have baked, a good name for that variable would be `numCakes`. This variable clearly shows the number of cakes I have made, as opposed to a variable name of `a`. "a" doesn't mean much. This may sound silly, but it is very handy to have meaningful names when you work with a lot of variables, which will happen in FRC.



Here are some Good variable naming tips:

* **Have a meaningful name** Like I mentioned before, a good name makes your code easier to read and work with by both you and others
* **Keep it short** Long variable names make it more difficult to read and make your code more clunky looking. Those extra letters can really add up. If your variables represent long words, using a shortened version of that word works. for example: `verticalSpeed` can be shortened to `vspd` and still conveys the same message
* **make your names different** When you have several variables with similar names (you can't create two variables that have the exact same name), it can be very confusing to read. It also makes creating accidental bugs much easier to do and much harder to find. for example `variable`, `Variable`, `VaRiBle`, and `var` are too similar to use in the same lines of code. ` 
* **USE CAMEL CASE** while not required, camel case is the standard for variable naming among all programmers. camel case is keeping the 1st word in lowercase, but all subsequent words are capitalized: `thisIsCamelCase`. `ThisIsNotCamelCase`. `thisisnteither`. `THISISNTEITHER`. `youGetThePoint`.

## Operations
### Basics
Operations are the manipulation of numbers in java. It's your basic addition, subtraction, multiplication, and division. It also includes comparing numbers with greater than, less than, etc. A common method of adding 2 numbers together is by creating a variable that is equal to the 2 numbers you wish to add. for example I could have:

`int num1 = 3;`

`int num2 = 5;`

`int numSum = num1 + num2;`

In this case, numSum would equal 8, or the sum of num1 and num2. This also works for subtraction, multiplication, division, and another operator called modulus. Modulus returns the remainder of 2 numbers divided. 
for example, using the previous variables

`int numMod = num2 % num1;`

This numMod would be equal to 2, because 3 goes into 5 once, with 2 leftover afterwards. Each operator has its own symbol to be used to use that expression. They are as follows:

* **+** is for addition
* **-** is for subtraction
* _*_ is for multiplication
* **/** is for subtraction
* **%** is for modulus.

### int vs double

Mixing the addition of doubles and ints is possible, but there are some things you need to know. 1st, adding an int and a double works fine **IF** the variable you are adding it to is a double. If the variable being declared is an int, then any and all decimals will be cut off from the number, so it is always rounded down. Rounding up does not occur in java. This also happens with all other forms of operation. 2nd, when dividing ints, you will get an int. for example `5 / 2` in java equals `2` and not `2.5`. However, if I were to use the expression `5.0 / 2.0`, I would get the value `2.5` because both numbers are doubles. 3rd, if you aren't outputting to a variable and have a mix of ints and doubles, the output will always be a double.

### Shortcuts

Another common method of perfroming operations on numbers (probably even more common) is to set a variable equal to itself plus, minus, times, or divided by another number (modulus isn't often used in this way). This is handy when you don't need the previous value of a variable. As this is quite common, java has provided a shortcut to perform that operation. Here is what I mean take for example the block of code below:

`int num4 = 3;`

`int num5 = 7;`

`num4 = num4 + num5;` 

What this does is 1st initializes both variables, then sets `num4` equal to its previous value (3) plus the value of the other variable (7), giving it the value of 10. If I were to write the 3rd line of code again, I would result in a value of 17. Why is this? This is because after the 3rd line, `num4` is now equal to 10, so when I perform the afformentioned operation, I would take in the value of 10 (what num4 is now), and add `num5` (7) to that number. Now, to the shortcuts. As this previous method of addition is common, a short cut is available. Instead of writing `num4 = num4 + num5`, you can instead write `num4 += 5`.These both do the same thing. This also works for the other operators. And if you want to just increase or decrease a number by 1, you have an even shorter shortcut, ++, and --Here is a list of each operator shortcut.

* += for addition
* -= for subtraction
* *= for multiplication
* /= for division
* ++ for increments of 1
* -- for decrements of 1


### Other information

You aren't limited to using a single operation in one line of code. It can often be handy to use multiple in one line to streamline it. In addition, parenthesis can also be used to separate operations, just like in normal math (though curly and square brackets will not work for this case). However, using too many operations in your code all at once can make it confusing as to what is happening. 2 or 3 operations is usually perfectly fine, but 10 or 12 unrelated operations can make it difficult to understand the full scope of the operation. For example:

`int compelxNum = 3 + (5 * 8)` is a perfectly fine operation to perform, but `int superComplexNum =  (3 + (5 * 8) - 5 * (12 % (2 + 2)))/ 5 % 8` is way too much to take in for a single variable. In the 2nd case, splitting the operations into multiple lines would be more appropriate. 

## Logic
### Basics
Logic is the other other key part of writing Java programs. It is used to compare variables and make decisions on what code to run based on those comparisons. The most common logic function in Java is the `if` statement. What it does is it checks a "boolean expression" (true or false statement) that you input in the statement, and then runs the code inside the if statement if the comparison is true. Often, a boolean expression can be a comparison of 2 numbers, but it can also be used to compare other types of variables. Here's what an `if` statement looks like in code.

`int num1 = 3;`

`if(num1 == 3){`

`system.out.println("this code is run because num1 is equal to 3");`

`}`

Here is a break down of what happens. 1st, I create an integer, called `num1`. Next, I use an if statement to check if `num1` was equal to the value `3`. If it is then the code within the curly brackets will run. If not, then that code is skipped. notice how I used two equal signs when comparing num1 to num3. This is because using one equal sign is already taken up by declaring variables. If I were to try and use only one equal sign, the program would catch this mistake and crash. That being said, == isn't the only way to compare something. Here is a list of every comparative operator used in java.

* **==** used to check if a value is exactly equal to another value
*  **>** used to check if a value is greater than another value
* **>=** used to check if a value is greater than or equal to another value
* **<** used to check if a value is less than another value
* **<=** used to check if a value is less than or equal to another value
* **!=** used to check if a value is not equal to another value

### If else and if else if

If else statements can be expanded upon and made more powerful with the use of else statement. Else statments are fairly simple to understand. An else statement comes directly after an if statement and will run the code in its brackets **if and only if** the if statement returns false (therefore skipping the code in the if statement. Here is what this looks like in code.

`int num1 = 3;`

`if(num1 < 4){`

`system.out.println("num1 is greater than 4");`

`}`

`else {`

`system.out.println("num1 is less than 4");`

`}`

This code creates a num1 variable and sets it equal to 3. It then checks to see if num1 is greater than 4. If it is, the 1st statement is printed. If not, the 2nd statement is printed. If statements can be even further extended with `else if`. This basically means that if the 1st statement returns false, then it will go to the 2nd statement and make a 2nd comparison. You can have as many `else if` statements as you want, plus you can have an `else` statement at the end. Here is what this may look like in code:

`int num1 = 3;`

`if(num1 < 3){`

`system.out.println("num1 is greater than 3");`

`}`

`else if (num1 == 3) {`

`system.out.println("num1 is equal to 3");`

`}`
`else {`

`system.out.println("num1 is less than 3");`

`}`

### AND, OR, NOT

Another tool to make if statements more powerful is the use of AND, OR, and NOT statements. They allow the use of multiple conditions to be met to make an if statement true. AND statements make it so BOTH statements MUST be true for the entire statement to be considered true. OR statements make it so that EITHER statement can be true for the entire statement to be true. A NOT statement flips the statement so that if the affected statement is false, then it is true. Because this is a programming language, each statement has a symbol that represents the logic statement.

* **&&** AND statement
* **||** OR statement
* **!** NOT statement

Here are some examples of each statement being in use

This checks if a particular number is between 3 and 7

`if(num1 > 3 && num1 < 7){`

`system.out.println("num1 is between 3 and 7");`

`}`

This checks if a number is either less than 3 or greater than 7.

`if(num2 < 3 || num2 > 7){`

`system.out.println("num2 is either less than 3 or greater than 7")`

`}`

This checks if a character is not a captial A

`if(!char1 == 'A'){`

`system.out.println("char1 is not a capital A");`

`}`
**Note** You can use more than one AND, OR, and NOT statement in a single if-statement. When you do so, using parenthesies can help make what is beign compared more clear. Also, whenever you use an AND or OR statement, you have to make each side a full comparison. for exampkle
 
## Vocabulary

**object-oriented programming language** 
- Typically, this means that everything is an object.  We write classes (objects) to do stuff in our code, importing other objects, and calling methods belonging to those objects.

**object**
- An object (or a class) holds the basic attributes, behavior or functionality to describe or act upon a thing.  For example, you can define a human as a class of things, and each human has the properties of height, weight, age, etc.  With a human, you might be able to write methods to eat, clip fingernails, or whatever basic actions you might want to attribute to that class of objects.
- Note: Objects can inherit from (or extend) other objects -- for example, our [Robot](https://github.com/CSE-WestHS/FRC/blob/main/src/main/java/frc/robot/Robot.java) class extends the [TimedRobot](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/TimedRobot.html) class provided by WPILib.  That means functionality that is defined in the `TimedRobot` can also be used by the `Robot` class without re-writing it.

**instance**
- An instance describes a specific example of a class.  Extending the above example, you belong to the class `human` but are a specific `instance` of that class, where you have your own attribute definitions that only apply to you, but otherwise are within the template of the human class (hopefully).  
- On our robot, we might work with the [`MotorController`](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/motorcontrol/MotorController.html) class provided by WPILib, because they've implemented basic behavior that applies to motors we use (setting motor speed, stopping a motor, inverting it, etc).  In order to use it, we set a unique instance of this class for each motor, so they can be referenced individually (we don't want intake motors running if all we need is for the wheels to spin).

**type**
- When you define something like an object, you are defining its `type`, or the "kind" of thing it is.  Java asks that you define types for variable, parameters in a method, and the output of a method.  
- An example of a typed variable might be `private static Timer m_Timer = new Timer();` 
  - `private` indicates that this class member variable is not accessible outside of the class, 
  - `static` means that it is defined at the class level (rather than on a specific-instance of that class),
  - `Timer` means that this variable should contain an object that belongs to the `Timer` class, 
  - `m_Timer` is the custom name we gave this variable so we can refer to it elsewhere,
  - `=` means that we're assigning what's on the right-hand side to the name `m_Timer` on the left-hand side 
  - `new Timer();` is how we create a specific instance of the `Timer` class to associate to this variable.

**method**
- Methods are how we work with our objects.  It defines a specific action or behavior we want to take.  
- Having assigned a timer to a variable by itself isn't very useful.  We want to interact with it like we would a stopwatch. Methods are available in the [`Timer`](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/Timer.html) class to start, stop, and read it (and more, if you're interested).  Methods belonging to an object are called with a `.`, so you can start your specific timer with `m_Timer.start()`, stop with `m_Timer.stop()`, and read from it with `m_Timer.get()`.

**variable**
- In your computer, all of these objects are stored somewhere in memory.  A variable is just a custom name that makes it easy to point to a specific instance of an object, number, your best friend's birthday, or whatever you want to point to.  Ideally, we want a variable's name to be descriptive.

**import**
- Importing is how we bring classes and their associated methods that were defined in one file (or package) into another.

**package**
- A package typically describes a collection of related classes.  A common package you'll be working with is [`WPILib`](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/wpilibj/package-summary.html) which contains a lot of classes for working with our robot.

## Additional Resources
[Good programming practices](https://www.educative.io/blog/coding-best-practices)
[Additional Information about Java](https://www.geeksforgeeks.org/java-identifiers/?ref=lbp)
