# Display

The Firmware uses the same BIOS I/O routines as CP/M. This means that by default characters are sent to both the LED display (emulating a VT-52 terminal) and the serial port. On boot, the serial port outputs at 19200 8-N-1. A terminal program such as Tera Term can be used with a USB-C data cable to display all output. Input is, by default, from the keyboard.

Note that this means that the CP/M IOBYTE value (at location 0003) should not be changed.

# Startup

Once the [[boot sequence|boot-sequence]] is complete, the firmware displays a wave of animated stars, then `* MICRO BEAST Ver 1.x *`.

Press a key to continue.

The firmware then starts the RTC, driving interrupts through the PIO. It uses the interrupt signal to time the CPU speed, which it will then display - for example `Clock speed 8.0MHz`. The reported figure should be accurate to one decimal place.

Then the firmware will display the current time from the RTC and wait for a key to be pressed for the main menu.

# Main Menu

Use the up and down arrows to select an item in the main menu

* [[Launch CP/M|cpm]]
* [Memory Editor](#memory-editor)
* [Y-Modem Transfer](#y-modem)
* [Set Date](#set-date)
* [Set Time](#set-time)

# Memory Editor

The memory editor allows you to view, edit and execute CPU memory.

The default display shows the current address (four hex digits) followed by eight hex bytes, then the first three of those bytes as ASCII characters. Pressing Space toggles between this display and showing just the eight hex bytes and equivalent eight ASCII characters.

Use the up and down arrows to move up and down in memory, eight bytes at a time. Hitting `Enter` will allow you to type a new address (four hex digits). Pressing `Delete` will exit the memory editor.

To switch to edit mode, press the right arrow. The first digit of the current byte will flash. Type two hex digits to write a new value and move to the next byte. Hitting `Delete` will exit edit mode. Whilst in edit mode the arrow keys will move through memory as you'd expect - left and right will step forward and backward by one byte, and up and down will step over eight bytes.

Whilst viewing or editing memory, pressing `X` will allow you to execute a program at the current address. You will first be prompted:

`Execute from 8000 Y/N?`

Press `N` to abort, or `Y` to execute from the given address. When the program returns, the memory editor will report the value of the `A` register:

`Done. A=00`

Press a key to return to the main menu.

# Y Modem

The Y-Modem tool allows you to upload data from a host PC to the CPU memory, or Physical memory and then optionally write that data to the Flash ROM.

-- more information to come --

# Set Date

Set the RTC date by typing in the new values in YY/MM/DD format. Then use the up and down arrows to set the day of the week. Press Enter to finish.

# Set Time

Set the RTC time by typing in the (24 hour) time in HH/mm/ss format. The firmware will wait for you to press Enter before setting the time.