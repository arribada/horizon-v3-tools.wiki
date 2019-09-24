A number of test modes can be activated prior to deployment in order to check that the hardware and overall system configuration are functioning correctly. It is recommended to use the --test_mode option to enable these tests prior to unplugging the USB cable.

Below is an example command for enabling the GPS and cellular test modes:

```
tracker_config --test_mode GPS,CELLULAR
```

Note that the test modes will not become active until the USB cable is unplugged. The progress of the test modes can be tracked using the status LED.

### Maximizing GPS TTFF performance

In order to maximize the TTFF performance of the GPS module, it is recommended that a complete ephemeris is obtained after the first GPS fix is made. This generally requires a certain period of time to elapse (with continual GPS lock) that is sufficient for the GPS device to obtain the ephemeris data from all satellites in view.

This can be accomplish using GPS test mode. For example, setting the testFixHoldTime parameter to 60 would prevent the tracker from shutting down until a period of 60 seconds of continuous GPS lock have elapsed during GPS test mode.

In order to aid the end user, the LED indicator can be used to ascertain the status of the GPS test mode process:

* LED flashing green - waiting for GPS test fix or GPS test fix lost during hold period
* LED solid green - fix found, waiting for hold period to elapse
* LED off - hold period elapsed with continual GPS lock

### Checking IOT cellular connectivity

In order to ensure that the cellular connectivity is working properly, it is recommended to activate cellular test mode on start up. This will execute a complete status and logging update cycle.

### Sending a satellite test message

While it can not be guaranteed that satellites will be in view of the tracker board, it is still possible to transmit a single satellite test message using the satellite test mode. This can at least confirm that the hardware is functional.