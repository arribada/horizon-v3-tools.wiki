All data set files shall be provided in .csv format. The first line of each file shall contain the field names and subsequent lines of the `.csv` file shall contain the data records for a given data set.

Note that data sets shall grow incrementally over time i.e., historical data is not removed even if the historical data has already been downloaded.

## Device status data set

| Field Name          | Presence            | Type          | Notes            | Status Filter Enable Tag |
|---------------------|---------------------|---------------|--------------------------------|------------|
|"__dt"               | Mandatory           | String        | Delta time since previous logged item | -   |
|"thing_name"         | Mandatory           | String        | The AWS registered thing name associated with the data record | - |
|"timestamp"          | Mandatory           | Integer       | Number of seconds since the epoch | -       |
|"last_log_file_read_pos" | Optional        | Integer       | The last known read position from the log file stored on the tracker device. <br> The information persists across multiple connections and is updated only by the tracker device. | "LAST_LOG_READ_POS" |
|"last_gps_fix_longitude" | Optional | Float | GPS longitude expressed as floating point. | "LAST_GPS_LOCATION" |
|"last_gps_fix_latitude" | Optional | Float | GPS latitude expressed as floating point. | "LAST_GPS_LOCATION" |
|"last_gps_fix_time" | Optional | Integer | Number of seconds since the epoch | "LAST_GPS_LOCATION" |
|"last_cellular_connection" | Optional | Integer | Number of seconds since the epoch | "LAST_CELLULAR_CONNECT" |
|"last_sat_tx" | Optional | Integer | Number of seconds since the epoch | "LAST_SAT_TX" |
|"next_sat_tx" | Optional|  Integer | Number of seconds since the epoch | "NEXT_SAT_TX" |
|"battery_level" | Optional | Integer | Battery charge level 0..100 | "BATTERY_LEVEL" |
|"battery_voltage" | Optional | Integer | Battery voltage ADC reading. | "BATTERY_VOLTAGE" |
|"config_version" | Optional | Integer | Current configuration file version used by tracker device | "CONFIG_VERSION" |
|"fw_version" | Optional | Integer | Current firmware file version used by tracker device | "FW_VERSION" |

## GPS location data set

|Field Name | Presence | Type | Notes | Logging Filter Enable Tag |
|-----------|----------|------|-------|---------------------------|
|"__dt" | Mandatory | String | Delta time since previous logged item | - |
|"thing_name" | Mandatory | String | The AWS registered thing name associated with the data record | - |
|"timestamp" | Mandatory | Integer | Number of seconds since the epoch Derived from either "TIMESTAMP" or "DATETIME". | In either case it shall be converted to a "timestamp" value by the AWS lambda function processing. |
|"longitude" | Mandatory | Float | GPS longitude co-ordinate | "GPS" |
|"latitude" | Mandatory | Float | GPS latitude co-ordinate |"GPS" |
|"height" | Mandatory | Float | GPS height in metres |"GPS"|
|"h_acc" | Mandatory | Float | GPS horizontal accuracy in metres |"GPS"|
|"v_acc" | Mandatory | Float | GPS vertical accuracy in metres |"GPS"|
|"ttff" | Optional | Integer | Time To First Fix in seconds |"GPS"|

## Battery data set

|Field Name | Presence | Type | Notes | Logging Filter Enable Tag |
|-----------|----------|------|-------|---------------------------|
|"__dt" | Mandatory | String | Delta time since previous logged item | - |
|"thing_name" | Mandatory | String | The AWS registered thing name associated with the data record | - |
|"timestamp" | Mandatory | Integer | Number of seconds since the epoch | - |
|"battery_level" | Optional | Integer || "BATTERY_LEVEL" |
|"battery_voltage" | Optional | Integer || "BATTERY_VOLTAGE" |

## AWS device shadow JSON record format

```
{
    "device_update": {
        "configuration_update": { "url": { "domain": string, "port": number, "path": string }, "version": number },
        "firmware_update": { "url": { "domain": string, "port": number, "path": string }, "version": number },
    },
    "device_status": {
        "last_gps_location": { "longitude": float, "latitude": float, "timestamp": number },
        "last_cellular_connected_timestamp": number, # UTC time of when tracker connected as timestamp
        "last_sat_tx_timestamp": number, # Last satellite transmission (prepass) timestamp
        "next_sat_tx_timestamp": number, # Computation of next prepass window timestamp
        "battery_level": number, # Last battery level 0..100
        "battery_voltage": number, # Last battery voltage (from ADC)
        "configuration_version": number, # Last configuration version 0..N
        "firmware_version": number, # Last firmware version 0..N
        "last_log_file_read_pos": number, # Log file read seek position offset
    }
}
```

Note that the "`device_update`" field is manipulated by the `aws_config` tool via the `--configuraton_update` and `--firmware_update` options. It should not be set directly.
The "`device_status`" field may be set using the `--update_status` option to the `aws_config` tool. It shall also be updated whenever the tracker board connects to the IOT service.

Note that when a tracker board is first provisioned, only the `last_log_file_read_pos` parameter shall be present with an initial value of 0.
