### Plastic Tracker board rev 1.0

With the board held in the following orientation:

![](https://raw.githubusercontent.com/arribada/horizon-v3-tools/master/wiki_images/tag.png)

* Attach the Salt Water Switch via a cable to the Salt Water Switch picoblade connector (top edge connector)
* Attach the USB micro B cable between a Linux PC and the micro USB connector (left edge, lower connector)
* Attach the Rechargeable battery (Yellow stick) or the Non-Rechargeable Battery (Green Stick) via a cable to the Battery picoblade connector (left edge, upper connector)

### SARA-U270 cellular module rev 1.0

With the board held in the following orientation:

![](https://raw.githubusercontent.com/arribada/horizon-v3-tools/master/wiki_images/cell1.png)

* Attach the Antenna via a cable to the U.FL antenna connector (left edge connector)
* Attach the Plastic Tracker board Cellular connector to the RCPT connector(down edge)

With the board held in the following orientation, turned around :

![](https://raw.githubusercontent.com/arribada/horizon-v3-tools/master/wiki_images/cell2.png)

* Attach the battery via a cable to the Battery picoblade connector (Upside edge)
* Insert a SIM card in the sim card holder

### Firmware programming

First time secure bootloader programming must be done with a JTAG compatiable device. As the tool nrjprog is used a SEGGER J-link is required.

![](https://raw.githubusercontent.com/arribada/horizon-v3-tools/master/wiki_images/programmer.png)

To program the board attach the J-Link to your computer and then pressed the debug probe against the target board as show above, then run the
following commands from the arribada_nrf52840_tracker root directory:

```
make -C ports/nrf52840/bootloader erase
make -C ports/nrf52840/bootloader flash_softdevice
make -C ports/nrf52840/bootloader flash
```

To confirm the board is correctly programmed power it and check that the LED indicator is cycling between red, green and blue.

Firmware can be updated using commands in the Provisioning and deployment guide.

### Application programming via secure bootloader

```
pip install nrfutil
sudo nrfutil dfu usb-serial -pkg PACKAGE.zip -p /dev/ttyACM0
```
### Firmware programming on a previously programmed board

## Using DFU util

* With the board its normal orientation:

![](https://github.com/arribada/horizon/blob/master/Wiki_images/back_tag.png)

* Hold down the Boot button and press the Reset button to put the Nordic processor into DFU mode
* From a Linux command prompt, run the following commands:

```
$ lsusb

< Confirm you can see the following USB device >

Bus 003 Device 010: ID 0483:df11 STMicroelectronics STM Device in DFU Mode
