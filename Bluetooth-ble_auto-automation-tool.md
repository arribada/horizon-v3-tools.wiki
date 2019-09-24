The `ble_auto` tool is a command-line batch processing tool allowing the automation of provisioning use-cases as follows:

```
ble_auto [ --debug ] [ --connection_retry <number_of_connection_attempts> ] [ --connection_timeout <timeout> ] [ --scan_timeout <timeout> ] [ --black_list <name_of_black_list_file> ] [ --white_list <name_of_white_list_file> ] [ --firmware_update_main <new_fw_file> ] [ --firmware_update_ble <new_fw_file> ] [ --log_erase ] [ --log_create ] [ --log_skip_download ] [ --config <new_config_file>] [ --gps_config <name_of_config_file> ] [ --gps_almanac <name_of_almanac_file> ] [ --datetime ] [ --reset ]
--debug: set the logging level to DEBUG. Default will be INFO. 
--connection_retry: set the number of connection retries. Default is 3 attempts.
--connection_timeout: set the timeout in seconds for establishing a connection with a device. Default is 10.
--scan_timeout: set the scan timeout in seconds for finding new devices. Default is 15.
--black_list: the file shall contain a newline separated list of device IDs of the form XX:XX:XX:XX:XX:XX. Device IDs listed in this file shall not be serviced by the tool.
--white_list: the file shall contain a newline separated list of device IDs of the form XX:XX:XX:XX:XX:XX. Only Device IDs listed in this file shall be serviced by the tool.
--log_skip_download: each serviced device shall not have its log file downloaded
--log_erase: each serviced device shall have its log file erased, but only if it was successfully downloaded or --log_skip_download was specified
--log_create: each serviced device shall have a new log file created (should be used in combination with --log_erase)
--config: each serviced device shall be programmed with a new JSON configuration file
--datetime: synchronize the tracker's RTC to the local time on the PC
--reset: the processor shall be hard reset upon completion of all other batch processing tasks
```

Each command-line option effectively represents a different task to be carried out during the servicing of discovered tracker devices. Multiple tasks can be run sequentially when servicing each device. The following command-line example will:

* Output all information logging messages to the log file called log_file
* Obtain status information, such as battery level, log file size, last known GPS position (always done by default and can not be disabled)
* Download the log file of each device discovered (if one exists) and convert it to JSON (always done by default)
* Apply a new JSON configuration file called config_new.json
* Resynchronize the date and time to the local PC

```
$ sudo ble_auto --config config_new.json --gps_almanac mgaoffline.ubx --datetime 2>&1 | tee log_file
```

For each device found, its log file shall be downloaded unless the `--log_skip_download` option is specified. The log file(s) create shall be of the form `ble_auto_ddmmyyyy_hhmmss_xxxxxxxxxxxx.bin` and `ble_auto_ddmmyyyy_hhmmss_xxxxxxxxxxxx.json` where `ddmmyyyy` is the current date, `hhmmss` is the current time and `xxxxxxxxxxxx` is the bluetooth device address in hexadecimal digits.

## Example output

