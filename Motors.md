Now that you have a basic understanding of Python code lets start applying it with more focus, starting with motors.  The goal of these following sections is to be a quick reference guide for you to refer back to and borrow code examples from.

To run a motor we'll need to first ```import``` the ```motor``` module and the ```port``` module.  Remember the ```port``` module is under the ```hub``` module so we'll use the ```from hub import port``` statement.  You will need BOTH of these import statements at the top of any programs you create which use a motor.

```python
import motor
from hub import port
```

Within the ```motor``` module we have the following basic run functions available:
* ```run(port, velocity, *acceleration)```
* ```run_for_degrees(port, velocity, *stop, *acceleration, *deceleration)```
* ```run_for_time(port, duration, velocity, *stop, *acceleration, *deceleration)```
* ```stop(port, *stop)```

For the above functions ```port``` is where the motor is plugged into the hub and in the form ```port.A```, ```port.B```, etc...  Velocity will be the speed at which the motor rotates in degrees per second (deg/sec); so a speed value of 360 means the motor will complete 1 rotation in 360 seconds.

```python
import motor
from hub import port

# run
run(port.A

Keep in mind that motors are capable of the following speeds:
* Small motor: 660
* Medium motor: 1110
* Large motor: 1050