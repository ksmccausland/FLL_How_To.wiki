The spike prime kit comes with a bunch of sensors so lets take a look at code to run them if you choose to use any of them.

## Color Sensor
The color sensor can be used more more than you would think!  Not only can you use it to tell what color is in front of the sensor, it is also great at detecting black or white.  This can be useful for line following if you have black and white lines on your map.  The color sensor can detect the following colors (note all of which match to LEGO brick colors):

* Red
* Green
* Blue
* Magenta
* Yellow
* Orange
* Azure
* Black
* White

To use the color sensor we need to import the ```color_sensor``` module, the ```port``` module, and if you want to use the LEGO colors above, the ```color``` module:

```python
import color_sensor
from hub import port
import color
```

This module will then give us the following functions, each of which has just a single parameter, the port into which the color sensor is plugged:

* color(port)
* reflection(port)
* rgbi(port)

### ```color()```
The ```color()``` function will return the value of a detected color.  You can use the ```color``` module to tell which color the returned value is.  Below is an example code which will print to the console which color is detected:
```python
color_sensor.color(port)
```
* port - hub port into which the sensor is plugged.

```python
import color_sensor
from hub import port
import color
import time

# Function to read the current color
def color_is():
    return color_sensor.color(port.A)

# Map colors to names for printing
color_names = {
    color.RED: "Red",
    color.GREEN: "Green",
    color.BLUE: "Blue",
    color.MAGENTA: "Magenta",
    color.YELLOW: "Yellow",
    color.ORANGE: "Orange",
    color.AZURE: "Azure",
    color.BLACK: "Black",
    color.WHITE: "White"
}

last_color = None  # Keep track of last seen color

while True:
    current_color = color_is()
    if current_color != last_color:  # Only print when it changes
        if current_color in color_names:
            print(color_names[current_color])
        else:
            print("No color")
        last_color = current_color
    time.sleep_ms(100)  # Small delay to avoid spamming

```

### ```reflection()```
The ```reflection()``` function will return the intensity of light reflected from an object in front of it on a scale of 0-100%; 0 being black and 100 being white.  While not useful for detecting color, this is great at following a black line on a white background, or the edge between a black and white space.

```python
color_sensor.reflection(port)
```
* port - hub port into which the sensor is plugged.

## Distance Sensor
The distance sensor can be used to read how far the front of the sensor is from an object.  It has one primary function that FLL users will use called ```distance```.  To use the function we import the ```distance_sensor``` module and can call the function per below:
```python
import distance_sensor
```
```python
distance_sensor_