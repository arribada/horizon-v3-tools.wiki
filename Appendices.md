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

## Link performance

### Log file download

The table below indicates typical performance over a range of RSSI operating values for downloading a log file:

| RSSI | Bytes | Time | Speed (bits per second) |
|------|-------|------|-------------------------|
|-35 | 957433 | 60.6 | 126393.795379538 |
|-50 | 957217 | 61.861 | 123789.398813469 |
|-65 | 957245 | 63.352 | 120879.530243718 |
|-72 | 957329 | 65.106 | 117633.274966977 |
|-78 | 957357 | 65.464 | 116993.400953196 |
|-82 | 957385 | 109.791 | 69760.5450355676|
|-90 | Fail|||

A typical value of RSSI is -30 dBm with < 1 cm separation between antennas. The operational link range is 10 - 15 meters based on using 1M PHY mode and 0 dBm transmit power.

#### GPS device programming over bluetooth

The GPS almanac loading requires 107 seconds and the GPS ASCII configuration requires 16 seconds.