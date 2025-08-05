You’ve used the sensor value to control a motor directly, but it’s also possible to change the flow of the program using sensor conditions and an ```if``` statement. The ```if``` statement is an essential part of programming and the simplest way to control the flow of your program.

You create an ```if``` statement by writing if followed by a logical expression and a colon. Logical expressions are basically yes / no questions, such as “Is the color red?” or “Is the button pressed?” If the answer to the question is “yes,” the expression is evaluated to be ```True``` and otherwise it is ```False```. These are the two Boolean values used in Python, and are of type ```bool```. All the lines of code with the same indentation level after the ```if``` statement are part of the code block that runs if the expression is ```True```.

For an example, connect a Color Sensor to port A and run the program below.

```python
from hub import port, sound
import color
import color_sensor
import runloop

async def main():
    while True:
        # Check if the red color is detected.
        if color_sensor.color(port.A) == color.RED:
            # If red is detected start a very long beep.
            sound.beep(440, 1000000, 100)
            # Pause the program while red is detected.
            while color_sensor.color(port.A) == color.RED:
                await runloop.sleep_ms(1)
            # Stop the sound when red is no longer detected.
            sound.stop()

runloop.run(main())
```

Wave a red LEGO® brick in front of the Color Sensor while the program is running. You’ll hear a beep when the red color is detected, which stops when the red color is no longer detected. The example uses an ```if``` statement to check if the color detected by the Color Sensor is red. It does this using the equality operator ```==``` with the Color Sensor color value on the left and the ```color.RED``` constant on the right. (Note that there are two = signs vs. the single = sign you used to assign values to variables.) If the Color Sensor color value is the same as the ```color.RED``` constant, the condition is ```True``` and the code block after the ```if``` statement runs.

It’s important to wrap the code in a ```while True:``` loop. Otherwise, the Color Sensor only checks the color for a split second when the program starts. So far, you used the ```while``` loop with the ```True``` constant to repeat code forever. You can also use the ```while``` loop with a logical expression to repeat code only as long as that expression evaluates to ```True```. The example above uses the same condition as the ```if``` statement in the inner while loop, to continue playing the beep while the red color is detected. When the condition is no longer ```True```, the Hub exits the ```while``` loop and runs the next line of code to stop the sound.

Inside the inner ```while``` loop, notice the ```sleep_ms()``` function from the ```runloop``` module. This function pauses the ```main()``` coroutine for a number of milliseconds in a non-blocking way. Because it uses the ```await``` keyword, other tasks can run while that coroutine is paused. In the example, the pause is one millisecond. This may seem like very little time, but it’s enough for the Hub to run many coroutines concurrently. The ```sleep_ms()``` function from the ```time``` module, which you used in earlier chapters, pauses the program in a blocking way. This means that it pauses the entire program and not just the code block where you call it.

## What Else?
You can add more than one condition by extending the ```if``` statement with an ```elif``` statement that checks another condition. You can add as many of these as you need, and they follow the same syntax as the ```if``` statement. The ```elif``` should be on the same indentation level as the first ```if``` statement, and the ```elif``` keyword is followed by a logical expression and a colon. Indent the next line(s) of code that should run when this condition is ```True```.

Sometimes, none of the conditions in the ```if``` and ```elif``` statements are ```True```. In this case, you can run some code by adding an ```else``` statement without any condition. This runs when all the previous conditions are ```False```.

For example, the program below adds an ```elif``` and ```else``` statement to also beep if the left button is pressed.

```python
from hub import button, port, sound
import color
import color_sensor
import runloop

# This function returns `True` if the Color Sensor detects red.
def red_detected():
    return color_sensor.color(port.A) == color.RED

# This function returns `True` if the left button is pressed.
def left_pressed():
    return button.pressed(button.LEFT) > 0

async def main():
    while True:
        if red_detected():
            # If red is detected start a very long beep.
            sound.beep(440, 1000000, 100)
            # Wait until red is no longer detected.
            while red_detected():
                await runloop.sleep_ms(1)
        elif left_pressed():
            # If the left button is pressed make a short beep.
            sound.beep(880, 200, 100)
            # Wait until the left button is released.
            while left_pressed():
                await runloop.sleep_ms(1)
        else:
            # Otherwise, stop the sound.
            sound.stop()

runloop.run(main())
```

