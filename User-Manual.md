# Boot Sequence

When MicroBeast starts up it runs a boot sequence that checks out the hardware. If there is a problem, it will attempt to report it via the serial port.

## First Beep

For the first boot attempt, I recommend you connect power from a safe, current limited source and check that MicroBeast beeps (middle C). This is the first action the ROM performs after attempting to set the PIO to a default state. If there is no beep, then check power, clock and the glue logic for problems, and that the speaker circuit is functioning.

The speaker is driven by the output pin of the UART, and at this stage no RAM is paged in, the PIO and I2C peripherals are unused.

## Test Sequence

If MicroBeast beeps, it can be powered and connected to a terminal using a USB-C Data cable. The second step in the boot sequence is to initialise the UART to the default speed of 19200 Baud, 8-N-1. If the UART does not report a ready state, MicroBeast will beep a higher note (C1). Otherwise it will output `OK` (+ Carriage Return + Newline) to the terminal.

After transmitting `OK`, the boot sequence will attempt to page in RAM at the top page of CPU memory. If it cannot write a value to RAM and read it back, it will beep again (C2).

Once the boot sequence has verified that RAM can be paged in, it will output `MicroBeast starting....` to the terminal, and then check the peripherals.

## Peripheral Sequence

The boot ROM will next reset the I2C bus by configuring PB7 (Data) and PB6 (clock) on the PIO and toggling the clock line ten times. Then it will check that it can toggle and read the data line before outputting `Detected PIO` to the terminal and resetting the bus a second time. If it cannot read the data line at this stage, it will output `Panic 0E80`.

After this, the boot sequence will attempt to detect the two display driver chips, and the RTC. If these respond to an I2C address write,it will output the following:

* Detected Display 1/2
* Detected Display 2/2
* Detected RTC

If any of the peripherals fail to respond, the boot sequence will output a panic code: `F001`, `F002` or `F003` respectively.

## Keyboard check

Finally, the boot sequence will check that the keyboard shows no keys being pressed. If any of the keys 6-0 are pressed, it will output `Panic F004`, otherwise, the panic code will show the column mask (high byte) and row mask (low byte) for the key detected.

So long as no key is being pressed, the boot sequence will output `Keyboard OK` and return to the main firmware.



