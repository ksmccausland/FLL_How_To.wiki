It’s a tradition when learning a new programming language to create a “Hello, World!” program. You’re going to write “Hello, World!” on the Light Matrix of the SPIKE Prime Hub. First, make sure your SPIKE Prime Hub is turned on and connected to the SPIKE App. Then follow these four steps:

###   1 Make sure the Code Editor is empty by deleting any existing code.

###   2 Press the Copy icon in the top right corner of the example below to copy the code.

```python
from hub import light_matrix

light_matrix.write('Hello, World!')
```

###   3 Paste your code into the Code Editor.

###   4 Press the Play button to run the program.

You should see the text “Hello, World!” scrolling across the Light Matrix.

Let’s look at the code line by line.

The first line _imports_ the light_matrix module _from_ the hub module, which controls the Light Matrix of the Hub. Think of it as the hub module being a book, and the light_matrix module is a chapter within that book.  After importing a module, you can use its various functions.  So while there are other chapters with other functions and data types in the hub module/book, you're only importing the stuff within light_matrix.

The final line calls the write() function from the light_matrix module to write “Hello, World!” on the Light Matrix.

## Define a Function
In the previous example, you used the write() function. _A function is a block of code that performs a task when you call it._ You define a function with the _def_ keyword, followed by the function name, parentheses, and a colon. The body of the function is under the function definition and indented.  It contains all the code that runs when you call the function. You call a function by writing the function name and parentheses.

The example below defines and calls the hello() function.  This function writes “Hello, World!” on the Light Matrix, and then calls the function once. Try to run the example code. Remember to first delete any existing code from the Code Editor, before you copy, paste, and run the code.

```python
from hub import light_matrix

def hello():
    light_matrix.write('Hello, World!')

hello()
```

## Add a Parameter
In the example above, the hello() function has no parameters, so it writes “Hello World” on the Light Matrix each time you call it. To make it more dynamic, add a parameter name inside the parentheses of the function definition. The code block in the function body can then use this parameter to do something different based on its value. An example of this is the write() function, which has one required parameter: the text to write on the Light Matrix.

The example below adds a name parameter to the hello() function, which then writes 'Hello, ' + name + '!' on the Light Matrix. Notice the + operator, which lets you add pieces of text together. Text is also known as a string, or type str. It is surrounded by either single (') or double (") straight quotation marks, using the same type around a given text string. The updated hello() function has one required parameter of type str, so you can pass the string 'World' as an argument when you call it to write “Hello, World!” on the Light Matrix.

Try running the example code. Don’t forget to delete any existing code from the Code Editor before you copy, paste, and run your new code.


from hub import light_matrix

def hello(name):
    light_matrix.write('Hello, ' + name + '!')

hello('World')
You’ll see the text “Hello, World!” scrolling across the Light Matrix once again.