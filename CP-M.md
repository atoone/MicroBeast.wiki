# Quick Start

This is not a complete guide to CP/M, since there are better instructions on the internet. However, MicroBeast is supplied with a built in disk image that is sufficient to demonstrate the basic functions available to users.

This is a CP/M 2.2 installation, with the CCP loading from address `D800h` giving approximately 54Kb free for user programs. The system supports two 248K drives - Drive A is in ROM (and therefore readonly at present) and Drive B is in RAM. By default, on startup, drive B is formatted to be blank, but may be loaded using the firmware's Y-Modem transfer before starting CP/M.

The BIOS emulates a VT-52 terminal as a virtual screen, and by default the LED display will track the current cursor position. By using CTRL + the arrow keys, other parts of the virtual screen can be viewed. CTRL + Enter returns to tracking the cursor position. When moving the display, the characters are dimmed, and an indicator on the rightmost LED module indicates where the display is relative to the cursor position and screen edges. CTRL + Space moves the display one line down and to the leftmost edge of the virtual screen.

The BIOS respects the CP/M IOBYTE (which can be edited with the `STAT` command). On startup input is from the keyboard, and output is to the LED display **and** the serial port. Connecting a terminal program via the USB-C connector or an FTDI converter will show this output (serial settings are 19200 baud, 8-N-1). Using `STAT CON:=BAT:` will change input and output to be **only** over the serial link - i.e. using the external terminal. `STAT CON:=CRT:` returns to the default (boot) setting.

## Disk Operations

Typing `A:` or `B:` will switch the current disk. `DIR` will display the files on the current disk - remember to use the CTRL + arrow keys options to move the display around to see the full directory listing. CTRL + Enter returns the display to the command line prompt.

Any file with a `.COM` suffix can be run by typing the first part of the name. The base MicroBeast disk image includes `STAT.COM` which can display information about various devices, including the current drive. Type just `STAT` to see the remaining space on the current drive. If a `.COM` file is not on the current drive, you can prefix it with the drive letter, e.g. `A:STAT` when the current drive is `B` will display the remaining space on the drives.

## Example Programs

The base MicroBeast image comes with a small number of example programs.

`KCALC` is a command line calculator - for instance, type `KCALC 2*SIN(PI/3)` to calculate a simple equation.

`SIEVE` is an implementation of the Sieve of Eratosthenes to find prime numbers below a given value.

`MBASIC` is the CP/M port of Basic-80 (Microsoft Basic) v.5.2

`PIP` is the CP/M file copy utility

`ZORK1` is... well, Zork. Watch out for the Grue.

## Disk Images

The MicroBeast CP/M bios uses disk images following the `Memotech-type 50` format (248K). These images can be manipulated using the `CPMTOOLS` utilities (available here: https://www.cpm8680.com/cpmtools/ ) and the following `diskdefs` entry (check this is in the `diskdefs` file supplied with your version of CPMTools, or manually add it):

```
diskdef memotech-type50
  seclen 128
  tracks 79
  sectrk 26
  blocksize 1024
  maxdir 64
  skew 1
  boottrk 2
  os 2.2
end
```

The precompiled CP/M boot sector (`cpm22.bin`) is available in the MicroBeast GitHub folder, here: https://github.com/atoone/MicroBeast/tree/main/firmware/cpm

Using these, a blank disk image can be created with:

`mkfs.cpm.exe -f memotech-type50 -b cpm22.bin newdisk.img`

Files can be added with a command like this (to add program.com to the disk as user 0):

`cpmcp.exe -f memotech-type50 newdisk.img program.com 0:program.com`

The contents of a disk image can be listed with:

`cpmls.exe -f memotech-type50 newdisk.img`

The disk images are loaded into either Flash ROM (Drive A:), or RAM (Drive B:). The ROM disk starts at page `04h` (Offset 65536 in the Flash memory). The RAM disk starts at page `24h`. To make it easy to load disk images to the RAM disk using the Y-Modem Transfer application built into the firmware, add the character sequence `_p24` to the filename (eg. `mydisk_p24.img`). Then use the Y-Modem option `Address from file`, and when transfer is complete, select the `CP/M Drive B:` option to boot with the disk image available in RAM Drive B.