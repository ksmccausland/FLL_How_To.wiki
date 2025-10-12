To move your LEGO robot there are two important things you'll need to do.  Drive in a line and turn.  One thing that tends to happen with LEGO robots is they struggle to drive in a straight line, which can cause inconsistent results in your runs.  To remedy this we can write a function that will correct for any changes in heading.  We can then call this function whenever we want to drive.

```python
from hub import port, motion_sensor
import runloop, motor_pair
import motor

WHEEL_DIAMETER = 5.6    # wheel diameter in CM
motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)

# straight line drive function, robot will correct heading based on gyro input
# inputs are:
#     distance - how far to drive in cm
#     speed - how fast to drive (see motors for max limit)
async def drive_straight(distance, speed):
    average_deg = 0
    direction = distance/abs(distance)
    robo_speed = int(speed * direction * -1)

    # calculate degrees to rotate wheel based on distance
    target_degrees = abs(distance) * 360 / (WHEEL_DIAMETER * 3.14)

    # zero motors and yaw
    motor.reset_relative_position(port.A, 0)
    motor.reset_relative_position(port.B, 0)
    motion_sensor.reset_yaw(0)

    # wait until robot motion is stable - comment out if there is too much lag
    await runloop.until(motion_sensor.stable)

    # drive until target distance has been travelled
    while average_deg < target_degrees:
        # get yaw value
        error = motion_sensor.tilt_angles()[0]
        correction = int(error*-2)
        print(str(average_deg) + " : " + str(target_degrees) + " : " + str(motor.relative_position(port.A)) + " : " + str(motor.relative_position(port.B)) + " : " + str(correction) + " : " + str(robo_speed))
        
        motor_pair.move_tank(motor_pair.PAIR_1, robo_speed - correction, robo_speed + correction)

        average_deg = abs((motor.relative_position(port.A)-motor.relative_position(port.B))/2)

    motor_pair.stop(motor_pair.PAIR_1)

async def main():
    await drive_straight(60, 300)

runloop.run(main())
```