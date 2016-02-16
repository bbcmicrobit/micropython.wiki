Testing out using the buttons try this code by creating a test program:



`import microbit`

`while True:`
        
    `if microbit.button_a.is_pressed():`
       `microbit.display.scroll("This is a ...")`
    
    `if microbit.button_b.is_pressed():`
       `microbit.display.scroll("....test program")`