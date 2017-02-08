# Hardware Installation

Installing the HAT is super easy! 

First you need to insert the included 40 pin header into the 40 pin socket. The header should be inserted from the underside of the board, so that the pins are sticking through and visible on top of the board.

![](https://www.modmypi.com/image/data/tutorials/mcp23017-hat/DSC_0976.jpg)

![](https://www.modmypi.com/image/data/tutorials/mcp23017-hat/DSC_0977.jpg)

Once that's done all that you need to do is plug it onto the Raspberry Pi!


There are some hardware configurations you should be aware of...

## I2C Addresses

Every device you have connected via I2C must have its own unique address. This HAT contains two "devices", each of the MCP23017 IC's.

On the board you will see two sections "IC1 ADR JMP" and "IC2 ADR JMP" with 3 sets of jumper pins. You must make sure that the jumper configurations are different for each IC. The HAT comes with the jumpers pre-configured so you don't need to change these, unless you have an address conflict with another device (or if you are stacking two of the MCP23017 HATs). Simply remove/add the jumpers to the various pins to change the address.

![](https://www.modmypi.com/image/data/tutorials/mcp23017-hat/DSC_0978.jpg)

### Default I2C Addresses
IC1 - 0x20<br />
IC2 - 0x24

### Check I2C address

To check the addresses of all attached I2C devices, simple run:

`i2cdetect -y 1`

## External Power

The HAT comes with a 2 pin terminal connector which can be soldered to the board allowing you to power the ICs seperatly to the Pi. If you wish to do this, it's recommended to remove the "PWR JUMPER" jumper, disconnecting the external power to the Pi.

![](https://www.modmypi.com/image/data/tutorials/mcp23017-hat/DSC_0979.jpg)