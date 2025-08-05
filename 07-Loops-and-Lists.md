Sometimes, the best program is an unpredictable one. When you don’t know what a program will do next, it seems more alive. To achieve this result, add some randomness.

The program below will set the Power Button light on the SPIKE Prime Hub to ten different colors, with a random delay between each color change.

```python
import random
import time
from hub import light

for color in range(11):
    # Set the light to the current color.
    light.color(light.POWER, color)

    # Keep the light on for 0.5 to 1.5 seconds.
    sleep_time = random.randint(500, 1500)
    time.sleep_ms(sleep_time)
```

Each color is represented by a different number. The ```for``` loop iterates over ```range(11)``` and assigns the value to the ```color``` variable. It will be ```0``` (black) which turns the light off the first time the loop runs and ```10``` (white) in the last iteration. Notice that this program imports the ```random``` module, which contains several functions to add randomness.

This example uses the ```randint()``` function, with a start value of ```500``` and a stop value of ```1500```. With these arguments, the function returns a number between 500 and 1500 to add some variation to the sleep time. However, the colors will always light up in the same order even if you run the program several times. Luckily, the ```random``` module has some other functions to add even more randomness to the program.

## Loop Forever
You can also use a ```while``` loop to repeat something forever instead of a specific number of times. In Python, the simplest way to create such a loop is to write ```while True:``` followed by the code you want to run forever. The next example uses a ```while True:``` loop to run a little disco show forever or until you stop the program.

```python
import random
import time
from hub import light

while True:
    # Generate a random number between 1 and 9.
    random_color = random.randint(1, 9)

    # Set the light to the random color.
    light.color(light.POWER, random_color)

    # Keep the light on for 0.5 to 1.5 seconds.
    sleep_time = random.randint(500, 1500)
    time.sleep_ms(sleep_time)
```

Notice that the Power Button lights up in random colors, with a random delay between each color change. The example uses the ```randint()``` function again to generate a number between 1 and 9 (both included), which corresponds to the different color numbers excluding black (0) and white (10).

## Lists and Constants
If you want the light show to only include certain colors, you can put them in a list and then choose a random color from it. You create a new list like a variable, first writing the list name, then the ```=``` sign, and finally the values inside square brackets, separated with commas. For a simple list with at least two items, write ```my_list = [1, 2]```. You can add as many values as you want.

As you’ve seen in the previous examples, each color is represented by a different number. You use this number to set the light to that color, for example, number 9 will set the light to red. However, using numbers for colors can make it harder for other readers to know what your code will do. You could add comments to describe each value, but a better way is to make variables for each color. The color module has a variable RED so you can write ```color.RED``` instead of the number 9 in your code. (A variable listed with all capital letters is a constant, which means you shouldn’t change it.)

The example below imports the ```color``` module and uses some of the color constants to create the list colors. This time, the ```randint()``` function determines how many times the ```for``` loop runs, and the light turns white at the end of this little random light show.

```python
import random
import time
import color
from hub import light

# Create a list with some different light colors.
colors = [color.RED, color.GREEN, color.BLUE, color.YELLOW]

# Change the light five to ten times.
times = random.randint(5, 10)

for i in range(times):
    # Choose a random color from the list of colors.
    random_color = random.choice(colors)

    # Set the light to the random color.
    light.color(light.POWER, random_color)

    # Keep the light on for 0.5 to 1.5 seconds.
    sleep_time = random.randint(500, 1500)
    time.sleep_ms(sleep_time)

# Set the light to white.
light.color(light.POWER, color.WHITE)
```

You’ll see the Power Button light change to a random color from the list, for a random number of times, with a random delay between each color change. The example uses the ```choice()``` function to pick a random color from the colors list.

## Challenge
Can you change the code so there are different colors in the colors list?