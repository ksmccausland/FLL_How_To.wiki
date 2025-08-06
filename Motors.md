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

For the above functions the ```port``` parameter is where the motor is plugged into the hub and in the form ```port.A```, ```port.B```, etc...  Velocity will be the speed at which the motor rotates in degrees per second (deg/sec).  Parameters without the ```*``` must have a value/input for the function to work.  The parameters with ```*``` at the beginning are optional, and if used will need to be named, ie ```run(port.A, 360, acceleration=10000)```.  If these parameters are not defined during the function call they will each get a default value.  ```acceleration``` and ```deceleration``` default to 1000 and can have a value from 1-10000.  Default acceleration will likely be good for most motor applications.  The last parameter to discuss is ```stop```.  This parameter tells a motor what state to go into when the function ends.  ```stop``` can have one of the following values: 

* ```motor.BRAKE```: the motor will resist additional motion, but can still be turned
* ```motor.COAST```: the motor will not resist motion and will be easiest to move
* ```motor.CONTINUE```: motor will not stop and will continue to run at velocity until stopped by another function call
* ```motor.HOLD```: motor will actively hold it position and if moved will try to return to stopped position

Let's run the following program and check out how each of these ```stop``` conditions work on one of our robot's wheels.

```python
import motor
from hub import port

def 
# run
run_for_degrees(port.A

Keep in mind that motors are capable of the following speeds:
* Small motor: 660
* Medium motor: 1110
* Large motor: 1050