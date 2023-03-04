# Fundamentals of C#
In this section, we will cover the basics of C# programming, including variables and data types, operators and expressions, conditional statements, and loops. These are the building blocks of C# programming, and mastering them is essential for writing effective and efficient code.

## Variables and Data Types
In C#, variables are used to store data. Each variable must be declared with a specific data type, such as int, double, string, or bool, to specify the type of data that it can hold. The following are some of the most commonly used data types in C#:

**int**: Used to store whole numbers. 
```C#
int age = 28;
```
**double**: Used to store floating-point numbers.  
```C#
double height = 5.9;
```  
**string**: Used to store sequences of characters.   
```C#
string name = "John Doe";
```  
**bool**: Used to store Boolean values (true or false).
```C#
bool isMarried = false;
```
**char**: Used to store a single character. 
```C#
char initial = 'J';
```

There are many more simple data types, we can also define our own "Data Types" called objects/classes, which will be explained in the [Next Section - Object Oriented Programming in C#](https://github.com/KimonoBoy/SHVDN-Tutorial/wiki/Object-Oriented-Programming-(OOP)-in-C%23)  

### Comments
In C#, comments are used to provide explanations and notes within the source code of a program. They are ignored by the compiler and do not affect the execution of the program, but they can be helpful for other developers who are reading the code, as well as for yourself when you come back to the code later.

#### Single-Line Comments
```C#
// This is a single line comment
```
```C#
// You can have
// as many single line comments
// as you like
```

#### Multi-Line Comments
```C#
/*
 * You can also use multi-line comments,
 * these comments can spand forever.
 * Sometimes creating one big multi-line comment is more readable
 * than dozens of single-line comments in a row.
 * 
 * But be sparse and precise with comments, as helpful as they can be, just as
 * annoying can they become.
 */
```

Comments should be easy to read and simple to understand. Explaining your entire code is bad, explain only code that are not self-explanatory or code that can be tough
to digest. As you become more familiar with coding, you'll learn that you can make the method names (Methods are covered later) self-explanatory. For instance, consider the **First Script** example from previous
```C#
Notification.Show("Hello GTA V");
```
This code is self-explanatory, this will Show a notification in-game saying **Hello GTA V**. But don't spend too much time thinking about this, if you're learning to code, don't worry about writing too many comments, you're learning, so code however you please.

## Operators and Expressions 
Operators are used to perform operations on variables, such as addition, subtraction, multiplication, and division. C# supports a wide range of operators, including arithmetic, comparison, logical, and more. Here are some examples of common operators in C#:

### Arithmetic Operators:

**+**: Adds two values.  
```C#
int result = 5 + 10; // result is 15
```
**-**: Subtracts one value from another.  
```C#
int result = 10 - 5; // result is 5
```
*: Multiplies two values.  
```C#
int result = 5 * 10; // result is 50
```
**/**: Divides one value by another.  
```C#
int result = 10 / 5; // result is 2
```
**%**: Returns the remainder after dividing one value by another.  
```C#
int result = 10 % 3; // result is 1
```

### Comparison Operators
**==**: Returns true if two values are equal.  
```C#
bool result = 5 == 5; // result is true
```
```C#
bool result = 5 == 8; // result is false
```
**!=**: Returns true if two values are not equal. 
```C#
bool result = 5 != 10; // result is true  
```
```C#
bool result = 10 != 10; // result is false (10 is actually equal to 10)
```
**>**: Returns true if the left value is greater than the right value.  
```C#
bool result = 5 > 3; // result is true  
```
```C#
bool result = 5 > 6; // result is false
```
**<**: Returns true if the left value is less than the right value. 
```C#
bool result = 5 < 10; // result is true  
```
```C#
bool result = 15 < 10; // result is false
```
**>=**: Returns true if the left value is greater than or equal to the right value.
```C#
bool result = 5 >= 5; // result is true  
```
```C#
bool result = 8 >= 5; // result is true  
```
```C#
bool result = 3 >= 5; // result is false
```
**<=**: Returns true if the left value is less than or equal to the right value. 
```C#
bool result = 5 <= 10; // result is true  
```
```C#
bool result = 5 <= 5; // result is true  
```
```C#
bool result = 5 <= 2; // result is false
```  

### Logical Operators
**&&**: Returns true if both operands are true. 
```C#
bool result = (5 == 5) && (10 > 5); // result is true
```
**||**: Returns true if either operand is true.
```C#
bool result = (5 == 5) || (10 < 5); // result is true
```
**!**: Negates a boolean value.
```C#
bool result = !(5 == 5); // result is false
```
## Conditional Statements
Conditional statements are used to control the flow of your program based on certain conditions. The two most common types of conditional statements in C# are the if-else statement and the switch statement.

### if-else Statement
The if-else statement is used to execute a block of code if a condition is true, and another block of code if the condition is false.
```C#
int health = 80;

if (health >= 90)
{
    Notification.Show("Health is >= 90");
}
else if (health >= 80)
{
    Notification.Show("Health is >= 80"); // This is the one that will be executed.
}
else
{
    Notification.Show("Health is less than 80");
}
```

**Note**: You can have as many else if statements inside an if-code-block, and the **else** is the code that is being run when none of the conditions are met.

### Switch Statement
Just like the if-else statement, the Switch statement is a conditional statement. Both have their advantages and disadvantages, but you will see both being used in almost any piece of software.

```C#
int day = 3;

switch (day)
{
    case 1:
        Notification.Show("Monday");
        break;
    case 2:
        Notification.Show("Tuesday");
        break;
    case 3:
        Notification.Show("Wednesday"); // This is the one that will be executed.
        break;
    default: // The default is the same as the "else" - if the value of day doesn't match any of the cases, return the default state.
        Notification.Show("Invalid day");
        break;
}
```
By using conditional statements, you can control the flow of your program and make it respond to different conditions and inputs in the way that you want.

## Loops
Loops are used to repeat a block of code multiple times. C# supports three types of loops: for and for-each loops (Covered later), while loops and do-while loops.  

(I won't cover Do-While loops, never used them, probably never will, but if you want to learn about them - see [Iteration Statements - Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements) to get more information about loops)

### For Loop
The for loop is used to execute a block of code a specified number of times.

Open your **Class1** from your **First Script** and type the following
```C#
using System.Windows.Forms;
using GTA;
using GTA.UI;

namespace Nuclei
{
    public class Class1 : Script
    {
        public Class1()
        {
            KeyDown += OnKeyDown;
        }

        private void OnKeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyCode == Keys.T)
            {
                for (var i = 0; i < 10; i++)
                {
                    Notification.Show(i.ToString());
                }
            }
        }
    }
}
```  
Restart GTA 5 and press **T**  

Consider the below part
```C#
for (var i = 0; i < 10; i++)
{
    Notification.Show(i.ToString());
}
```
As you can see in the image below, it ran the code 10 times, starting at index 0, counting up 1 for each time.  

![image](https://user-images.githubusercontent.com/126190439/222923193-e47ce219-334a-454c-b34b-e1f01ae40678.png)

### While Loop
The while loop is used to execute a block of code as long as a condition is true.

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;

namespace Nuclei
{
    public class Class1 : Script
    {
        public Class1()
        {
            KeyDown += OnKeyDown;
        }

        private void OnKeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyCode == Keys.T)
            {
                int i = 0;

                while (i < 10)
                {
                    Notification.Show(i.ToString());
                    i++;
                }
            }
                
        }
    }
}
```
This would return the same result as the previous for loop.  

![image](https://user-images.githubusercontent.com/126190439/222923193-e47ce219-334a-454c-b34b-e1f01ae40678.png)  

Consider the below part
```C#
int i = 0;

while (i < 10)
{
    Notification.Show(i.ToString());
    i++;
}
```
We define i to be 0. Then we say: As long as i is less than 10, display the notification, and then increment (add 1) to i.