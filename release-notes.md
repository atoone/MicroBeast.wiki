# Release Notes

## BIOS 1.6 Release Candidate

This version has a few bug fixes and usability improvements, as well as updates to disk handling, the addition of a MicroBeast specific BIOS jump table and support for VideoBeast.

### Usability

The Delete key will now send an `ESC` character when used with `Ctrl`. Use `Shift` and Delete to send a `Del` character.

`Ctrl-D` will toggle sending console characters to the LED display. If you are using TTY settings that send to both Serial and LED, or VideoBeast and LED, you'll notice that the LED interface slows printing down quite a bit. Use this toggle to temporarily disable the LED display (shows an inverted triangle on the right of the display).

If VideoBeast is connected, the BIOS will now automatically use it for console (in addition to the current I/O selection).

The READMEs in the firmware directories (and subdirectories) of the repository have been updated and improved.

Source code and binaries for the new utilities are also included in the [[Utils|https://github.com/atoone/MicroBeast/tree/main/firmware/utils]] directory. The code is not pretty, but gives examples of using the BIOS and CP/M functions.

### Bug Fixes

The I2C routines had quite heavy stack usage, which in a small number of cases would overflow the system stack. This has now been improved.

The disk definition allowed for the B: drive to overflow available memory. The new definition should prevent this.

## General Changes

The added functionality in this release required that CP/M is relocated lower in memory. This means that there is now slightly over 52kB available to user programs. An upgrade will require that the updated boot disk image is also used, which includes the relocated CP/M system files.

The provided boot disk now comes with a number of convenience commands to manage disks. See the README in the [[Utils|https://github.com/atoone/MicroBeast/tree/main/firmware/utils]] directory for details.

The Flash ROM can be used to store a second disk image that can be fetched into RAM Disk B:. This is located at pages `010h` onwards and can be up to 256kB. Disk images can be loaded using the Monitor YModem implementation and written to flash from page `010h`. Then the `RESTORE.COM` command (detailed above) used to load the disk image into the RAM drive.

To support advanced features of MicroBeast systems, the BIOS includes a Jump Table at a fixed address. This provides routines for I2C access, Flash writing, Memory Paging, getting the RTC time and other functions. The `bios_1_6.inc` file in the [[build directory|https://github.com/atoone/MicroBeast/tree/main/firmware/build]] provides details of those routines and assembly equates so they and the standard CP/M and BIOS calls can be used.

VT-52 Console emulation previously used the page at the end of memory, `3Fh`. This has now been moved to Page `24h`, below the RAM disk image. If VideoBeast is connected, console emulation switches to the VideoBeast page, `40h`.

The RAM Disk is now stored from page `25h` onwards. A full RAM disk occupies 256kB, in which case user programs can safely use pages `36h` onwards for their own data.

The BIOS stores the chosen page for each of the 4 CPU memory banks since interrupt, console and flash routines page out user memory to perform various tasks. On completion they will restore the chosen pages - which by default are `20h`..`23h`. This means that user programs that use `OUT` instructions to change paging may discover that pages are reverted if an interrupt occurs, or some BIOS routines are called. To avoid this, use the BIOS Jump table routines to tell the BIOS what pages you want to be mapped.
