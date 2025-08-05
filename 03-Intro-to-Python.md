## Python Syntax
When learning a text programming language, the first step is to understand its syntax. This language syntax prescribes the rules for writing statements (lines of code), and how to indicate code blocks that consist of multiple statements.

In Python, each statement/line begins with a level of indentation and ends with a line break, ie new line. Indentation is the number of spaces before a statement. Lines with the same number of spaces have the same indentation level and belong to the same code block. The SPIKE App uses 4 spaces, tab once, for each indentation level.

You write code in the Code Editor, which has features to help you write it correctly. For example, when you start a new code block, like a function or if statement, the Editor indents the next line with four extra spaces. Also, it numbers each line to make it easier to navigate your code.

Syntax highlighting in the Code Editor shows comments, keywords, text, and numbers in different colors so the code is easier to read. The Spike prime app uses slightly different coloring than GitHub.  Copy the code below into the Spike prime app; the comment on the first line is green, the keywords print, if, and True are blue, the text 'LEGO' is magenta, and the number 123 is orange.  We'll learn more about each of these later.

```python
# This is a comment.
print('LEGO')
if True:
    print(123)
```

SPIKE Prime Modules
To control the SPIKE Prime Hub, sensors, and motors, you’ll need the SPIKE Prime modules. Modules are used to organize or group related code like a book in a library. There’s one module/book for each SPIKE Prime component, e.g., the motor module contains the code to control the motors. To use the functionality of a module, first import it with the import statement:

```python
import motor
```

You'll import the modules you need just once at the beginning of your Python program. See the SPIKE Prime Modules section of this User Guide for more on the modules and their functionality.

MicroPython
The SPIKE Prime Hub is a small computer called a microcontroller, which has limited memory and processing power. Since the full Python programming language would use too much memory, the Hub runs MicroPython, a highly optimized version of the Python language that can run on microcontrollers. The modules to control the SPIKE Prime Hub, sensors, and motors are also highly optimized by using optimized data types.

You’ve seen that the Code Editor shows text and numbers in different colors – because they’re different data types. Python further distinguishes between whole numbers and decimals. Whole numbers are also known as integers, or type int, which is optimized in MicroPython. Decimals use the unoptimized float type, so the SPIKE Prime modules avoid this data type. This means you should try to stick to whole numbers, or use different units to describe decimals. For half a second, you can use 500 milliseconds instead of 0.5 seconds.