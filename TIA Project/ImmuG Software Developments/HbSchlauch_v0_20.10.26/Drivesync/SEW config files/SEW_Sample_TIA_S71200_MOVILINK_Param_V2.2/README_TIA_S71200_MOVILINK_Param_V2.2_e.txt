README file for the "TIA S71200 MOVILINK parameter channel" sample project	


This TIA sample project is to illustrate the parameter access regarding various SEW PROFIBUS DP-V1-slaves or PROFINET IO devices.
The project focuses on function block "Par-FB100" (FBD) and "Par-FB111" (SCL), they control data set 47 (PROFIdrive).
Both FBs have the same functionality and interface.

_______________________________________________________________________________


Program structure:

OB1,

OB1/NW1:	CALL FC100 "Par-FB111":
FC100/NW1:	Reading the variable H0/MOVIDRIVE

NW2:	CALL FC200 "Par-FB100"
FC200/NW1: Writing the fixed setpoint N11/MOVIDRIVE
FC200/NW2: Parametrize the Modulation frequency = 16 kHz; Gateway-application with MOVITRAC

	PROFIBUS DP-V1-Master / PROFINET IO-Controller
  I
 	I PROFIBUS DP / PROFINET IO
 	I
	Gateway DFx (DFP21B, DFE32B,..,..)
 	I
 	I  SBUS
 	I_______________________.....
 	MC07_1    MC07_2     MC07_3 SBUS-Address = Sub address


More detailed information can be found in the program itself.

This sample program only demonstrates the basic approach. 
We do not accept legal or other liability for incorrect program functions 
and their consequences!



Status 2.2; July 2022

SVS PASE

SEW-EURODRIVE GmbH & Co KG
