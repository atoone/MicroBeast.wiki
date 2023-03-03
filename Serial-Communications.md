Serial communications are supported with a 16c550 UART on port 02xh.

The UART is connected to the USB-C port through a CP2102N chip, and the TX/RX/RTS signals are routed through the optional FTDI port. In addition, the TX/RX signals are available in the usual location on the RC2014 expansion port.

The 16c550 has an independent 1.8432Mhz crystal for accurate serial timings.

# Port Addresses
```
UART_TX_RX          .EQU    020h    ; Read: receiver buffer, Write: transmitter buffer
UART_INT_ENABLE     .EQU    021h    ; Interrupt enable register
UART_INT_ID         .EQU    022h    ; Read: Interrupt identification register
UART_FIFO_CTRL      .EQU    022h    ; Write: FIFO Control register
UART_LINE_CTRL      .EQU    023h    ; Line control register
UART_MODEM_CTRL     .EQU    024h    ; Modem control
UART_LINE_STATUS    .EQU    025h    ; Line status
UART_MODEM_STATUS   .EQU    026h    ; Modem status
UART_SCRATCH        .EQU    027h    ; Scratch register
```

Reference for the 16c550 UART is here: https://github.com/atoone/MicroBeast/blob/main/reference/16c550.pdf