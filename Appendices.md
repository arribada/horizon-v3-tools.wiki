## Advanced combining of commands

To save time, it is possible to combine multiple commands together. For example:

```
$ sudo tracker_config --erase_log --create_log LINEAR --setdatetime "`date`" --write configuration_v4.json --read verif.json --read_log log.bin
```

The above command will execute the steps in the following order:
* Read the current log file
* Erase the log file
* Create a new log file
* Write the new configuration file
* Set the date and time
* Read back the configuration file to verif.json

## Bluetooth connectivity

### Tracker configuration settings

It is first necessary to perform provisioning via USB in order to enable bluetooth connectivity. Refer to the JSON configuration section for the overall bluetooth configuration parameters. However, the following settings are typically needed:

* bluetooth.triggerControl = [ "SCHEDULED" ] will use SCHEDULED activation of the BLE backend
* bluetooth.scheduledInterval = 0 will activate bluetooth advertising continuously
* bluetooth.scheduledDuration = 0 will activate bluetooth advertising continuously

Note that more a energy conscious setting for scheduledInterval and scheduledDuration may be applied but there are performance trade-offs to consider:

* The scanning duration from the PC may need to be longer to discover the device during its active advertising period
* Even if a device is successfully scanned it may subsequently be deactivated before a BLE connection attempt is made

Note that the scheduledInterval and scheduledDuration only apply when no BLE connection is established. Once a BLE connection is made, a device is no longer discoverable until the BLE connection is dropped.

Note that bluetooth connectivity is not possible whilst the USB peripheral stack has been enumerated with a host PC i.e., a USB connection always takes precedence. However, it is possible to activate a bluetooth connection when either an external USB charger is used (i.e., not connected to a PC) or with no USB cable attached (i.e., the system is running from the battery only).

### Device addressing

The tracker device addressing adopts the random static addressing scheme. This allows the device address to be set to any 46-bit value with the 2 MSBs forcibly set to 1. Note that the public addressing scheme requires device addresses to be assigned by the IEEE and so is not used by the current firmware.

The device address may optionally be user-configured for each tracker device via the bluetooth.deviceAddress setting. If no device address configuration is supplied then the default internal random static address of the nRF52 device is used instead.

### Host PC preparation for scanning and connectivity

Firstly, confirm your bluetooth low energy adapter is available and enabled. This is required to be done every time your Linux PC is booted.

This is best achieved using hcitool and hciconfig as follows:

```
# Confirm BLE device is present and enabled
$ hcitool dev
Devices:
hci0 F4:B7:E2:4B:4D:6C
$ hciconfig hci0 up
# Find source code distribution of arribada_tool python package
$ cd arribada-tools-x.y.z/tests
$ export HCI_DEV=0
$ sudo ./setup_ble.sh
```

Note that if you wish to use a different device to hci0 then ensure that you substitute the correct device name in the above commands and ensure HCI_DEV is set to the correct device number.

### Scanning for tracker devices

The `ble_scan` tool performs a bluetooth scan of available tracker devices in the vicinity. The system looks for any devices with the device name `Arribada_Tracker`. The following (example) output is produced by the tool:

```
Device df:3e:d9:3c:a0:ae (random), RSSI=-62 dB
Flags = 06
Complete Local Name = Arribada_Tracker
```

Each device found shall have a unique (random) device address of the form `xx:xx:xx:xx:xx:xx`. The device address will either be the Nordic factory programmed device address (if `bluetooth.deviceAddress` is not set) or the value that was programmed via `bluetooth.deviceAddress`.

The `ble_scan` tool also accepts a `--timeout` parameter which defines the number of seconds to continue scanning before reporting all discovered devices. It may be necessary to extend the timeout parameter when the advertising interval has been set to a longer duration. The default timeout is 1 second.

### Provisioning using bluetooth

It is possible to perform provisioning and also download the log file over a bluetooth low energy connection. The procedure is identical to the USB case with the exception that the `--ble_addr` option must now be added to the tracker_config tool. The device address discovered by `ble_scan` should be used with the `--ble_addr` parameter e.g., `--ble_addr df:3e:d9:3c:a0:ae`.

Also refer to the section on the `ble_auto` tool for automated batch processing of multiple tracker devices.