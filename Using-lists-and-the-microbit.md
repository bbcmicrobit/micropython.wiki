# Hello world, hello...Dave

This does the basic hello world and says a hello to a few more people using a basic list data structure, try it out:

```
import microbit

namesList = ["Dave","Fran","Beth"] #list of 3 names 

index = 0 # count of current location in the loop / list 

microbit.display.scroll("Hello World") # standard
while index <=2:
        msg = "Hello "+str(namesList[index]) # cherry on top :)
        microbit.display.scroll(msg)
        index = index +1
```


# Testing out using the buttons try this code by creating a test program:

import microbit

while True:

    if microbit.button_a.is_pressed():
       microbit.display.scroll("This is a ...")

    if microbit.button_b.is_pressed():
       microbit.display.scroll("....test program")

