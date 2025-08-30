Now that you have a basic understanding of Python code lets start applying it with more focus, starting with motors.  The goal of these following sections is to be a quick reference guide for you to refer back to and borrow code examples from.

To run a motor we'll need to first ```import``` the ```motor``` and ```port``` module.  Remember the ```port``` module is under the ```hub``` module so we'll use the ```from hub import port``` statement.  You will need BOTH of these import statements at the top of any programs you create which use a motor.

```python
import motor
from hub import port
```

Within the ```motor``` module we have the following functions available to cause the motor to rotate:

### ```run()```
Function that will start spinning the motor plugged into ```port``` at constant speed ```velocity```.  Acceleration is optional with default value of 1000.

```python
motor.run(port, velocity, *acceleration=1000)
```
* port - the port into which the motor is plugged
* velocity - speed at which the motor will rotate in degrees/second (range depends on motor, see below)
* acceleration - how quickly the motor will take to go from 0 to velocity (range 1-10000)

```python
# example 1
motor.run(port.A, 500)
```
```python
# example 2
motor.run(port.A, 400, acceleration=250)
```

### ```run_for_degrees() - awaitable```
Spin the motor in ```port``` for the specified number of ```degrees``` at constant speed ```velocity```.  Optional to provide what motor should do upon completion via ```stop``` parameter and how fast to accelerate and decelerate.  Function can use the ```await``` call to wait for it to complete before running next.

```python
motor.run_for_degrees(port, degrees, velocity, *stop=motor.BRAKE, *acceleration=1000, *deceleration=1000) # awaitable
```
* port - the port into which the motor is plugged
* degrees - number of degrees the motor will turn
* velocity - speed at which the motor will rotate in degrees/second (range depends on motor, see below)
* stop - what the motor should do after function completion
* acceleration - how quickly the motor will take to go from 0 to velocity (range 1-10000)
* deceleration - how quickly the motor will take to go from 0 to velocity (range 1-10000)
```python
# Example 1
motor.run_for_degrees(port.A, 360, 500)
```
```python
# Example 2 
motor.run_for_degrees(port.A, 720, 500, stop=motor.HOLD)
```
```python
# Example 3
await motor.run_for_degrees(port.A, 360, 500)
```

### ```run_for_time() - awaitable```
Spin the motor in ```port``` for the specified amount of time in milliseconds as ```duration``` at constant speed ```velocity```.  Optional to provide what motor should do upon completion via ```stop``` parameter and how fast to accelerate and decelerate.  Function can use the ```await``` call to wait for it to complete before running next.

```python
motor.run_for_time(port, duration, velocity, *stop=motor.BRAKE, *acceleration=1000, *deceleration=1000) # awaitable
```
* port - the port into which the motor is plugged
* duration - amount of time the motor will rotate for in milliseconds
* velocity - speed at which the motor will rotate in degrees/second (range depends on motor, see below)
* stop - what the motor should do after function completion
* acceleration - how quickly the motor will take to go from 0 to velocity (range 1-10000)
* deceleration - how quickly the motor will take to go from 0 to velocity (range 1-10000)
```python
# Example 1: spin for 1 second (1000ms)
motor.run_for_time(port.A, 1000, 500)
```
```python
# Example 2: spin for 5 seconds (5000ms)
motor.run_for_time(port.A, 5000, 500, stop=motor.BRAKE)
```
```python
# Example 3: wait for motor to spin for 1sec before continuing code
await motor.run_for_time(port.A, 1000, 500)
```

### ```stop()```
Stop motion of the motor connected to ```port```.  Optional to provide what motor should do upon completion via ```stop``` parameter. 

```python
stop(port, *stop)
```
* port - the port into which the motor is plugged
* stop - what the motor should do after function completion
```python
# Example 1
motor.stop(port.A)
```
```python
# Example 2
motor.stop(port.A, stop=motor.COAST)
```

The two main functions you'll likely use most are ```motor.run_for_degrees()``` and ```motor.run_for_time()```.  In FLL the main reason to use ```run_for_time()``` is if you anticipate the motor stalling, ie being stopped by what it's interacting with.  Let's imagine you set a motor with an arm on it to spin 360 degrees, but before the motor reaches 360 the arm runs into a wall!  If the motor can no longer spin, ie it has stalled, then the function cannot complete and your program may become stuck at that line!  For cases where this is a possibility it is better to use ```run_for_time()```.  That way, if you motor does stall, the program will still continue on after the time has completed.  And while the above two functions are simple on their own, when creating your own functions you'll likely use the ```run()``` and ```stop()``` functions to have a motor run until a condition is met.

### Motor Parameters
When defining velocities of motors it's important to keep in mind that each different motor has a _max_ speed listed below:

