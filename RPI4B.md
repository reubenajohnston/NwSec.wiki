<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">

# Raspberry Pi 4B (RPI4B)
* We will use [[NOOBS-RPI4B]] bootloader and [[Kali-RPI4B]] or [[Ubuntu-Server-RPI4B]] OS on this device
* Technical specifications
    * Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
    * 1GB, 2GB or 4GB LPDDR4-3200 SDRAM (depending on model)
    * 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE (Cypress CYW43455)
    * Gigabit Ethernet (Broadcom BCM54213PE)
    * 2 USB 3.0 ports; 2 USB 2.0 ports.
    * Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)
    * 2 × micro-HDMI ports (up to 4kp60 supported)
    * 2-lane MIPI DSI display port
    * 2-lane MIPI CSI camera port
    * 4-pole stereo audio and composite video port
    * H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
    * OpenGL ES 3.0 graphics
    * Micro-SD card slot for loading operating system and data storage
    * 5V DC via USB-C connector (minimum 3A*)
    * 5V DC via GPIO header (minimum 3A*)
    * Power over Ethernet (PoE) enabled (requires separate PoE HAT)
    * Operating temperature: 0 – 50 degrees C ambient
* Connection of UART0 to [[FTDI-USB-Serial]]
![Raspberry pi uart and fan setup](https://user-images.githubusercontent.com/11320686/73999598-4059ad00-4933-11ea-821c-64100ab438dc.png)

# Useful websites
* [Website](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/)
* [Documentation](https://github.com/raspberrypi/documentation) on GitHub
* [Datasheet](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711/rpi_DATA_2711_1p0_preliminary.pdf)
* [Setting up a Raspberry Pi headless](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)