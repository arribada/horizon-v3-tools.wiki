The log_parse tool shall generate log output using the following JSON format:

```
{
    "DateTime": {
        "seconds": number,
        "month": number,
        "hours": number,
        "year": number,
        "minutes": number,
        "day": number
    },
    "Timestamp": {
        "timestamp": number
    },
    "TimeToFirstFix": {
        "ttff": number # Time in milliseconds to acquire first GPS fix
    },
    "GPSPosition": {
        "accuracyHorizontal": number, # Estimated horizontal accuracy in metres
        "accuracyVertical": number, # Estimated vertical accuracy in metres
        "latitude": number, # Latitude degrees
        "iTOW": number, # iTOW time in seconds
        "longitude": number, # Longitude degrees
        "height": number # Height in metres
    },
    "Surfaced": { # Salt water switch "surfaced" detection event
    },
    "Submerged": { # Salt water switch "submerged" detection event
    },
    "BatteryCharge": {
        "charge": number # Charge level indicator 0..100
    },
    "BatteryVoltage": {
        "voltage": number # Battery voltage reading from ADC
    },
    "BluetoothEnable": {
        "cause": number
    },
    "BluetoothDisable": {
        "cause": number
    },
    "BluetoothConnected": {
    },
    "BluetoothDisconnected": {
        "cause": number
    },
    "GPSOn": { # Logged whenever the GPS device is woken up
    },
    "GPSOff": { # Logged whenever the GPS device is shutdown
    },
    "Startup": {
        "cause": string # Hex string of RCC.CSR register value on ARM processor
    },
    "SoftWatchdog": {
        "watchdogAddress": string # Hex address of PC before the soft WDOG triggered
    },
    "IOTConfigUpdate": { # Notification an IOT configuration file update was received
        "version": number,
        "file_length": number
    },
    "IOTFirmwareUpdate": { # Notification an IOT firmware file update was received
        "version": number,
        "file_length": number
    },
    "IOTErrorCode": { # Notification of error code when an IOT error occurs
        "error_code": number
    },
    "IOTStatus": {
        "status": string, # Indication of current IOT connectivity status
    }
}
```