Wave a red LEGO brick in front of the Color Sensor and press the left button on the Hub while the program is running. You’ll hear a beep for as long as the red color is detected, and a short beep each time the left button is pressed.

The example defines two functions to do the logic tests and return the result. The ```red_detected()``` function checks if the color detected by the Color Sensor is red and returns the result ```True``` or ```False```. The ```left_pressed()``` function uses the ```pressed()``` function from the ```hub.button``` module and uses the ```>``` operator to check if the value is greater than 0 and returns the result.

The code in the ```if``` statement here is largely the same as the first example, but now it uses the ```red_detected()``` function in two places instead of repeating the condition for the ```if``` and ```while``` statements. The ```elif``` statement uses the ```left_pressed()``` function to check if the left button on the Hub is pressed for more than 0 milliseconds.

Note that the ```elif``` statement only runs when the condition of the first ```if``` statement is ```False```. Therefore, pressing the button while the Color Sensor detects something red has no effect. You should carefully consider the order of your ```if``` and ```elif``` conditions and check the most important ones first. The ```else``` statement stops the sound if neither condition is ```True```.

## Multiple Conditions
When you use ```if```/```elif```/```else``` statements to test for multiple conditions, only one of the blocks will run. These conditions are mutually exclusive. You’ve seen that while the color red was detected, pressing the left button had no effect. To truly check multiple conditions, you must check them at the same time. Like adding several stacks of Word Blocks, in Python you can run multiple coroutines with the ```run()``` function from the ```runloop``` module. Until now, you’ve called it with the ```main()``` coroutine as its only argument, but it’s possible to pass multiple coroutines as comma-separated arguments.

For example, the program below divides the code that checks the detected color and the pressed button into two coroutines. The ```run()``` function on the final line of code starts both coroutines at the same time.

```python
from hub import button, port, sound
import color
import color_sensor
import runloop

# This function returns `True` if the Color Sensor detects red.
def red_detected():
    return color_sensor.color(port.A) == color.RED

# This function returns `True` if the left button is pressed.
def left_pressed():
    return button.pressed(button.LEFT) > 0

# This coroutine continuously checks if the Color Sensor detects red.
async def check_color():
    while True:
        # Wait until red is detected.
        while not red_detected():
            await runloop.sleep_ms(1)
        # When it's detected start a very long beep.
        sound.beep(440, 1000000, 100)
        # Wait until red is no longer detected.
        while red_detected():
            await runloop.sleep_ms(1)
        # When red is no longer detected stop the sound.
        sound.stop()

# This coroutine continuously checks if the left button is pressed.
async def check_button():
    while True:
        # Wait until the left button is pressed.
        while not left_pressed():
            await runloop.sleep_ms(1)
        # When it's pressed make a short beep.
        sound.beep(880, 200, 100)
        # Wait until the left button is released.
        while left_pressed():
            await runloop.sleep_ms(1)

# Run both coroutines.
runloop.run(check_color(), check_button())
```

Wave a red LEGO brick in front of the Color Sensor and press the left button on the Hub while the program is running. Like before, you’ll hear a beep for as long as the red color is detected, and a short beep each time the left button is pressed. This time, it’s possible to press the left button and hear a beep while the red color is detected because both functions run at the same time.

When you create your own coroutines, remember that:

* Your coroutines should at least ```await``` one command.
* When you use a tight ```while``` loop, use ```await runloop.sleep_ms(1)``` inside the loop to give other coroutines a chance to start and run.

## Challenge
Can you change the code to detect a different color than red?