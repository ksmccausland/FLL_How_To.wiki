You’re ready to connect and use the motors. Connect a motor to port A and try the program below.

```python
import motor
from hub import port

# Run a motor on port A for 360 degrees at 720 degrees per second.
motor.run_for_degrees(port.A, 360, 720)
```

You should see the motor run 360 degrees (one complete rotation) at 720 degrees (two rotations) per second.

Let’s examine the code line by line.

The first line imports the ```motor``` module.  That gives us access to all the functions that control the motors.

The second line imports ```port``` from the ```hub``` module, which holds the value for each port. You write ```port.A``` for port A, ```port.B``` for port B, and so on to specify the port(s) you want.

The final line calls the ```run_for_degrees()``` function, which has three parameters, each separated by a ```,```:

* The first parameter specifies which motor to run, using the port value; in this case ```port.A```.
* The second parameter specifies the number of degrees to run; we want to spin ```360```degrees.
* The third parameter specifies at what velocity to run the motor, in degrees per second; ```720```.

## Multiple Motors
Now let's connect a second motor to port B and try the program below.

```python
import motor
from hub import port

# Run two motors on ports A and B for 360 degrees at 720 degrees per second.
# The motors run at the same time.
motor.run_for_degrees(port.A, 360, 720)
motor.run_for_degrees(port.B, 360, 720)
```

Notice that both motors run for 360 degrees (one rotation) at 720 degrees per second, starting and ending at the same time. Since the two motor statements are on separate lines, you might expect them to run one by one like with blocks. However, they run at the same time because the ```run_for_degrees()``` is an _awaitable_ function. That means you _can_ wait for it to complete, but you don’t _have_ to. By default, the program immediately runs the next line of code while the previous line's awaitable code runs to completion in the background. This makes it possible to run multiple commands at the same time!

## Run Loop, Async, and Await
To effectively use awaitable code with the flexibility to run commands either concurrently or sequentially, you must run your code in an _asynchronous function_ using a run loop. The ```runloop``` module controls the run loop on the Hub, and lets you run asynchronous functions with its run() function. An asynchronous function, also known as a coroutine, is an awaitable that uses the ```async``` keyword before the function definition. The convention is to name the coroutine containing your main program ```main()```. The code below shows the general structure of a program using a run loop.

```python
import runloop

async def main():
    # Write your program here.

runloop.run(main())
```

In the body of a coroutine, you can use the ```await``` keyword before calling an _awaitable command_. This pauses the coroutine until the command completes. Without the keyword, the program immediately continues to the next line of code in the coroutine. You can still use regular (not awaitable) code inside the coroutine. However, doing so will always pause or block the whole program until the command completes.

The program below defines the ```main()``` coroutine, which uses the ```await``` keyword before the two ```run_for_degrees()``` function calls. It uses the ```run()``` function from the ```runloop``` module to run the ```main()``` coroutine on the final line of code.

```python
import motor
import runloop
from hub import port

async def main():
    # Run two motors on ports A and B for 360 degrees at 720 degrees per second.
    # The motors run after each other.
    await motor.run_for_degrees(port.A, 360, 720)
    await motor.run_for_degrees(port.B, 360, 720)

runloop.run(main())
```

Try the sample code. You should see that both motors run 360 degrees (one rotation) at 720 degrees per second, one at a time.

## Challenge
Can you change the code to run both motors at the same time again?