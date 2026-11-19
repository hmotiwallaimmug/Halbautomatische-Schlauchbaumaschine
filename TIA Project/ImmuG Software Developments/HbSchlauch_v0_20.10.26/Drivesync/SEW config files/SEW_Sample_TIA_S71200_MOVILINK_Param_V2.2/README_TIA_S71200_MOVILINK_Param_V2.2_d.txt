README-Datei zum TIA-Beispielprojekt "TIA S71200 MOVILINK_Parameterkanal"	

In diesem S7-Projekt wird beispielhaft der Parameterzugriff auf verschiedene 
SEW-Gerätefamilien gezeigt, die am PROFIBUS DP-V1 oder PROFINET IO angebunden sind. Im Mittelpunkt stehen dabei der Funktionsbausteine 
"PAR-FB100" (in FUP) und "PAR-FB111" (in SCL), die beide den Datensatz 47 (PROFIdrive) bedienen.
Die Schnittstelle und Funktionsweise beider FBs ist gleich.

_______________________________________________________________________________


Programmstruktur:

OB1, 

OB1/NW1:	CALL FC100 "Par-FB111":
FC100/NW1:	Lesen der Variable H0/MOVIDRIVE

NW2:	CALL FC200 "Par FB100"
FC200/NW1: Schreiben des Festsollwertes N11/MOVIDRIVE B
FC200/NW2: Modulationsfreuqnz = 16kHz parametrieren; Gateway-Applikation mit MOVITRAC B

	PROFIBUS DP-V1-Master / PROFINET IO-Controller
  I
 	I PROFIBUS DP / PROFINET IO
 	I
	Gateway DFx (DFP21B, DFE32B,..,..)
 	I
 	I  SBUS
 	I_______________________.....
 	MC07_1    MC07_2     MC07_3 SBUS-Adresse = Subadresse


Weiterführende Informationen sind im Programm dokumentiert.

Dieses Programmbeispiel zeigt nur die prinzipielle Vorgehensweise.
Für fehlerhafte Programmfunktionen und deren Folgen
kann weder eine juristische, noch irgendeine Haftung übernommen werden.



Stand 2.2; Juli 2022

SVS PASE

SEW-EURODRIVE GmbH & Co KG
