### Plastic Tracker board rev 1.0

With the board held in the following orientation:

IMAGE OF TAG

* Attach the Salt Water Switch via a cable to the Salt Water Switch picoblade connector (top edge connector)
* Attach the USB micro B cable between a Linux PC and the micro USB connector (left edge, lower connector)
* Attach the Rechargeable battery (Yellow stick) or the Non-Rechargeable Battery (Green Stick) via a cable to the Battery picoblade connector (left edge, upper connector)

### SARA-U270 cellular module rev 1.0

With the board held in the following orientation:

IMAGE OF CELL BOARD

* Attach the Antenna via a cable to the U.FL antenna connector (left edge connector)
* Attach the Plastic Tracker board Cellular connector to the RCPT connector(down edge)

With the board held in the following orientation, turned around :

IMAGE OF BACK OF CELL BOARD

* Attach the battery via a cable to the Battery picoblade connector (Upside edge)
* Insert a SIM card in the sim card holder

### Firmware programming

First time secure bootloader programming must be done with a JTAG compatiable device. As the tool nrjprog is used a SEGGER J-link is required.

IMAGE TAG IN PROGRAMMING ORIENTATION

To program the board attach the J-Link to your computer and then pressed the debug probe against the target board as show above, then run the
following commands from the arribada_nrf52840_tracker root directory:

```
make -C ports/nrf52840/bootloader erase
make -C ports/nrf52840/bootloader flash_softdevice
make -C ports/nrf52840/bootloader flash
```

To confirm the board is correctly programmed power it and check that the LED indicator is cycling between red, green and blue.

### Application programming via secure bootloader

```
pip install nrfutil
sudo nrfutil dfu usb-serial -pkg PACKAGE.zip -p /dev/ttyACM0
```
