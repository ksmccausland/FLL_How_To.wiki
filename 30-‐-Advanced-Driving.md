To move your LEGO robot there are two important things you'll need to do.  Drive in a line and turn.  One thing that tends to happen with LEGO robots is they struggle to drive in a straight line, which can cause inconsistent results in your runs.  To remedy this we can write a function, let's call it ```drive_straight()``` that will correct for any changes in heading while the robot is moving.  We can then call this function inside our ```main()``` for whenever we want to drive.

```python
from hub import port, motion_sensor, sound
import runloop, motor_pair
import motor

WHEEL_DIAMETER = 5.6    # wheel diameter in CM

# define drive motors and PAIR_1
LEFT_DRIVE = port.A
RIGHT_DRIVE = port.B

motor_pair.pair(motor_pair.PAIR_1, LEFT_DRIVE, RIGHT_DRIVE)

# straight line drive function, robot will correct heading based on gyro input
# inputs are:
#     distance - how far to drive in cm
#     speed - how fast to drive (see motors for max limit)
async def drive_straight(distance, speed, *, beep=True):
    average_deg = 0
    direction = distance/abs(distance)
    robo_speed = int(speed * direction * -1)

    # calculate degrees to rotate wheel based on distance
    target_degrees = abs(distance) * 360 / (WHEEL_DIAMETER * 3.14)

    # zero motors and yaw
    motor.reset_relative_position(LEFT_DRIVE, 0)
    motor.reset_relative_position(RIGHT_DRIVE, 0)
    motion_sensor.reset_yaw(0)

    # wait until robot motion is stable - comment out if there is too much lag
    await runloop.until(motion_sensor.stable)

    # drive until target distance has been travelled
    while average_deg < target_degrees:
        # get yaw value
        error = motion_sensor.tilt_angles()[0]
        correction = int(error*-2)
        print(str(average_deg) + " : " + str(target_degrees) + " : " + str(motor.relative_position(LEFT_DRIVE)) + " : " + str(motor.relative_position(RIGHT_DRIVE)) + " : " + str(correction) + " : " + str(robo_speed))
        
        motor_pair.move_tank(motor_pair.PAIR_1, robo_speed - correction, robo_speed + correction)

        average_deg = abs((motor.relative_position(LEFT_DRIVE)-motor.relative_position(RIGHT_DRIVE))/2)

    motor_pair.stop(motor_pair.PAIR_1)

    # beep when function completes
    if(beep==True):
        sound.beep(500)

async def main():
    await drive_straight(60, 300)

runloop.run(main())
```

Now let's add the ability to turn.  To turn we'll create a function called ```pid_turn()``` which will turn the robot based on input from the gyro sensor to ensure the robot reaches our desired heading.

```python
import runloop, motor_pair
from hub import motion_sensor, port, sound

# define drive motors and PAIR_1
LEFT_DRIVE = port.A
RIGHT_DRIVE = port.B

motor_pair.pair(motor_pair.PAIR_1, LEFT_DRIVE, RIGHT_DRIVE)
DRIVE_PAIR = motor_pair.PAIR_1

# Turn robot by amount target_angle in degrees via a PID (proportional, integral, derivative).You WILL need to adjust kp, ki, and kd for different robots
# based on your wheel choice, robot's weight, attachments, etc. max_speed and acceleration will limit robot drive parameters.
async def pid_turn(target_angle, *, max_speed=1000, acceleration=500, kp=.7, ki=0, kd=10, accuracy=5, beep=True, troubleshoot=False):
    # convert target angle to decidegrees
    target_angle = target_angle*10

    # Reset yaw to 0 before starting
    motion_sensor.reset_yaw(0)

    integral = 0
    last_error = 0

    while True:
        # Current yaw angle
        current_angle = motion_sensor.tilt_angles()[0]# yaw in degrees
        error = target_angle - current_angle

        # Wrap error into [-1800, 1800]
        if error > 1800:
            error -= 3600
        elif error < -1800:
            error += 3600

        # Exit loop when robot angle is within accuracy
        if abs(error) < accuracy:
            break

        # PID correction calculation
        integral = integral + error
        derivative = error - last_error
        correction = kp * error + ki * integral + kd * derivative
        last_error = error

        # Clamp correction to max_speed
        correction = max(-max_speed, min(max_speed, correction))

        # Perform tank turn based on correction
        motor_pair.move_tank(DRIVE_PAIR, -int(correction), int(correction), acceleration=acceleration)

        # Print angle values to help troubleshoot
        if(troubleshoot == True):
            print(str(int(current_angle)) + " | " + str(int(target_angle)) + " | " + str(int(correction)))

        await runloop.sleep_ms(10)

    # Stop motors when loop is done
    motor_pair.stop(DRIVE_PAIR)

    # beep when function completes
    if(beep==True):
        sound.beep(1000)

async def main():
    await pid_turn(180, beep=True)

runloop.run(main())
```

