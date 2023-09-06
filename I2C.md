# I2C Communication with the Zilog PIO

The I2C protocol uses a two wire bus that allows multiple devices to communicate with each other. MicroBeast uses I2C to connect to the RTC and display driver chips - and the hardware requires only four resistors! The I2C protocol itself is entirely implemented in software.

![pio_i2c](https://github.com/atoone/MicroBeast/assets/5371724/f3b3e415-e283-404e-b71d-e828c5f13eb0)

The I2C bus has a clock wire and a data wire. These are normally allowed to float high. Any device that wishes to signal on the bus does so by pulling one or other wires low. Devices should use open collector outputs (ie. they do not actively pull the wire high). This electrical configuration allows multiple devices to safely co-exist.

In our case, the PIO is configured so that Port B pins 6 and 7 have their output (data) bits permanently low. To signal on the bus, software switches the pins between Inputs (which allows the wire to float high or be pulled low by other devices on the bus) and Outputs (which pulls the wire low).

## I2C Protocol - Bit Banging Serial Data

To send and receive data between devices on an I2C bus, one device acts as the bus master and the others act as slaves. Each device on the bus may act as master if they are configured to do so - but in our case, the Z80 CPU takes the master role.  The I2C protocol does not dictate a fixed speed for communication, but instead the master toggles the clock line to send or receive bits at whichever speed it wishes. Before it can do so, it must sucessfully send a START signal (announcing it is in control of the bus) when the bus is idle (both lines high). The START signal is simply the sequence of pulling the Data line low, and then the Clock line.

After a START signal, data is transmitted by letting the Data line float high, or pulling it low *ONLY when the clock line is low*. The chosen bit is transferred when the clock toggles first high and then low again. After enough bits have been sent, a STOP signal is simply the reverse of the START signal - first the Clock line is set high, then the Data line - returning the bus to an idle state. 

## I2C Protocol - High level Communication

