**Warning:** this API is subject to frequent changes. This page reflects the current micro:bit API in a developer-friendly (but not necessarily kid-friendly) way.

## `microbit` module

There are a few functions available directly:

```python
microbit.panic() # makes the micro:bit enter panic mode (this usually happens when the DAL runs out of memory, and causes a sad face to be drawn on the display)
microbit.random(n) # returns a pseudo-random number between 0 and n
microbit.reset() # resets the micro:bit
microbit.system_time() # returns the number of milliseconds since the micro:bit was last switched on.
```

### `microbit.io` module

**Warning:** This module is going to change _very_ soon.

> Provides digital and analog input and output functionality, for the pins in the connector. This doesn't provide any access to the I/O that drives the LED matrix, or the buttons. 

Contains objects for each pin available to the user:

```python
microbit.io.P0
microbit.io.P1
...
microbit.io.P15
microbit.io.P16
# warning: P17-P18 (inclusive) are unavailable.
microbit.io.P19
microbit.io.P20
```

Each of these pins are instances of the MicroBitPin class, which offers the following API:

```python
pin.set_digital_value(1 or 0)
pin.get_digital_value() # returns either 1 or 0
pin.set_analog_value(0 <= x <= 255)
pin.get_analog_value() # returns the current analog value of the pin as an integer between 0 and 255
pin.set_analog_period(int) # sets the period of the PWM output of the pin in milliseconds (see https://en.wikipedia.org/wiki/Pulse-width_modulation)
pin.set_analog_period_us(int) # sets the period of the PWM output of the pin in microseconds (see https://en.wikipedia.org/wiki/Pulse-width_modulation)
pin.is_touched() # returns boolean
```

### `microbit.Image` class

**Note:** you don't always need to create one of these yourself - you can access the image shown on the display directly with `microbit.display.image`. `microbit.display.image` is just an instance of `microbit.Image`, so you can use all of the same methods.

```python
# constructor overloads:
image = microbit.Image() # creates an empty 5x5 image
image = microbit.Image('0 0 0 0 0\n0 0 0 0 0\n0 0 0 0 0\n0 0 0 0 0\n0 0 0 0 0') # another way to create an image - each character in the string represents an LED - 0 is off and 1 is on.
image = microbit.Image(width, height, buffer) # initialises an Image with the specified width and height. The buffer should be an array of length width * height

# methods
image.get_width() # returns the image's width (most often 5)
image.get_height() # returns the image's height (most often 5)
image.set_pixel_value(x, y, value) # sets the pixel value at the specified position (between 0 and 255)
image.get_pixel_value(x, y) # gets the pixel value at the specified position (between 0 and 255)
image.shift_left(n) # shifts the picture left 'n' times.
image.shift_right(n) # shifts the picture right 'n' times.
image.shift_up(n) # shifts the picture up 'n' times.
image.shift_down(n) # shifts the picture down 'n' times.

# constants (currently, just lots of images)
microbit.Image.HEART
microbit.Image.HEART_SMALL
microbit.Image.HAPPY
microbit.Image.SAD
microbit.Image.CONFUSED
microbit.Image.ANGRY
microbit.Image.ASLEEP
microbit.Image.SURPRISED
microbit.Image.YES
microbit.Image.NO
microbit.Image.CLOCK12 # clock at 12 o' clock
microbit.Image.CLOCK11
... # many clocks (Image.CLOCKn)
microbit.Image.CLOCK1 # clock at 1 o'clock
microbit.Image.ARROW_N
... # arrows pointing N, NE, E, SE, S, SW, W, NW (microbit.Image.ARROW_direction)
microbit.Image.ARROW_NW
```

### `microbit.display` object

```python
microbit.display.image # this is a MicroBitImage object - changes to this will directly affect the display
microbit.display.set_brightness(int) # sets the brightness of the display (between 0 and 255, inclusive)
microbit.display.set_display_mode(0 or 1) # chooses whether the display is B&W (0) or Greyscale (1) TODO: this API could be nicer.
microbit.display.print(string, delay=400) # prints the string to the display one character at a time
microbit.display.print(MicroBitImage, delay=400) # prints the image to the screen.
microbit.display.scroll(string, delay=400) # scrolls a string across the display (more exciting than microbit.display.print)
microbit.display.scroll(MicroBitImage, delay=400, stride=-1) # scrolls an image bigger than 5x5 across the screen
microbit.display.animate(image, delay, stride, start, async, repeat) # this is about to change soon
microbit.display.clear() # clears the display
```