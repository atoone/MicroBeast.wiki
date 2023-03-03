GPIO on MicroBeast is provided by the Zilog Z80 PIO chip. This provides two eight bit ports, A and B. Port bits can be individually controlled to act as inputs or outputs, and to provide interrupt events to the Z80 when input signals change.

The top four bits of Port B are used by MicroBeast to provide an I2C interface to on-board peripherals and to detect interrupts from the UART and RTC chips. The remaining bits, and all of Port A are free to use and available through an on-board 20 pin header.

The PIO is connected to I/O port 1xh:

```
; PIO Port numbers
PIO_A_DATA          .EQU  010h
PIO_A_CTRL          .EQU  012h

PIO_B_DATA          .EQU  011h
PIO_B_CTRL          .EQU  013h

; PIO Constants
PIO_MODE_0          .EQU  00Fh      ; Mode 0: All outputs
PIO_MODE_1          .EQU  04fh      ; Mode 1: All inputs
PIO_MODE_2          .EQU  080h      ; Mode 2 (Port A only): Bi-directional
PIO_MODE_3          .EQU  0CFh      ; Mode 3: Per-pin I/O on the given port - write an additional word with bits set (1) for input, reset (0) for output on the matching pin.

PIO_SET_INTERRUPT   .EQU  007h      ; Set interrupt control world. By itself, this wil disable interrupts on the given port. OR with the following constants to change this
PIO_ENABLE_INT      .EQU  080h      ; Enable interrupts on the given port, when OR'd with the PIO_SET_INTERRUPT control word.
PIO_INT_MASK        .EQU  010h      ; When OR'd with the PIO_SET_INTERRUPT control word, the following word will enable interrupts for pins where the matching bit is zero
```

The GPIO output is a 10x2 2.54mm male pin header:

![gpio_pinout](https://user-images.githubusercontent.com/5371724/222796944-62c9f4ab-1e09-45cb-976a-294119b47de6.png)

# On-Board Peripherals

MicroBeast makes use of an on-board I2C bus driven in software to connect to the display and RTC device, with the PIO acting as the Master. The I2C bus is available on a 4 pin 2.54mm male header:

![i2c_header](https://user-images.githubusercontent.com/5371724/222798121-a97fb71a-8e46-4b45-984f-ccecb45889fb.png)

In addition, the Interrupt pin from the UART, and the Versatile Output pin from the RTC are also connected. In normal configuration the RTC provides a 64Hz interrupt to the PIO so that the CPU can read the keyboard and time events.

| Pin  | Function |
|------|----------|
| PB4  | UART Interrupt |
| PB5  | RTC Interrupt  |
| PB6  | I2C Clock (SCL) |
| PB7  | I2C Data  (SDA) |

# Reference

The Zilog Reference for the PIO is here: https://github.com/atoone/MicroBeast/blob/main/reference/z80piomn.pdf