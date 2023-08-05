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

* [[Launch CP/M|cp-m]]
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

The Y-Modem tool allows you to upload files up to 512K in size from a host PC to the CPU memory, or Physical memory and then optionally write that data to the Flash ROM.

When Y-Modem transfer is selected, you can choose between file destinations:

* Address from file - the filename can have special character sequences specifying the destination in memory
* CPU (logical) address - specify an address in the CPU memory space (ignores paging) from `0000` to `FFFF`
* Physical address - specify a physical memory address as a page number and offset

When `Address from file` is chosen, the filename of the transferred file can specify a logical address or page address to use as the destination for loading. This saves having to manually enter an address when regularly loading files to the same destination. To specify a logical address, use the sequence `_mXXXX` to specify the destination in memory - for example `myFile_m7FE2.dat` will load the file contents starting at address `7FE2h`. Using a logical address will not change page registers.

To specify a physical address, use the sequence `_pXX` to specify the page number to load from. RAM pages start at `20h`, with the firmware using pages `20` to `23` for normal CPU operation, and page `3F` for the display emulation. When specifying a physical address, files are loaded from offset `0000` in the given page. Note that CP/M Drive B is in RAM from page `24` so you can create a disk image with a filename of `mydisk_p24.img`, transfer it with Y-Modem and then boot into CP/M to use that image in Drive B.

The `CPU (logical) address` option allows you to manually enter a destination address as a four digit hex value `0000` to `FFFF`.

The `Physical address` option will require you to enter a target page number (from `20` to `3F`) and an offset in that page (`0000` to `3FFF`). Files will be loaded into physical memory by switching Page 1 of logical memory (CPU address `4000h` onwards) to point to the relevant physical memory address.

## Starting transfer

Once a destination is selected, the Y-Modem tool will report `Start transfer`. In your terminal program, select the file to be transferred and start Y-Modem transmission. MicroBeast does not report transfer progress, but will display an error if unexpected data is received, or when transfer is complete.

## After transfer

Once transfer is complete, the firmware will report the number of bytes transferred, and the destination address. For example:

`OK 0281B BYTES @ 24/0000` - indicates `281Bh` bytes were loaded to page `24`, starting at offset `0000`

You then have a number of options:

* Copy to flash - write the file to an address in Flash ROM (**CAUTION: this cannot be undone**)
* CP/M drive B - start CP/M with any data in pages `24` onwards left intact as RAM Drive B
* Update firmware - write the file to Page 0 of Flash ROM (**CAUTION: this cannot be undone**)
* Main menu - return to the main firmware menu

The `Copy to flash` option will prompt for a page in ROM to write (from `00` to `1F`), then wait for confirmation before writing the data to flash. Note that the firmware is in page 0. **CAUTION: Overwriting firmware in page 0 with invalid data can stop MicroBeast from working** This can be fixed with an EEPROM programmer, but care should be taken to avoid the situation.

`CP/M drive B` will start CP/M, but will not format the default RAM disk starting at page `24` as normal. Instead any data loaded with Y-Modem will appear as drive B. Use `cpmtools` to create a disk image for use with MicroBeast.

`Update firmware` will write the file to Flash page `0`. You will be prompted before the write is performed. See the warnings in `Copy to Flash`.

## Paging during Y-Modem transfers.

Note that Y-Modem uses logical page 1 (CPU address `4000` to `7FFF`) to load data into physical memory. After a transfer has completed, it does NOT restore page 1 to its previous target page. Programs running after Y-Modem has been called should always reset page registers to their preferred values to ensure reliable operation.

# Set Date

Set the RTC date by typing in the new values in YY/MM/DD format. Then use the up and down arrows to set the day of the week. Press Enter to finish.

# Set Time

Set the RTC time by typing in the (24 hour) time in HH/mm/ss format. The firmware will wait for you to press Enter before setting the time.