We can combine the two programs together to create a robot "loop." So the robot should drive forward for 40cm, turn around, drive back to the starting position, and turn around. If you mark where the robot starts ideally your robot ends right where it started. You'll likely need to play with some of the settings for each of the functions to get them working properly for your robot.

```python
import runloop, motor_pair, motor
from hub import motion_sensor, port, sound

WHEEL_DIAMETER = 8.8    # wheel diameter in CM

# define drive motors and PAIR_1
LEFT_DRIVE = port.A
RIGHT_DRIVE = port.B

motor_pair.pair(motor_pair.PAIR_1, LEFT_DRIVE, RIGHT_DRIVE)
DRIVE_PAIR = motor_pair.PAIR_1

# Turn robot by amount target_angle in degrees via a PID (proportional, integral, derivative).You WILL need to adjust kp, ki, and kd for different robots
# based on your wheel choice, robot's weight, attachments, etc. max_speed and acceleration will limit robot drive parameters.
async def pid_turn(target_angle, *, max_speed=1000, acceleration=500, kp=.7, ki=0, kd=10, accuracy=3, beep=True, troubleshoot=False):
    # convert target angle to decidegrees
    target_angle = target_angle*10

    # wait until robot motion is stable - comment out if there is too much lag
    await runloop.until(motion_sensor.stable)

    # Reset yaw to 0 before starting
    motion_sensor.reset_yaw(0)

    integral = 0
    last_error = 0

    while True:
        # Current yaw angle
        current_angle = motion_sensor.tilt_angles()[0]# yaw in degrees
        error = target_angle - current_angle

        # Wrap error into [-1800, 1800]
        if error > 1800:
            error -= 3600
        elif error < -1800:
            error += 3600

        # Exit loop when robot angle is within accuracy
        if abs(error) < accuracy:
            break

        # PID correction calculation
        integral = integral + error
        derivative = error - last_error
        correction = kp * error + ki * integral + kd * derivative
        last_error = error

        # Clamp correction to max_speed
        correction = max(-max_speed, min(max_speed, correction))

        # Perform tank turn based on correction
        motor_pair.move_tank(DRIVE_PAIR, -int(correction), int(correction), acceleration=acceleration)

        # Print angle values to help troubleshoot
        if(troubleshoot == True):
            print(str(int(current_angle)) + " | " + str(int(target_angle)) + " | " + str(int(correction)))

        await runloop.sleep_ms(10)

    # Stop motors when loop is done
    motor_pair.stop(DRIVE_PAIR)

    # beep when function completes
    if(beep==True):
        sound.beep(1000)

# straight line drive function, robot will correct heading based on gyro input
# inputs are:
#    distance - how far to drive in cm
#    speed - how fast to drive (see motors for max limit)
async def drive_straight(distance, speed, *, beep=True, accel=500, end=motor.HOLD):
    average_deg = 0
    direction = distance/abs(distance)
    robo_speed = int(speed * direction * -1)

    # calculate degrees to rotate wheel based on distance
    target_degrees = abs(distance) * 360 / (WHEEL_DIAMETER * 3.14)

    # zero motors and yaw
    motor.reset_relative_position(LEFT_DRIVE, 0)
    motor.reset_relative_position(RIGHT_DRIVE, 0)
    motion_sensor.reset_yaw(0)

    # wait until robot motion is stable - comment out if there is too much lag
    await runloop.until(motion_sensor.stable)

    # drive until target distance has been travelled
    while average_deg < target_degrees:
        # get yaw value
        error = motion_sensor.tilt_angles()[0]
        correction = int(error*-2)
        print(str(average_deg) + " : " + str(target_degrees) + " : " + str(motor.relative_position(LEFT_DRIVE)) + " : " + str(motor.relative_position(RIGHT_DRIVE)) + " : " + str(correction) + " : " + str(robo_speed))

        motor_pair.move_tank(motor_pair.PAIR_1, robo_speed - correction, robo_speed + correction, acceleration=accel)

        average_deg = abs((motor.relative_position(LEFT_DRIVE)-motor.relative_position(RIGHT_DRIVE))/2)

    motor_pair.stop(motor_pair.PAIR_1, stop=end)

    # beep when function completes
    if(beep==True):
        sound.beep(500)

async def main():
    await drive_straight(30, 1000)
    await pid_turn(180)
    await drive_straight(30, 1000)
    await pid_turn(180)

runloop.run(main())
``` 

You'll notice though that the robot accelerates properly, but then jerks to a stop when it reaches the end. We can fix this by adding acceleration and deceleration to our ```drive_straight()``` function.

