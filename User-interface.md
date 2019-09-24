### Push buttons

The following switches and push buttons are provided:

* DFU mode push button
* Hard reset push button

The DFU button shall operate as follows:

|Tracker state |   Operation |   Action |
|--------------|-------------|----------|
|Power cycle or hard reset | Hold DFU button down while resetting / power cycling |  Enter secure boot DFU mode |
|Operational | Hold DFU button for 1 second and release  |  GPS test |
|Operational | Hold DFU button for 3 seconds and release |  Cellular test |
|Operational | Hold DFU button for 5 seconds and release |  Satellite test |

Upon pressing the RESET button, with the USB cable connected to a PC, the status LED shall indicate the provisioning state accordingly as outlined in LED indicators.
Refer to the section Test modes for more information on the test modes.

## LED indicators

The plastic tracker board shall be fitted with a single RGB status LED. The LED shall be used to indicate the system state during and immediately after start-up.

|LED State | Description | Notes |
|----------|-------------|-------|
|Flashing Red | Fatal device communication error during boot-up <br>Refer to UART debug output trace for more information ||
|Solid Red | Missing configuration file or log file ie provisioning incomplete ||
|Green | Configuration file checks passed | LED will stay on for 5 seconds |
|Flashing White | GPS test fix ||
|Solid White | GPS test fix locked and fixed for minimum required time period. | LED will stay on for 5 seconds |
|Flashing Yellow | Test cellular data connection in progress ||
|Solid Yellow | Test cellular data connection made and IoT message success | LED will stay on for 5 seconds |
|Flashing Blue | Test message to satellite sending in progress ||
|Solid Blue | Test satellite message sent | LED will stay on for 5 seconds |
|Off | Operational ||
|Red - Green - Blue <br>Alternating | Secure bootloader DFU mode ||
