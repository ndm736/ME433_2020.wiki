The [MCP23017](https://www.microchip.com/wwwproducts/en/MCP23017) is a large DIP chip that gives you 16 more general purpose IO pins. It is controlled by I2C, which uses two pins, so the overall circuit would gain 14 controllable pins. This is useful for a chip like the PIC32MX170F256B, which doesn't have many pins to begin with.  

The MCP23017 has 3 address pins, so you could have 8 of the chips on the same I2C bus. That would provide 128 pins, using only 2 from the PIC!  

Connect the MCP23017 Vdd to 3.3V and Vss to GND. Connect the RESET pin to 3.3V. Connect the SDA to a 10k pull-up resistor, and the SCK to a 10k pull-up resistor, and connect the pins to the PIC SDA1 and SCL1. Connect the MCP23017 A0, A1, and A2 pins to GND.  

**Note that by connecting the RESET pin to 3.3V the only way to reset the chip is to kill power to the whole board. Resetting is sometimes necessary because if your code happens to be in the middle of communicating with the MCP23017 when the PIC is reprogrammed, the PIC code will start fresh but the MCP23017 might have been in the middle of communication and will not know that the PIC started over, so it will never respond to new communication and the PIC will get stuck in an infinite loop.** Always put some kind of heart-beat in your code so you can tell that the PIC is stuck in an infinite loop and you know to do a power reset.  

Add LED and button.  

Add the [I2C sample code](code link) to your project.  

