# Current position  
## Alerts system
![Diagram showing how alerts get collected from the control panel and emailed to alerts@readinghydro.org](http://thingitude.com/wp-content/uploads/2021/09/Control-Panel-Alerts.png)

1. The PLC sends alert messages to the touchscreen control panel as and when they occur.  We think there is something like 101 different warnings and alerts.  These are logged on the SD card on the touchscreen control panel.  
1. There is a node-red flow on the Raspberry Pi that checks the alert message log file on the SD card every minute.  If it discovers new records, it checks against a lookup list to see which messages (if any) warrant an email alert.  See below for the current list.  
1. Each new message that warrants an email alert is published on the MQTT broker at readinghydro.org under the topic "hydro-alert"
```javascript
{"Time_ms":"44456735150.8218","MsgProc":"1","StateAfter":"1","MsgClass":"3","MsgNumber":"260000",
"TimeString":"17/09/2021 17:38:37","MsgText":"Invalid password or user name. Logon has failed.",
"sendAlert":true}
message topic= hydro-alert
```
1. The Hydro-collector app on readinghydro.org subscribes to the "hydro-alert" topic.  Any messages that arrive are immediately emailed to alerts@readinghydro.org.  
## Messages that currently trigger an alert email  
If the control panel receives any of the following alert/warning messages, they will be automatically emailed to alerts@readinghydro.com  
`36	River Level Below Q95`   
`37	Emergency Shutdown Request`  
`38	Normal Shutdown Request`  
`40	Hydraulic Pump Failed to Start`  
`41	Hydraulic Pump Tripped`  
`43	G99 Protection Active`  
`44	G99 Maximum Trips Exceded`  
`45	Emergency Stop Active`  
`60	Gate Control Setpoints Error`  
`61	River Level Startup Settings Error`  
`62	Forebay Flood Level Reached`  
`67	Emergency Shutdown Request from HMI`  
`68	Forebay Shutdown  Level Reached`  
`69	Room fan  Tripped`  
`70	Auto Restart Disabled due to a  fault`  
`71	 Auto Restart Disabled due to too many failed starts`  
`80	Panel Temperature Temperature Sensor High Alarm Active`  
`106	Gearbox 1 Temperature High High Alarm Active`  
`117	Screw 1 Bottom Bearing Red Alarm`  
`119	Screw 1 Top Bearing Red Alarm`  
`121	Screw 1 Gearbox Red Alarm`  
`123	Screw 1 Generator Red Alarm`  
`127	Gearbox 1 Ventfan Failed to Run`  
`128	Gearbox 1 Ventfan Tripped`  
`135	Generator 1 Over Generation Alarm`  
`136	Generator 1 Under Generation Alarm`  
`143	Generator 1 VSD Communications Fault`  
`152	Generator 1 Brake Failed to Release`  
`153	Generator 1 Brake Detected While Running`  
`154	Generator 1 Not Running`  
`155	Generator 1 Brake Switch Not Detected When Drive Stopped`  
`158	Generator 1 Excesive Flow  Calculated`  
`160	Generator 1 Screw Overspeed`  
`197	Screw 2 Bottom Bearing Red Alarm`  
`199	Screw 2 Top Bearing Red Alarm`  
`201	Screw 2 Gearbox Red Alarm`  
`203	Screw 2 Generator Red Alarm`  
`207	Gearbox 2 Ventfan Failed to Run`  
`208	Gearbox 2 Ventfan Tripped`  
`215	Generator 2 Over Generation Alarm`  
`216	Generator 2 Under Generation Alarm`  
`223	Generator 2 VSD Communications Fault`  
`232	Generator 2 Brake Failed to Release`  
`233	Generator 2 Brake Detected While Running`  
`234	Generator 2 Not Running`  
`235	Generator 2 Brake Switch Not Detected When Drive Stopped`  
`238	Generator 2 Excesive Flow  Calculated`  
`240	Generator 2 Screw Overspeed`  
`260000	Invalid password or user name. Logon has failed.`  

**Note that if the message is not on the list, then it will not be emailed.**

