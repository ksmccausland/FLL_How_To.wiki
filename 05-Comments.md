It’s easier to use code when you know what it should do. You can describe this in everyday language by adding comments. Comments are ignored by the program as it runs, so they don’t influence its functionality.

The ```#``` character marks the start of a comment. You’d usually place a comment before the code it describes, but you can also place short comments after a code statement.

```python
# This is a comment.
from hub import light_matrix
# This is another comment.
```

Sometimes part of your program doesn’t behave like you want it to. In such cases, it’s useful to comment out parts of the code by adding the ```#``` character at the start of the line. These lines then become comments and no longer run as a part of your program. Commenting out parts of a program can help you debug or find and correct the problem. To quickly comment out multiple lines of code, select them and then press CTRL+/ on Windows or Command+/ on Mac. To change multiple comments back to code, select them and press the same key combination.

```python
# The next line is commented out:
# light_matrix.write('Hello, World!')
```

Comments are a great way to also communicate what data is and units.  For example, if we made a program that used a variable called ```raceLength```, we could communicate to a fellow programmer that ```raceLength = 100``` is in yards and describes the total length of the race.  Thus if they wanted to change the value to ```4km```, all of the math that calls ```raceLength``` will be expecting yards so they MUST convert 4 kilometers to yards before using it.  An example comment is below:

```python
raceLength = 100    # distance of race in yards
```

You can also use comments to describe your code before writing the working code. That’s called _pseudocode_ and it can help you describe in everyday language what your program should do and when. The example below uses comments as pseudocode for a blinking-eyes animation on the Light Matrix.

```python
# Show a happy face with eyes on the Light Matrix.
# Wait for some time.
# Show a smile without eyes on the Light Matrix.
# Wait for a short time.
# Show the first image again on the Light Matrix.
```

## Blinking Eyes Program
Now let's create this program!  It will show a face with blinking eyes on the Light Matrix of the Hub. Copy the code below and paste it into the Code Editor. Then run the program. As always, delete any existing code from the Code Editor before pasting the new code.

When you run this program, you’ll see that the smiley face blinks after a second. The program calls the show_image() function from the hub.light_matrix module to show an image on the Light Matrix. The program uses the sleep_ms() function from the time module to add delay the program for a number of milliseconds between different images. In the code, each comment describes what the next line of code should do.

```python
import time

from hub import light_matrix

# Show a happy face on the Light Matrix.
light_matrix.show_image(light_matrix.IMAGE_HAPPY)

# Wait for one second.
time.sleep_ms(1000)

# Show a smile on the Light Matrix.
light_matrix.show_image(light_matrix.IMAGE_SMILE)

# Wait for 0.2 seconds.
time.sleep_ms(200)

# Show a happy face on the Light Matrix.
light_matrix.show_image(light_matrix.IMAGE_HAPPY)
```

## “WET” or “DRY”?
Although commenting every line of code is tempting, the result is that you’ll _W_rite _E_verything _T_wice. These WET comments don’t help readers if the code is self-explanatory. Instead, follow the DRY principle and _D_on’t _R_epeat _Y_ourself.

In the example below, the lines of code that blink the eyes are inside the new blink() function. The program then calls the function three times, so the eyes blink three times. Notice that this time, the comments describe only the main parts of the code to help readers understand what that code should do.

```python
import time

from hub import light_matrix

# This function blinks the eyes.
def blink():
    light_matrix.show_image(light_matrix.IMAGE_HAPPY)
    time.sleep_ms(1000)
    light_matrix.show_image(light_matrix.IMAGE_SMILE)
    time.sleep_ms(200)
    light_matrix.show_image(light_matrix.IMAGE_HAPPY)

# Blink three times.
blink()
blink()
blink()
```

## Challenge
Can you change the code to keep the eyes open longer each time they blink?