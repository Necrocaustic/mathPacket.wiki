Welcome to the mathPacket wiki!

# ALL INPUTS FOR ANGLES ARE IN DEGREES. THIS IS FOR EASE OF USE DUE TO RADIANS BEING NOT USER FRIENDLY TO ENTER.

Some of the equations may have slightly different outputs than the way your triangle is arranged, where often it asked for side a, b, or c, and will output based on these parameters. This means that if you use (for example) law of cosines, it assigns the provided angle to C, no matter if it is named differently on your triangle. When looking at the dump at the end, just correlate the given values that you inputted to what their equivalent is, and you can readjust from there. 

EX) 

your triangle has 

`a = 17 
<B = 88 deg
c = 30 `

but the program will interpret it as

`a = 17
b = 30
<C = 88 deg`

and print accordingly:

`side a: 17 | side b: 30 | side c: 34`

`angle A: 30 | angle B: 62 | angle C: 88`

when in comparison to how your triangle is arranged it would look instead like this:

`side a: 17 | side b: 34 | side c: 30`

`angle A: 30 | angle B: 88 | angle C: 62`

Both are displaying the same numerical information, but you have to rearrange what the computer prints to accurately align it to your triangle.