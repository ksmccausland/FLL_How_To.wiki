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
* pair - the slot to store the motor pair in (PAIR_1, PAIR_2, or PAIR_3)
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

```python
move(pair, steering, *velocity, *acceleration)
```

### ```move_for_degrees() - awaitable```

```python
move_for_degrees(pair, degrees, steering, *velocity, *stop, *acceleration, *deceleration) # awaitable
```

### ```move_for_time(pair, duration, steering, *velocity, *stop, *acceleration, *deceleration) - awaitable```
### ```move_tank(pair, lef_velocity, right_velocity, *acceleration)```
### ```move_tank_for_degrees(pair, degrees, left_velocity, right_velocity, *stop, *acceleration, deceleration) - awaitable```
### ```move_tank_for_time(pair, duration, left_velocity, right_velocity, *stop, *acceleration, deceleration) - awaitable```
### ```stop(pair, *stop)```

For all the above functions, pair will be our motor pair or for most FLL cases ```motor_pair.PAIR_1```.  Degrees and duration will be same as the motor functions from the previous section, namely the number of degrees for the motors to rotate or the time to keep rotating for in milliseconds (ms).  Note 1sec = 1000ms.  Stop, acceleration and deceleration are also the same as explained in the previous motor module and are also optional.  Remember for optional parameters we will need to specify the parameter name to assign a value:

```python
motor_pair.move_tank_for_degrees(motor_pair.PAIR_1, 400, 400, stop = motor.HOLD, acceleration = 1000)
```
