README file for the "DriveSync" S7 sample project 	

This TIA project serves as an example program to control the application module
"DriveSync" for units of the MOVIDRIVE series in application variants.

For example, one S7-12xx controller and one S73xx controller are integrated in PROFINET.
The device name of the MOVIDRIVEs indicates to which S7 controller the drive is assigned and which function the drive has in the synchronous operation.
(_S71xxx_Master, _S71xxx_Slave, _S73xx_Master, _S73xx_Slave)


It's possible to display the process data in the monitor 
after startup of the application module. You will find additional 
information, such as coding of the process data, in the MOVITOOLS online help.

FC inputs:
"DRIVE_IO_ADDRESS": Start address of the I/O area (S73xx) od Hardware_Identifier (S71xxx) => Hardware configuration
"INHIBIT" = True: drive enabled; false = drive inhibit (similar to DI00)
"ENABLE_STOP" = true: enabled; false: stop
"RESET": Confirm error
Select the operating mode with the inputs "Jog_plus_mode, Jog_minus_mode; 
Ref_travel, Positioning_mode and Synchronized Mode.
"START_POS_REF": Start positiong or reference travel
"SETPOINT_POS": Position setpoint (DINT) in user unit.
The user unit depends on the startup of the "DriveSync"
"SETPOINT_SPEED": Positioning speed (INT) in rpm
"RAMP": in ms
"OFFSET": Offset in user unit.

FC outputs:
If the data transmission is disrupted, all outputs will be deleted.
=> "COMMUNICATION_OK = false (self-confirming)
"FAULT_OF_AXIS" = true: An error is present.
"WARNING_OF_AXIS" = true: A warning is present.
"INVERTER_READY" = true: There is no error & mains voltage ON"
"REFERENCED" = true: The axis is referenced 
TARGET_POS_REACHED" = true: Target position has been reached.
"SWITCH_RIGHT" = true:limit switch CW approached
"SWITCH_LEFT" = true: limit switch CCW approached
"MOTOR_TURNING" = the shaft is turning
"AXIS_SYNCHRON": Axis is synchronized
"MODE_ACTIVE" = 1 mode is selected 
"FAULT_NO" <> 0: The error codes are listed in the system manual and are 
displayed in MOVITOOLS (status, bus monitor).
"INVERTER_STATUS": inverter status (1,2,10)
"ACTUAL_POSITION": Actual position (DINT) in user unit.
"ACTUAL_SPEED": Actual speed (INT) in rpm
"ACTUAL_CURRENT": Actual current (effective current) as percentage of rated 
unit current
"ACTUAL_DIF": Lag distance in user unit

Note: Exit limit switch (F27):
If a limit switch is approached, the axis is stopped with emergency stop 
and F27 is reported. Select Jog_plus or Jog_minus depending on 
direction. The drive will be automatically cleared with motor speed n = 
100 1/min.

More detailed information can be found in the program itself.

This sample program only demonstrates the basic approach. We do not accept legal or other liability for
incorrect program functions and their consequences!



Status 1.0 ; May 2019

SE-PAS

SEW-EURODRIVE GmbH & Co KG
