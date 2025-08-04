Sometimes, you find yourself writing the same number again and again. For example, the motor commands in the previous chapter ran for the same number of degrees at the same velocity each time. In cases like this, using variables makes changing multiple commands easier.

You create a variable by writing the variable name, followed by a single ```=``` sign, and the initial value for the variable. If you want to change the value of an existing variable, you use the exact same format to assign a new value to it.

Connect motors to ports A and B and try the program below.

```python
import motor
import runloop
from hub import port

async def main():
    # Create a variable `velocity` with a value of 720.
    velocity = 720

    # Run two motors on ports A and B for 360 degrees.
    # Use the value of the `velocity` variable for the motor velocity.
    await motor.run_for_degrees(port.A, 360, velocity)
    await motor.run_for_degrees(port.B, 360, velocity)

runloop.run(main())
```

As in the previous chapter, you’ll see both motors run 360 degrees (one rotation) at 720 degrees per second, one at a time. The example here creates a variable called ```velocity``` and uses it in the ```run_for_degrees()``` function calls. Because we used a variable, it’s easy to change the motor velocity for all the motor commands. Try changing the value of the velocity variable and run the program again.

## Variable Scope
It’s important to understand that it matters _where_ a variable is created. When you create a variable inside a function, it’s only available to that function. This is called a _local variable_. If you want to use a variable across different functions in your program, you must create the variable outside the functions, for example underneath your import statements. This is called a _global variable_.

```python
import motor
import runloop
from hub import port

# Create a global variable `velocity` with a value of 720.
velocity = 720

async def main():
    # Create a local variable `degrees` with a value of 360.
    degrees = 360

    # Run two motors on ports A and B.
    # Use the value of the `degrees` variable for the number of degrees.
    # Use the value of the `velocity` variable for the motor velocity.
    await motor.run_for_degrees(port.A, degrees, velocity)
    await motor.run_for_degrees(port.B, degrees, velocity)

runloop.run(main())
```

Once again, you’ll see both motors run 360 degrees (one rotation) at 720 degrees per second, one at a time. This time the ```velocity``` variable has global scope and a new ```degrees``` variable has local scope. You can use the global velocity variable both inside and outside of the ```main() function```, but you can only use the local ```degrees``` variable inside the ```main()``` function where it is defined.

It can be tempting to define all your variables at the top of your program so they have global scope, because then you can conveniently use them in your whole program. However, this also means that the value of those variables can be changed from anywhere in your program, with undesired side effects. Instead, tightly scope your variables, so only the parts of your program that need to use and change them have access.

## Variables in Loops
In Python, the simplest way to repeat some code a number of times is to use a ```for``` loop with the built-in ```range()``` function. For example, to repeat something four times, you write ``for i in range(4):``` followed by the code you want to run four times in an indented block underneath. You can think of ```range(4)``` as the _tuple_ ```(0, 1, 2, 3)```. Tuples and lists such as [1, 2, 3] are _iterables_, meaning they contain a series of values that can be stepped to one after another. The ```for``` loop takes an iterable, and steps through each of its values until it reaches the end.

When a ```for``` loop iterates over a tuple or list, it changes the value of a local variable on each iteration. So far, you’ve explicitly created variables and assigned them a value using the ```=``` sign. In a ```for``` loop, the name of the local variable is defined after the ```for``` keyword, in this case ```i```. Each time the loop runs, the value of this local variable ```i``` changes. It will be ```0``` the first time the loop runs and ```3``` the last time it runs, corresponding to the values in ```(0, 1, 2, 3)```.

The next example uses a ```for``` loop to change the global ```velocity``` variable four times to run the motor on port A with a different velocity each time. To enable changing the global variable ```velocity``` in the local context of the ```main()``` function, you need to use the global keyword before ```velocity``` at the start of the function body.

```python
import motor
import runloop
from hub import port

# Create a global variable `velocity` with a value of 450.
velocity = 450

async def main():
    # Use the `global` keyword to enable changing `velocity` here.
    global velocity

    # Create a local variable `degrees` with a value of 360.
    degrees = 360

    # The `for` loop creates a local variable `i` and repeats 4 times.
    # The values of the `i` variable are 0, 1, 2, and 3.
    for i in range(4):
        # Change the global variable `velocity` by adding `i`*90 each time.
        # The values of the `velocity` variable are 450, 540, 720, and 990.
        velocity = velocity + i*90
        await motor.run_for_degrees(port.A, degrees, velocity)

    # The value of the `velocity` variable outside the `for` loop is 990.
    await motor.run_for_degrees(port.B, degrees, velocity)

runloop.run(main())
```

Run the example code. You’ll see the motor on port A run 360 degrees four times, at four different velocities, faster each time. The final time, the motor on port B runs 360 degrees at 990 degrees per second.

## Challenge
Can you change the code so the motor on port A runs a different number of degrees each time?