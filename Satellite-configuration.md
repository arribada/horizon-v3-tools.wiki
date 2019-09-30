# ADD AWS SETUP

## Program the satellite (ARTIC) firmware

The ARTIC firmware is packaged into 3 seperate files; `ARTIC.XMEM` `ARTIC.YMEM` `ARTIC.PMEM`. These need to be combined for use on the tracker board. To do so use the following line where `--path` points to the folder that contains the aforementioned files:

```
sudo artic_mems_to_firmware_file --path path/to/artic/firmware/ --output Artic_firmware.bin
```

Once this file has been generated, transfer it to the tracker board with the following command:

```
sudo tracker_config --firmware_type ARTIC --firmware Artic_firmware.bin
```

## Collect the satellite orbital information for the configuration file

To collect the latest satellite orbital information visit the Argos website at: https://argos-system.cls.fr

After signing in you MUST ensure that your time is set to UTC. This can be confirmed by checking the top right of the webpage as seen below.

![](https://raw.githubusercontent.com/arribada/horizon-v3-tools/master/wiki_images/argos2.png)

Once this is set, navigate to the "Satellite pass prediction" page, ensure "NK" and "NN" are NOT ticked under "Satellite choice". This is because these two satellites do not support the Argos 3 messages that we are using.

![](https://raw.githubusercontent.com/arribada/horizon-v3-tools/master/wiki_images/argos1.png)

Now click "Download satellite AOP" and save the file to disk.

To convert this data to the configuration JSON format use the following line:

```
$ sudo artic_bulletin_to_json --file AOP_2019_08_19_10_53_06.txt

{"bulletin": [{"secondsSinceEpoch": 1566170997, "params": [7195.621, 98.569, 322.886, -25.341, 101.3601, 0.0], "satelliteCode": "MA"}, {"secondsSinceEpoch": 1566169463, "params": [7195.651, 98.6984, 336.302, -25.34, 101.3604, 0.0], "satelliteCode": "MB"}, {"secondsSinceEpoch": 1566167445, "params": [7195.586, 98.7004, 345.036, -25.34, 101.3591, 0.0], "satelliteCode": "MC"},{"secondsSinceEpoch": 1566170008, "params": [7226.502, 99.181, 268.188, -25.5, 102.0106, -1.98], "satelliteCode": "19"}, {"secondsSinceEpoch": 1566167176, "params": [7160.249, 98.5406, 112.607, -25.154, 100.6149, 0.0], "satelliteCode": "SR"}]}
```