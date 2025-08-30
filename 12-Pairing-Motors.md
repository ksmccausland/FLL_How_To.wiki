To drive your robot you'll need to move two motors together at the same time.  While you could write your own drive function, LEGO python provides a module called ```motor_pair``` to simplify this.  To use the ```motor_pair``` module we import it like so:

```python
import motor_pair
```

We will also need to create a motor pair or tell the robot which two motors/ports are the drive motors.  To do this we have the following two functions.  You are allowed to create up to 3 pairs on a robot, each will have it's own value.  During a ```pair()``` call we'll need to specify the value of the one we're creating.  Since FLL we'll typically just use one pair of motors for driving, we'll use the first one, which can be called from the ```motor_pair``` module as ```motor_pair.PAIR_1```; see example code below.  For the ```pair()``` function, after saying which pair we're creating, we then need to specify which port is for the right and left motors.  We do that using the ```port``` module, again see example code below; remember we'll need to import the ```port``` module if we use it.  We can also use the ```unpair()``` function to undo a pair, but you're unlikely to use this in FLL.

### ```pair()```
Function that joins two motors together to form a motor pair, thus allowing you to use ```motor_pair``` functions on them. 
```python
pair(pair, left_motor, right)
```
* pair - the slot to store the motor pair in (PAIR_1, PAIR_2, or PAIR_3)
* left_motor - ```port``` of the left motor in the pair
* right_motor - ```port``` of the right motor in the pair
```python
# Example
motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)
```

### ```unpair()```
Function that will unpair a set of motors from a ```motor_pair```.
```python
unpair(pair)
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
```python
# Example
motor_pair.unpair(motor_pair.PAIR_1)
```

Using the below code you can create a motor pair:
```python
import motor_pair
from hub import port

# code to pair to motors to motor pair value 1 with left motor plugged into port A and right motor in port B
motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)
```

With two motors in a pair we then get access to the following functions:

### ```move()```
Function that will start a motor pair moving at ```velocity``` with ```acceleration``` until a new command is given.
```python
move(pair, steering, *velocity=360, *acceleration=1000)
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
* steering - how much to offset motor speeds by; will create a turn if not 0 (-100 to 100)
* velocity - speed of the motors in degrees/second
* acceleration - how fast to get to velocity (1-10000)
```python
# Example: drive straight
motor_pair.move(motor_pair.PAIR_1, 0, velocity=500)
```
```python
# Example: drive with slight turn to left
motor_pair.move(motor_pair.PAIR_1, -20, velocity=400)
```

### ```move_for_degrees() - awaitable```
Move a motor pair at a constant speed ```velocity``` for a specified amount of ```degrees```.
```python
move_for_degrees(pair, degrees, steering, *velocity=360, *stop=motor.BRAKE, *acceleration=1000, *deceleration=1000) # awaitable
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
* degrees - number of degrees the motor will turn
* steering - how much to offset motor speeds by; will create a turn if not 0 (-100 to 100)
* veloctiy - speed of the motors in degrees/second
* stop - what the motor should do after function completion (motor.BRAKE, motor.COAST, motor.CONTINUE, motor.HOLD)
* acceleration - how fast to get from 0 speed to ```velocity``` (1-10000)
* deceleration - how fast to get from ```velocity``` to 0 speed (1-10000)
```python
# Example: drive straight forward for 360 degrees
motor_pair.move_for_degrees(motor_pair.PAIR_1, 360, 0, velocity=500)
```
```python
# Example: code to wait for robot to drive straight forward for 720 degrees and hold on stop
await motor_pair.move_for_degrees(motor_pair.PAIR_1, 720, 0, velocity=500, stop=motor.HOLD)
```

### ```move_for_time() - awaitable```
Move a motor pair at a constant speed ```velocity``` for the specified number of milliseconds in ```duration```.
```python
move_for_time(pair, duration, steering, *velocity, *stop, *acceleration, *deceleration) # awaitable
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
* duration - number of milliseconds the motor will turn for
* steering - how much to offset motor speeds by; will create a turn if not 0 (-100 to 100)
* veloctiy - speed of the motors in degrees/second
* stop - what the motor should do after function completion (motor.BRAKE, motor.COAST, motor.CONTINUE, motor.HOLD)
* acceleration - how fast to get from 0 speed to ```velocity``` (1-10000)
* deceleration - how fast to get from ```velocity``` to 0 speed (1-10000)
```python
# Example: drive straight forward for 1 second and hold position on stop
motor_pair.move_for_time(motor_pair.PAIR_1, 1000, 0, velocity=500, stop=motor.HOLD)
```
```python
# Example: code to wait for drive forward with slight turn right for 5 seconds
await motor_pair.move_for_time(motor_pair.PAIR_1, 5000, 10, velocity=500)
```

### ```move_tank()```
Function that allows the robot to drive the left and right motors of a motor pair at different velocities.
```python
move_tank(pair, left_velocity, right_velocity, *acceleration)
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
* left_veloctiy - speed of the left motor in degrees/second
* right_veloctiy - speed of the right motor in degrees/second
* acceleration - how fast to get from 0 speed to ```velocity``` (1-10000)
```python
# Example: drive straight forward with speed 500
motor_pair.move_tank(motor_pair.PAIR_1, 500, 500)
```

### ```move_tank_for_degrees() - awaitable```
Function that performs a tank drive, left and right speed declared seperately, of the robot for ```degrees```.
```python
move_tank_for_degrees(pair, degrees, left_velocity, right_velocity, *stop, *acceleration, deceleration) # awaitable
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
* degrees - number of degrees the motor will turn
* left_veloctiy - speed of the left motor in degrees/second
* right_veloctiy - speed of the right motor in degrees/second
* stop - what the motor should do after function completion (motor.BRAKE, motor.COAST, motor.CONTINUE, motor.HOLD)
* acceleration - how fast to get from 0 speed to ```velocity``` (1-10000)
* deceleration - how fast to get from ```velocity``` to 0 speed (1-10000)
```python
# Example: drive straight forward (left and right motor same speed) for 360 degrees and hold position on stop
motor_pair.move_tank_for_degrees(motor_pair.PAIR_1, 360, 500, 500, stop=motor.HOLD)
```
```python
# Example: program to wait for robot to drive stright for 720 degrees
await motor_pair.move_tank_for_degrees(motor_pair.PAIR_1, 720, 400, 400)
```

### ```move_tank_for_time() - awaitable```
Function that performs a tank drive, left and right speed declared seperately, of the robot for amount of time in milliseconds specified in ```duration```.
```python
move_tank_for_time(pair, duration, left_velocity, right_velocity, *stop, *acceleration, deceleration) # awaitable
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
* duration - amount of time to move for in milliseconds
* left_veloctiy - speed of the left motor in degrees/second
* right_veloctiy - speed of the right motor in degrees/second
* stop - what the motor should do after function completion (motor.BRAKE, motor.COAST, motor.CONTINUE, motor.HOLD)
* acceleration - how fast to get from 0 speed to ```velocity``` (1-10000)
* deceleration - how fast to get from ```velocity``` to 0 speed (1-10000)
```python
# Example: move straight forward (left and right motors speeds equal) for 10 seconds and hold on stop
motor_pair.move_tank_for_time(motor_pair.PAIR_1, 10000, 500, 500, stop=motor.HOLD)
```

### ```stop()```
```python
stop(pair, *stop)
```
* pair - the ```motor_pair``` slot of the pair (PAIR_1, PAIR_2, or PAIR_3)
* stop - what the motor should do after function completion (motor.BRAKE, motor.COAST, motor.CONTINUE, motor.HOLD)