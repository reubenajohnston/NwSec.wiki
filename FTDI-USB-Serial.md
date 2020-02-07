# USB to TTL Serial Cable (3.3V)
* [Website](https://www.sparkfun.com/products/12977)
* FTDI-based (FT232R) USB to serial cable with TX, RX, 3.3V, and GND
* Internal design presets I/O to 3.3V
* Remember to connect TX to RX and RX to TX
* Identify the `/dev/ttyUSBx` number using `$ ls -l /dev/serial/by-id`
    * look for `usb-FTDI_FT232R_USB_UART` in the results