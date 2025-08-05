It’s a tradition when learning a new programming language to create a “Hello, World!” program. You’re going to write “Hello, World!” on the Light Matrix of the SPIKE Prime Hub. First, make sure your SPIKE Prime Hub is turned on and connected to the SPIKE App. Then follow these four steps:

1. Make sure the Code Editor is empty by deleting any existing code.

2. Press the Copy icon in the top right corner of the example below to copy the code.

```python
from hub import light_matrix

light_matrix.write('Hello, World!')
```

3. Paste your code into the Code Editor.

4. Press the Play button to run the program.

You should see the text “Hello, World!” scrolling across the Light Matrix.

Let’s look at the code line by line.

The first line _imports_ the light_matrix module _from_ the hub module, which controls the Light Matrix of the Hub. Think of it as the hub module being a book, and the light_matrix module is a chapter within that book.  After importing a module, you can use the various functions and data types within it.  So while there are other chapters with other functions and data types in the hub module/book, you're only importing the stuff within light_matrix.

The final line calls the write() function _from_ the light_matrix module to display “Hello, World!” on the Light Matrix.

## Define a Function
In the previous example, you used the write() function. _A function is a block of code that performs a task when you call it._ You define a function with the _def_ keyword, followed by the function name, parentheses, and a colon; all on the same line. The body of the function is under the function definition and each line within the function is indented.  All of this indented code below the function definition is what runs when you call the function. You call a function by writing the function name and parentheses.

The example below defines and calls the hello() function.  This function writes “Hello, World!” on the Light Matrix, and then calls the function once. Try to run the example code. Remember to first delete any existing code from the Code Editor, before you copy, paste, and run the code.

```python
from hub import light_matrix

def hello():
    light_matrix.write('Hello, World!')

hello()
```

## Add a Parameter
In the example above, the hello() function has no parameters, so it only writes “Hello World” on the Light Matrix each time you call it. To make it more dynamic, we'll add a parameter (ie variable) inside the parentheses of the function definition. The function's block of code can then use this parameter to do something different based on its value.

The example code below adds a parameter to the hello() function called _name_.  Inside the function block we've now changed the input for the write() fuction to: ```'Hello, ' + name + '!'```. Notice the + _operator_, which lets you add pieces of text together. Operators are some symbols you already know like ```+ - * /``` (plus, minus, multiply, divide) and more we'll cover later.  They allow you to change and alter data.  For example, if we say ```1 + 2``` we know that the ```+``` operator combines 1 and 2 to become 3.

Try running the example code. Don’t forget to delete any existing code from the Code Editor before you copy, paste, and run your new code.

```python
from hub import light_matrix

def hello(name):
    light_matrix.write('Hello, ' + name + '!')

hello('World')
```

You’ll see the text “Hello, World!” scrolling across the Light Matrix once again.

## String, Integer, and Float Data Types
In the hello() function above we created the parameter name.  Parameters or variables are used to store information in a program and it's important to know the different types.  Text is also known as a string, or type ```str```. It can be surrounded by either single (') or double (") straight quotation marks, but make sure you're using the same type around a given text string. In our example above we said ```'World'```, but we could have also said ```"World"```.

The two other main types of data store numbers.  Integers, or ```int``` in python, are whole numbers, including negatives, ie ```-2,-1,0,1,2,...```.  Float on the other hand, ```float``` in code, has a decimal value, ie ```-1.1, -0.5, 1.56```.  It's important to know that float require _significantly_ more processing power and should be avoided if possible.  We'll talk about ways to get around this later, but sometimes it can't be avoided...namely division.

Lastly you need to know that some functions won't work if they receive data as a type they are not expecting!  For example in our ```hello(name)``` function above, ```name``` is used by the ```light_matrix.write()``` function.  This function ONLY accepts string data, hence ```name``` can ONLY be a string value.  If we changed ```'World'``` to ```1```, our code will no longer work and we'll get an error displayed in the console.  We'll go over how to use the console later, but try running the code below.

```python
from hub import light_matrix

def hello(name):
    light_matrix.write('Hello, ' + name + '!')

hello(1)
```

## Challenge
Can you change the code so the Light Matix says your name instead of ```World```?