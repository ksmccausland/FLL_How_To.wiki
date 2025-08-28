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
import color_sensor
from hub import port
import color

def color_is():
    return color_sensor.color(port.A)

if color_is() is color.RED:
    print("Red")
elif color_is() is color.GREEN:
    print("Green")
elif color_is() is color.BLUE:
    print("Blue")
elif color_is() is color.MAGENTA:
    print("Magenta")
elif color_is() is color.YELLOW:
    print("Yellow")
elif color_is() is color.ORANGE:
    print("Orange")
elif color_is() is color.AZURE:
    print("Azure")
elif color_is() is color.BLACK:
    print("Black")
elif color_is() is color.WHITE:
    print("White")
else:
    print("No color")
```

### ```reflection()```
The ```reflection()``` function will return the intensity of light reflected from an object in front of it on a scale of 0-100%; 0 being black and 100 being white.  While not useful for detecting color, this is great at following a black line on a white background, or the edge between a black and white space.