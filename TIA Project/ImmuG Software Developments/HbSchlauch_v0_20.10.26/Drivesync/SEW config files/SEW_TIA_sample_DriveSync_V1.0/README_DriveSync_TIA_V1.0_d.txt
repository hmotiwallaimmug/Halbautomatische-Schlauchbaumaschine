README-Datei zum TIA-Beispielprojekt DriveSync	

Dieses TIA-Projekt dient als Beispielprogramm zur Ansteuerung des Applikationsmoduls
"DriveSync" für die Gerätereihen MOVIDRIVE in Technologieausführung .

Im PROFINET-Netzwerk sind beispielhaft jeweils ein S712xx-und ein S73xx-Controller eingebunden.
Der Gerätenamen der MOVIDRIVEs weist darauf hin, welchem S7-Controller der Antrieb zugewiesen ist und welche Funktion der Antrieb im Synchronlauf hat.
(_S71xxx_Master,_S71xxx_Slave,_S73xx_Master, _S73xx_Slave)


Nach einer Inbetriebnahme des Applikationsmoduls können die Prozeßdaten im 
Monitor des Applikationsmoduls visualisiert werden. Weitere Informationen wie 
z.B. die Kodierung der Prozeßdaten sind in der Onlinehilfe der MOVITOOLS 
dokumentiert.

Eingänge der FC:
"DRIVE_IO_ADDRESS": Anfangsadresse des E/A-Bereichs (S73xx) oder HW_Kennung (S71xxx) => Hardwarekonfiguration
"INHIBIT" = True: Achse freigegeben; false = Achse in Reglersperre (analog zu 
DI00)
"ENABLE" = true: Freigabe; false: Schnellstopp (analog zu DI01)
"RESET": Fehler quittieren (DI02)
"Start_Pos_Ref" = True angewählte Funktion (Positionierung oder Referenzierung 
wird gestartet; False = Funktion wird unterbrochen)
Die Betriebsart wird mit den Eingängen "Jog_plus, Jog_minus; 
Ref_travel, Positioning und Synchron angewählt.
"SET_ZEROPOINT": Nullpunkt setzen
"ACTIVATE_OFFSET": Offsetbearbeitung anstoßen
"SETPOINT_POS": Positionssollwert (DINT) in Anwendereinheit.
Die Anwendereinheit ist abhängig von der Inbetriebnahme des Applikationsmoduls
"SETPOINT_SPEED": Positioniergeschwindigkeit (INT) in rpm / Anwendereinheit
"RAMP": Rampe (INT) in ms bezogen auf 3000 rpm
"OFFSET": Offset in Anwendereinheit

Ausgänge der FC
Ist die Datenübertragung/PROFIBUS gestört, so werden alle Ausgänge abgelöscht.
=> "COMMUNICATION_OK = false (selbstquittierend)
"FAULT_OF_AXIS" = true: Ein Fehler steht an.
"WARNING_OF_AXIS" = true: Eine Warnung steht an.
"INVERTER_READY" = true: Es liegt kein Fehler vor & Netzspannung EIN"
"REFERENCED" = true: Die Achse ist referenziert
TARGET_POS_REACHED" = true: Die Zielposition ist erreicht.
"SWITCH_RIGHT" = true rechter Endschalter ist angefahren
"SWITCH_LEFT" = true linker Endschalter ist angefahren
"MOTOR_TURNING" = true Motor dreht
"AXIS_SYNCHRON" = die Achse ist synchronisiert
"OFFSET_BUSY: = Offsetbearbeitung aktiv


"FAULT_NO" <> 0: Die Fehlercodes sind im Systemhandbuch dokumentiert und werden 
in den MOVITOOLS (Status, Busmonitor) angezeigt.
"INVERTER_STATUS" Status des FU (1,2,10)
"ACTUAL_POSITION": Positionsistwert (DINT) in Anwendereinheit.
"ACTUAL_SPEED": Istgeschwindigkeit (INT) in rpm
"ACTUAL_CURRENT": Stromistwert (Wirkstrom) in Prozent vom Gerätenennstrom
"ACTUAL_DIF": Positionsdifferenz Master-Slave


Hinweis: Endschalter freifahren (F27):
Ist ein Endschalter angefahren, so wird die Achse mit Notstopp stillgesetzt 
und F27 gemeldet. Wählen Sie richtungsabhängig Tippen_plus bzw. Tippen_minus 
an. Der Antrieb wird dadurch automatisch mit der Motordrehzahl von P902 
freigefahren

Weiterführende Informationen sind im Programm dokumentiert.

Dieses Programmbeispiel zeigt nur die prinzipielle Vorgehensweise.
Für fehlerhafte Programmfunktionen und deren Folgen
kann weder eine juristische, noch irgendeine Haftung übernommen werden.



Stand 1.0 ; Mai 2019

SE-PAS

SEW-EURODRIVE GmbH & Co KG