```
$ sudo ble_auto --scan_timeout 1 --log_erase --log_create --reset
2018-10-31 15:08:36,459 ble_auto INFO Scanning for new devices...
2018-10-31 15:08:37,467 ble_auto INFO Discovered device=c8:cb:86:a9:04:e2 rssi=-57
2018-10-31 15:08:37,467 ble_auto INFO Discovered device=d5:8d:8c:d3:bb:32 rssi=-59
2018-10-31 15:08:37,468 ble_auto INFO Discovered device=ee:fa:05:ba:86:8b rssi=-58
2018-10-31 15:08:37,468 ble_auto INFO Discovered device=f2:4c:32:12:f1:78 rssi=-55
2018-10-31 15:08:37,468 ble_auto INFO Connecting to device=c8:cb:86:a9:04:e2
2018-10-31 15:08:37,634 ble_auto INFO Processing tasks for device=c8:cb:86:a9:04:e2
2018-10-31 15:08:37,634 ble_auto INFO Reading status from device=c8:cb:86:a9:04:e2
2018-10-31 15:08:38,760 ble_auto INFO Status for device=c8:cb:86:a9:04:e2: id=00:00:00:00:00:00:00:00
status={'cfg_version': 4, 'ble_fw_version': 65704, 'fw_version': 4} battery={'charging_level': 2, 'charging_ind': False} log_file={u'fileSize': 1768} last_pos={u'accuracyHorizontal': 32.289,u'seconds': 48, u'longitude': -2.3582229999999997, u'height': 0.0, u'hours': 0, u'iTOW': 313733000, u'year': 2018, u'latitude': 51.3797328, u'accuracyVertical': 1.557, u'month': 1, u'minutes': 8, u'day': 1}
2018-10-31 15:08:38,760 ble_auto INFO Downloading log file from device=c8:cb:86:a9:04:e2
2018-10-31 15:08:38,919 ble_auto INFO Erase log file from device=c8:cb:86:a9:04:e2
2018-10-31 15:08:39,336 ble_auto INFO Creating log file on device=c8:cb:86:a9:04:e2
2018-10-31 15:08:39,351 ble_auto INFO Resetting device=c8:cb:86:a9:04:e2
2018-10-31 15:08:39,790 ble_auto INFO Disconnecting from device=c8:cb:86:a9:04:e2
2018-10-31 15:08:39,790 ble_auto INFO Connecting to device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:40,056 ble_auto INFO Processing tasks for device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:40,057 ble_auto INFO Reading status from device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:40,567 ble_auto INFO Status for device=d5:8d:8c:d3:bb:32: id=00:00:00:00:00:00:00:00
status={'cfg_version': 4, 'ble_fw_version': 65704, 'fw_version': 4} battery={'charging_level': 97, 'charging_ind': False} log_file={u'fileSize': 1615} last_pos={u'accuracyHorizontal': 512.313, u'seconds': 54, u'longitude': -2.3584281, u'height': 0.0, u'hours': 5, u'iTOW': 313737000, u'year':
2018, u'latitude': 51.3795149, u'accuracyVertical': 2.036, u'month': 1, u'minutes': 8, u'day': 1}
2018-10-31 15:08:40,568 ble_auto INFO Downloading log file from device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:40,695 ble_auto INFO Erase log file from device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:41,106 ble_auto INFO Creating log file on device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:41,121 ble_auto INFO Resetting device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:41,560 ble_auto INFO Disconnecting from device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:41,560 ble_auto INFO Connecting to device=ee:fa:05:ba:86:8b
2018-10-31 15:08:41,774 ble_auto INFO Processing tasks for device=ee:fa:05:ba:86:8b
2018-10-31 15:08:41,775 ble_auto INFO Reading status from device=ee:fa:05:ba:86:8b
2018-10-31 15:08:42,832 ble_auto INFO Status for device=ee:fa:05:ba:86:8b: id=00:00:00:00:00:00:00:00
status={'cfg_version': 4, 'ble_fw_version': 65704, 'fw_version': 4} battery={'charging_level': 4, 'charging_ind': False} log_file={u'fileSize': 1492} last_pos={u'accuracyHorizontal': 1587.193, u'seconds': 52, u'longitude': -2.358267, u'height': -0.046, u'hours': 0, u'iTOW': 313738000, u'year':
2018, u'latitude': 51.3798501, u'accuracyVertical': 699.264, u'month': 1, u'minutes': 14, u'day': 1}
2018-10-31 15:08:42,832 ble_auto INFO Downloading log file from device=ee:fa:05:ba:86:8b
2018-10-31 15:08:42,946 ble_auto INFO Erase log file from device=ee:fa:05:ba:86:8b
2018-10-31 15:08:43,431 ble_auto INFO Creating log file on device=ee:fa:05:ba:86:8b
2018-10-31 15:08:43,446 ble_auto INFO Resetting device=ee:fa:05:ba:86:8b
2018-10-31 15:08:43,885 ble_auto INFO Disconnecting from device=ee:fa:05:ba:86:8b
2018-10-31 15:08:43,885 ble_auto INFO Connecting to device=f2:4c:32:12:f1:78
2018-10-31 15:08:44,069 ble_auto INFO Processing tasks for device=f2:4c:32:12:f1:78
2018-10-31 15:08:44,070 ble_auto INFO Reading status from device=f2:4c:32:12:f1:78
2018-10-31 15:08:44,542 ble_auto INFO Status for device=f2:4c:32:12:f1:78: id=00:00:00:00:00:00:00:00
status={'cfg_version': 4, 'ble_fw_version': 65704, 'fw_version': 4} battery={'charging_level': 60, 'charging_ind': False} log_file={u'fileSize': 2167} last_pos={u'accuracyHorizontal': 67.019, u'seconds': 41, u'longitude': -2.3581231, u'height': 0.009, u'hours': 3, u'iTOW': 313741000, u'year':
2018, u'latitude': 51.3795406, u'accuracyVertical': 1.754, u'month': 1, u'minutes': 16, u'day': 1}
2018-10-31 15:08:44,542 ble_auto INFO Downloading log file from device=f2:4c:32:12:f1:78
2018-10-31 15:08:44,707 ble_auto INFO Erase log file from device=f2:4c:32:12:f1:78
2018-10-31 15:08:45,149 ble_auto INFO Creating log file on device=f2:4c:32:12:f1:78
2018-10-31 15:08:45,164 ble_auto INFO Resetting device=f2:4c:32:12:f1:78
2018-10-31 15:08:45,602 ble_auto INFO Disconnecting from device=f2:4c:32:12:f1:78
2018-10-31 15:08:45,602 ble_auto INFO Scanning for new devices...
2018-10-31 15:08:46,655 ble_auto INFO No new devices discovered
2018-10-31 15:08:46,655 ble_auto INFO Post-processing devices...
2018-10-31 15:08:46,655 ble_auto INFO Converting log file binary to JSON for device=c8:cb:86:a9:04:e2
2018-10-31 15:08:46,668 ble_auto INFO Converting log file binary to JSON for device=d5:8d:8c:d3:bb:32
2018-10-31 15:08:46,677 ble_auto INFO Converting log file binary to JSON for device=ee:fa:05:ba:86:8b
2018-10-31 15:08:46,684 ble_auto INFO Converting log file binary to JSON for device=f2:4c:32:12:f1:78
```