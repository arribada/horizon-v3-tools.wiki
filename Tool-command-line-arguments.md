## aws_config

```
usage: aws_config [-h] [--version] [--debug] [--cert_path CERT_PATH] [--namespace NAMESPACE] [--install] [--uninstall] [--upgrade] [--region REGION] [--get_iot_endpoint] [--register_thing THING_NAME] [--unregister_thing THING_NAME] [--list_things] [--get_shadow THING_NAME] [--set_shadow THING_NAME] [--delete_shadow THING_NAME][--create_shadow THING_NAME] [--update_status THING_NAME] [--send_logging THING_NAME] [--update_dataset DATASET_NAME] [--download_dataset DATASET_NAME] [--list_datasets] [--data DATA] [--firmware_update THING_NAME] [--firmware_version FIRMWARE_VERSION] [--configuration_update THING_NAME] [--file FILE]
optional arguments:
-h, --help Show this help message and exit
--version Display application version number
--debug Turn on debug trace level
--cert_path CERT_PATH Path for where all certificates and keys shall be stored (default is ./certificates)
--namespace NAMESPACE Namespace for creating IoT objects (default is arribada)
--install (admin) Installation setup of IoT infrastructure (need only be done once)
--uninstall (admin) Uninstall a previously installed IoT infrastructure (WARNING: will delete all data!!!)
--upgrade (admin) Upgrade an existing IoT infrastructure without deleting any data or registered things
--region REGION AWS region name (default is us-west-2)
--get_iot_endpoint (admin) Display the domain name of the AWS IoT endpoint
--register_thing THING_NAME (admin) Create certificate and key and register new thing as THING_NAME
--unregister_thing THING_NAME (admin) Unregister thing called THING_NAME
--list_things (admin) Return a list of registered things by their THING_NAME
--get_shadow THING_NAME (admin) Obtain the JSON shadow record for THING_NAME
--set_shadow THING_NAME (admin) Set the JSON shadow record for THING_NAME; JSON is passed in --data option.
--delete_shadow THING_NAME (admin) Delete the JSON shadow record for THING_NAME
--create_shadow THING_NAME (admin) Create a previously deleted default JSON shadow record for THING_NAME
--update_status THING_NAME (admin) Provide JSON for "device_status" field for THING_NAME; JSON is passed in --data option.
--send_logging THING_NAME (admin) Send a logging .bin file to THING_NAME; file is passed in --file option.
--download_dataset DATASET_NAME (any) Download a .csv file for the given dataset name on the AWS IoTAnalytics server
--update_dataset DATASET_NAME (admin) Force an update of the given dataset name on the AWS IoTAnalytics server
--list_datasets (any) Obtain a list of available data sets on the AWS IoTAnalytics server
--data DATA Use @filename to pass JSON from a file, otherwise the data is passed raw
--firmware_update THING_NAME (admin) Perform firmware update on THING_NAME; DFU zip is passed as --file with --firmware_version
--firmware_version FIRMWARE_VERSION (admin) Mandatory when performing
--firmware_update
--configuration_update THING_NAME (admin) Perform configuration update on THING_NAME
--file FILE Provides a file name to support other operations
```

## tracker_config

```
usage: tracker_config [-h] [--ble_addr BLUETOOTH_ADDR] [--debug] [--write WRITE] [--read READ] [--read_log READ_LOG] [--battery] [--status] [--erase] [--erase_log] [--create_log CREATE_LOG] [--reset RESET] [--test_mode TEST_MODE] [--protect] [--unprotect] [--setdatetime SETDATETIME] [--getdatetime] [--firmware_type FIRMWARE_TYPE] [--firmware FIRMWARE] [--version]
optional arguments:
-h, --help show this help message and exit
--ble_addr BLUETOOTH_ADDR use bluetooth as communications backend connecting to device xx:xx:xx:xx:xx:xx
--debug enable debug trace
--write FILENAME write the JSON configuration file to RAM storage on the tracker
--read FILENAME read the current RAM storage on the tracker the specified JSON file
--read_log FILENAME read the current log file (binary format) to the specified filename
--battery read the current battery level and display
--status read the current device status and display
--erase erase the current RAM configuration to defaults
--erase_log erase the current log file in flash memory
--create_log LOG_TYPE create a log file of the specified type (LINEAR, CIRCULAR)
--reset RESET_TYPE reset the system with the specified type (CPU, FLASH)
--test_mode TEST_MODE apply test mode flash as a comma separated list of items (allowed: GPS, CELLLAR, SATELLITE)
--protect protect the current configuration file from changes
--unprotect unprotect the current configuration file from changes
--setdatetime DATETIME set the current RTC date and time
--getdatetime get the current RTC data and time and display
--firmware_type FIRMWARE_TYPE upload a new firmware file of the specified type (allowed: ARTIC)
--firmware FILENAME firmware update filename
--version display this application's version number
```

## cellular_config

```
usage: cellular_config [-h] [--serial SERIAL] [--baud BAUD] [--ble_addr BLUETOOTH_ADDR]
--root_ca ROOT_CA
--cert CERT 
--key KEY [--debug] [--verify]
--serial local serial port for bridging via local serial port (eg /dev/ttyUSB0)
--baud set the serial port communications baud rate when using local serial port (default 115200)
--ble_addr bluetooth device address for bridging via BLE (ie xx:xx:xx:xx:xx:xx)
--root_ca filename (mandatory) filename of the CA certificate to store in secure area on the device
--cert filename (mandatory) filename of the device certificate to store in secure area on the device
--key filename (mandatory) filename of the device private key to store in secure area on the device
--debug enable debug level trace (for AT command debugging)
--verify check if all the device
```

## gps_almanac

```
usage: gps_almanac [-h] [--serial SERIAL] [--baud BAUD] [--ble_addr BLUETOOTH_ADDR] 
--file FILE [--debug]
--serial local serial port for bridging via local serial port (eg /dev/ttyUSB0)
--baud set the serial port communications baud rate when using local serial port (default 115200)
--ble_addr bluetooth device address for bridging via BLE (ie xx:xx:xx:xx:xx:xx)
--file FILENAME the mgaoffline.ubx filename to send to the u-blox M8N device
```

## gps_ascii_config

```
usage: gps_ascii_config [-h] [--serial SERIAL] [--baud BAUD] [--ble_addr BLUETOOTH_ADDR] 
--file FILE [--debug]
--serial local serial port for bridging via local serial port (eg /dev/ttyUSB0)
--baud set the serial port communications baud rate when using local serial port (default 115200)
--ble_addr bluetooth device address for bridging via BLE (ie xx:xx:xx:xx:xx:xx)
--file FILENAME the ublox_gnss_configuration.dat filename to send to the u-blox M8N device
```