* Small motor: 660
* Medium motor: 1110
* Large motor: 1050

Parameters without the ```*``` must have a value/input for the function to work.  The parameters with ```*``` at the beginning are optional, and if used will need to be named, ie ```run(port.A, 360, acceleration=10000)```.  If these parameters are not defined during the function call they will each get a default value.  ```acceleration``` and ```deceleration``` default to 1000 and can have a value from 1-10000.  Default acceleration will likely be good for most motor applications.  The last parameter to discuss is ```stop```.  This parameter tells a motor what state to go into when the function ends.  ```stop``` can have one of the following values: 

* ```motor.BRAKE```: the motor will resist additional motion, but can still be turned
* ```motor.COAST```: the motor will not resist motion and will be easiest to move
* ```motor.CONTINUE```: motor will not stop and will continue to run at velocity until stopped by another function call
* ```motor.HOLD```: motor will actively hold it's position and if moved will try to return to stopped position

The following program will allow you to check what each of these ```stop``` conditions do to our robot's wheels.  When the program runs you can toggle between the different modes by pushing the left and right buttons on the hub.  When you push the button the light matrix will display what ```stop``` mode the motor is in, the wheel will spin 90 degrees, and the ```stop``` mode will then activate.  After the wheel has moved, try to spin the wheel by hand.  You should notice that in ```BRAKE``` the motor is difficult to spin compared to ```COAST```, but can still be spun.  ```CONTINUE``` the motor doesn't stop until you push a button, which executes the next function, and ```HOLD``` the motor is very difficult to move and even if it does, it will return back to it's hold position.  _NOTE_ that if you are able to move the motor too far from the initial ```HOLD``` position it will release and default to brake.

```python
import motor
from hub import port, button, light_matrix, sound
import runloop

VELOCITY = 300
TURN = 90

step = 0

# motor will spin 90 degrees and then apply the stop condition corresponding to the step value
def motor_test(step):
    # brake
    if step == 0:
        light_matrix.write("Brake")
        motor.run_for_degrees(port.A, TURN, VELOCITY, stop=motor.BRAKE)
    # coast
    elif step == 1:
        light_matrix.write("Coast")
        motor.run_for_degrees(port.A, TURN, VELOCITY, stop=motor.COAST)
    # continue
    elif step == 2:
        light_matrix.write("Continue")
        motor.run_for_degrees(port.A, TURN, VELOCITY, stop=motor.CONTINUE)
    # hold
    elif step == 3:
        light_matrix.write("Hold")
        motor.run_for_degrees(port.A, TURN, VELOCITY, stop=motor.HOLD)

# This function returns `True` if the left button is pressed.
def left_pressed():
    return button.pressed(button.LEFT) > 0

# This function returns `True` if the right button is pressed.
def right_pressed():
    return button.pressed(button.RIGHT) > 0

# This coroutine continuously checks if the left button is pressed.
async def check_button_left():
    global step

    while True:
        # Wait until the left button is pressed.
        while not left_pressed():
            await runloop.sleep_ms(1)

        # When it's pressed make a short beep and increase step by 1
        sound.beep(880, 200, 100)
        step = step + 1
        if step > 3:
            step = 0
        print(step)
        motor_test(step)

        # Wait until the left button is released.
        while left_pressed():
            await runloop.sleep_ms(1)

# This coroutine continuously checks if the right button is pressed.
async def check_button_right():
    global step

    while True:
        # Wait until the left button is pressed.
        while not right_pressed():
            await runloop.sleep_ms(1)

        # When it's pressed make a short beep and increase step by 1
        sound.beep(880, 200, 100)
        step = step - 1
        if step < 0:
            step = 3
        print(step)
        motor_test(step)

        # Wait until the left button is released.
        while right_pressed():
            await runloop.sleep_ms(1)

runloop.run(check_button_left(), check_button_right())
```

There's two other functions that can be useful when using motors for FLL.  The LEGO Spike Prime motors are a type of motor called a servo, meaning that the motor knows what it's current position is.  By using the following functions we can either have the motor tell us it's current position, or _we_ can tell the motor what we want it's current position to be.

### ```relative_position()```
Function that will return the relative position of the motor.

```python
motor.relative_position(port)
```
* port - the port into which the motor is plugged
```python
# Example
motor.relative_position(port.A)
```

### ```reset_relative_position()```
Function that will change the motor's relative position to whatever is specified in the ```position``` parameter.

```python
motor.reset_relative_position(port, position)
```
* port - the port into which the motor is plugged
* position - value to wish to set the motor's current position to
```python
# Example
motor.reset_relative_position(port.A, 0)
```