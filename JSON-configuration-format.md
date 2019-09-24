The raw JSON configuration file format is shown below for the v5 configuration file format.

```
{
    "version": number,
    "system": {
        "deviceName": string
    },
    "gps": {
        "lastKnownPosition": { # Last known GPS location recorded with date and time (read-only)
            "accuracyHorizontal": number,
            "accuracyVertical": number,
            "height": number,
            "iTOW": number,
            "latitude": number,
            "longitude": number,
            "day": number,
            "month": number,
            "year": number,
            "hours": number,
            "minutes": number,
            "seconds": number,
        },
        "logPositionEnable": boolean, # GPS position logging enable
        "logTTFFEnable": boolean, # GPS TTFF logging enable
        "logDebugEnable": boolean, # GPS debug event logging
        "maximumAcquisitionTime": number, # Maximum GPS acqusition on-time (0=>indefinite)
        "scheduledAcquisitionInterval": number, # GPS scheduling period (0=>continuous)
        "scheduledAcquisitionNoFixTimeout": number, # GPS no-fix timeout period (0=>indefinite)
        "testFixHoldTime": number, # Hold period after test GPS fix before shutting down (0=>disabled)
        "maxFixes": number, # Maximum number of fixes to allow in the acquisition period (0=>unlimited, 1=>1 fix, etc)
        # NOTE: This field has no effect when processing the test fix hold time.
        "mode": string # One of { "SWITCH_TRIGGERED", "SCHEDULED", "HYBRID", "ONE_SHOT" }
    },
    "rtc": {
        "syncToGPS": boolean,
        "dateTime": string # Should accept any reasonable time string e.g., "Wed, 21 Feb 2018 16:17:13 GMT"
    },
    "logging": {
        "enable": boolean, # Global logging enable/disable
        "bytesWritten": number, # This attribute is read only
        "fileSize": number, # This attribute is read only
        "fileType": string, # This attribute is read only (LINEAR or CIRCULAR)
        "groupSensorReadingsEnable": boolean, # Try to group log entries with a single timestamp entry
        "syncFramingEnable": boolean, # This attribute is read only
        "hrtEnable": boolean, # Reserved for future use
        "dateTimeEnable": boolean, # Should accept any reasonable time string e.g., "Wed, 21 Feb 2018 16:17:13 GMT"
    },
    "saltwaterSwitch": {
        "logEnable": boolean, # Log enable/disable of saltwater switch submerged and surfaced event transitions
        "hysteresisPeriod": number # Required settling period in seconds for debouncing switch closed events (0=>no debouncing)
    },
    "bluetooth": {
        "deviceAddress": string, # Format shall be "xx:xx:xx:xx:xx:xx" and the upper 2 most MSBs must be set to 1.
        "triggerControl": [ string ], # Permitted options are "REED_SWITCH", "SCHEDULED", "GEOFENCE", "ONE_SHOT"
        "scheduledInterval": number, # Scheduling period in seconds; 0=>CONTINUOUS
        "scheduledDuration": number, # Scheduled duration in seconds; 0=>INDEFINITE
        "advertisingInterval": number, # Expressed in units of 0.625 ms
        "connectionInterval": number, # Expressed in units of 1.25 ms
        "connectionInactivityTimeout": number, # Force connection to drop after inactivity period in seconds
        "phyMode": string, # One of { "1_MBPS", "2_MBPS" }
        "advertisingTags": [ string ], # Permitted options are "LAST_GPS_TIME", "BATTERY_LEVEL", etc
        "logEnable": boolean # Enable/disable logging of BLUETOOTH_xxx log messages
    },
    "accelerometer": {
        "logEnable": boolean, # Enable accelerometer logging
        "config": number, # Reserved for future use
        "highThreshold": number, # Vector magnitude sum high threshold (when TRIGGERED)
        "sampleRate:" number, # Sample rate (when PERIODIC)
        "mode": string, # One of { "PERIODIC", "TRIGGERED" }
        "scheduledAcquisitionInterval": number, # The repetition period in seconds at which acquisitions are started for PERIODIC mode, 0=>continuously
        "maximumAcquisitionTime": number # The period in seconds over which acquisitions are made for PERIODIC mode, 0=>indefinitely
    },
    "pressure_sensor": {
        "logEnable": boolean, # Enable pressure sensor logging
        "sampleRate": number, # Sampling rate for PERIODIC or TRIGGERED modes
        "highThreshold": number, # High threshold (TRIGGERED_BETWEEN or TRIGGERED_ABOVE)
        "lowThreshold": number # Low threshold (TRIGGERED_BELOW, TRIGGERED_BETWEEN)
        "mode": string, # One of { "PERIODIC", "TRIGGERED" }
        "scheduledAcquisitionInterval": number, # The repetition period in seconds at which acquisitions are started for PERIODIC mode, 0=>continuously
        "maximumAcquisitionTime": number # The period in seconds over which acquisitions are made for PERIODIC mode, 0=>indefinitely
    },
    "iot": {
        "enable": boolean, # Enable/disable IoT function
        "logEnable": boolean, # Info/debug logging enable for all IoT functions
        "minBatteryThreshold": number, # Don't activate IoT unless min. battery level threshold is met
        "cellular": {
            "enable": boolean, # Enable/disable the cellular module
            "connectionPriority": number, # 0=>highest, 10=>lowest; for handling radio access contentions (default 0)
            "connectionMode": string, # "2G, "3G", "AUTO"   
            "logFilter": [ string ], # List of logging tag names for sending of outgoing logging data
            "statusFilter": [ string ], # List of status fields to send in a status update
            "maxBackoffInterval": number, # If no cellular coverage is found, the system will use an exponential back-off timer before performing a cell search again. The exponential back-off timer will be capped to this value (seconds). This timer overrides the "maxInterval" timer.
            "gpsScheduleIntervalOnMaxBackoff": number, # The IoT function can modify the GPS scheduling interval if the cellular max backoff interval has occurred (seconds) This allows a more power efficient mode to be activated by increasing the GPS schedule interval when cellular coverage is lost
            "minInterval": number, # Don't try to make a connection if any other radio technology has transmitted within the prior interval (seconds).
            "maxInterval": number, # Max. allowed interval in seconds between updates. This overrides "minUpdates" and forces a connection but only once the "maxBackoffInterval" timer has deactivated.
            "minUpdates": number, # Min. number of (eg GPS) updates to receive before trying to connect 1=>at least 1 update, 2=>at least 2 updates, etc 0=>not permitted
            "checkFirmwareUpdates": boolean, # Allow device to check for firmware updates via IoT cloud
            "checkConfigurationUpdates": boolean, # Allow device to check for configuration updates via IoT cloud domain name
            "port": number, # HTTPS port number for AWS
            "thingName": string, # Unique thingName assigned to this device in AWS. If not specified use "system.deviceName"
            "loggingTopicPath": string, # eg "/topics/#/logging" where # represents the thingName and shall be substituted
            "deviceShadowPath": string, # eg "/things/#/shadow" where # represents the thingName and shall be substituted
        }
    },
    "satellite": {
        "enable": boolean, # Satellite module enable/disable
        "connectionPriority": number, # 0=>highest, 10=>lowest; for handling radio access contentions
        "statusFilter": [ string ], # List of status fields to pack into each transmit message
        "minUpdates": number, # Min. number of updates before transmitting 1=>at least 1 update, 2=>at least 2 updates, etc 0=>not permitted
        "minInterval": number, # Don't try to send a message if any other radio technology has transmitted within the prior interval (seconds).
        "maxInterval": number, # Max. allowed interval in seconds between updates This overrides "minUpdates" setting and forces a transmission as soon as the next satellite window arrives
        "randomizedTxWindow": number # Number of seconds +/- about predicted transmission window to randomise eg 30 means randomise within +/- 30 seconds
        "artic": {
            "deviceIdentifier": string, # Artic specific configuration for device identifier (typically 7 hex bytes)
            "bulletin": [ string ] # List of bulletin string entries, one per satellite
        }
    }
}
```

Note that the above JSON configuration record format is subject to change in future releases.