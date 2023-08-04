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

-- more information to come --

# Y Modem

The Y-Modem tool allows you to upload data from a host PC to the CPU memory, or Physical memory and then optionally write that data to the Flash ROM.

-- more information to come --

# Set Date

Set the RTC date by typing in the new values in YY/MM/DD format. Then use the up and down arrows to set the day of the week. Press Enter to finish.

# Set Time

Set the RTC time by typing in the (24 hour) time in HH/mm/ss format. The firmware will wait for you to press Enter before setting the time.