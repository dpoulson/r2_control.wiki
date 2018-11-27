To pair a Playstation controller (either PS3, or PSMove), you will first need to 'pair' them via usb, and then do a standard bluetooth pair.

## PS3
This site gives a good set of instructions for doing this for a PS3 controller.

https://www.piborg.org/blog/rpi-ps3-help

## PSMove
For a PSMove controller, you will do the same, but the sixpair.c will need a slight edit.

Find the line in sixpair.c that reads:

```
#define PRODUCT 0x0268
```
and change it to:
```
#define PRODUCT 0x042f
```
Then follow the same instructions as with the PS3 controller.