```python
import runloop, motor_pair, motor
from hub import motion_sensor, port, sound

WHEEL_DIAMETER = 8.8    # wheel diameter in CM
INVERT = 1              # use to invert drive direction

# define drive motors and PAIR_1
LEFT_DRIVE = port.A
RIGHT_DRIVE = port.B
LEFT_ATTACH = port.C
RIGHT_ATTACH = port.D

motor_pair.pair(motor_pair.PAIR_1, LEFT_DRIVE, RIGHT_DRIVE)
DRIVE_PAIR = motor_pair.PAIR_1

# Turn robot by amount target_angle in degrees via a PID (proportional, integral, derivative).You WILL need to adjust kp, ki, and kd for different robots
# based on your wheel choice, robot's weight, attachments, etc. max_speed and acceleration will limit robot drive parameters.
async def pid_turn(target_angle, *, max_speed=1000, acceleration=500, kp=.7, ki=0, kd=10, accuracy=3, beep=True, troubleshoot=False):
    # convert target angle to decidegrees
    target_angle = target_angle*10

    # wait until robot motion is stable - comment out if there is too much lag
    # await runloop.until(motion_sensor.stable)

    # Reset yaw to 0 before starting
    motion_sensor.reset_yaw(0)

    integral = 0
    last_error = 0

    while True:
        # Current yaw angle
        current_angle = motion_sensor.tilt_angles()[0]# yaw in degrees
        error = target_angle - current_angle

        # Wrap error into [-1800, 1800]
        if error > 1800:
            error -= 3600
        elif error < -1800:
            error += 3600

        # Exit loop when robot angle is within accuracy
        if abs(error) < accuracy:
            break

        # PID correction calculation
        integral = integral + error
        derivative = error - last_error
        correction = kp * error + ki * integral + kd * derivative
        last_error = error

        # Clamp correction to max_speed
        correction = max(-max_speed, min(max_speed, correction))

        # Perform tank turn based on correction
        motor_pair.move_tank(DRIVE_PAIR, -int(correction), int(correction), acceleration=acceleration)

        # Print angle values to help troubleshoot
        if(troubleshoot == True):
            print(str(int(current_angle)) + " | " + str(int(target_angle)) + " | " + str(int(correction)))

        await runloop.sleep_ms(10)

    # Stop motors when loop is done
    motor_pair.stop(DRIVE_PAIR, stop=motor.SMART_BRAKE)

    # beep when function completes
    if(beep==True):
        sound.beep(1000)

# distance (cm), speed (deg/s). Positive distance = forward.
# accel/decel are distances (as a fraction of total) over which to ramp.
async def drive_straight(distance, speed, *, beep=True, accel=0.25, decel=0.25, end=motor.HOLD):
    # direction/sign
    direction = 1 if distance >= 0 else -1
    max_speed = abs(int(speed))

    # convert cm -> wheel degrees
    target_degrees = abs(distance) * 360 / (WHEEL_DIAMETER * 3.14)
    accel_dist = target_degrees * max(0.0, min(0.9, accel))# clamp 0..0.9
    decel_dist = target_degrees * max(0.0, min(0.9, decel))

    # encoder & yaw reset
    motor.reset_relative_position(LEFT_DRIVE, 0)
    motor.reset_relative_position(RIGHT_DRIVE, 0)
    motion_sensor.reset_yaw(0)

    # wait until robot motion is stable (optional)
    # await runloop.until(motion_sensor.stable)

    def progress_deg():
        a = abs(motor.relative_position(LEFT_DRIVE))
        b = abs(motor.relative_position(RIGHT_DRIVE))
        return (a + b) / 2# <-- true average progress

    avg_deg = progress_deg()

    # give it some initial nudge to overcome static friction
    v_min = max(80, int(0.12 * max_speed))# 12% of max or 80 deg/s, whichever is higher

    while avg_deg < target_degrees:
        # heading correction from gyro (yaw)
        error = motion_sensor.tilt_angles()[0]
        correction = int(error * -2)

        remaining = max(0.0, target_degrees - avg_deg)

        # trapezoid profile factor in [0..1]
        accel_factor = 1.0 if accel_dist <= 1e-6 else (avg_deg / accel_dist)
        decel_factor = 1.0 if decel_dist <= 1e-6 else (remaining / decel_dist)
        shape = min(1.0, accel_factor, decel_factor)

        # target speed with floor (v_min)
        target_speed = int(v_min + (max_speed - v_min) * shape)

        # apply direction (Spike Prime uses positive=one direction; your code used -*)
        # Keep your sign convention: multiply by direction and -1 as before.
        cmd = target_speed * direction * INVERT

        motor_pair.move_tank(DRIVE_PAIR, cmd - correction, cmd + correction)

        # update progress
        avg_deg = progress_deg()

    motor_pair.stop(DRIVE_PAIR, stop=motor.HOLD)

    if beep:
        sound.beep(500)

async def main():
    await drive_straight(30, 500)
    await pid_turn(180)
    await drive_straight(30, 500)
    await pid_turn(180)

runloop.run(main())
```