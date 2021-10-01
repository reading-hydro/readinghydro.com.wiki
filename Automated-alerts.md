# Current position  
## Alerts system
![Diagram showing how alerts get collected from the control panel and emailed to alerts@readinghydro.org](http://thingitude.com/wp-content/uploads/2021/09/Control-Panel-Alerts.png)

1. The PLC sends alert messages to the touchscreen control panel as and when they occur.  We think there is something like 101 different warnings and alerts.  These are logged on the SD card on the touchscreen control panel.  
1. There is a node-red flow on the Raspberry Pi that checks the alert message log file on the SD card every minute.  If it discovers new records, it checks against a lookup list to see which messages (if any) warrant an email alert.  See below for the current list.  
1. Each new message that warrants an email alert is published on the MQTT broker at readinghydro.org under the topic "hydro-alert"
```javascript
{"Time_ms":"44456735150.8218","MsgProc":"1","StateAfter":"1","MsgClass":"3",
"MsgNumber":"260000", "TimeString":"17/09/2021 17:38:37",
"MsgText":"Invalid password or user name. Logon has failed.", "sendAlert":true}
```
1. The Hydro-collector app on readinghydro.org subscribes to the "hydro-alert" topic.  Any messages that arrive are immediately emailed to alerts@readinghydro.org.  
## Messages that currently trigger an alert email 
**NOTE: As of 1 Oct 2021 we have changed the logic on the Pi.**  Previously we had an Alerts list of message numbers that should trigger an alert email to be sent.  However, we were unsure that our list of all possible alert messages was complete, and so there was a risk that a previously unknown alert would come from the PLC and the Pi would note trigger an alert email.  So now we have changed the logic to use an Ignore list - we have a list of messages we don't want to trigger an alert, and so any other messages (known or unknown to us) will trigger an alert.  
This means we may discover some more messages we want to ignore.  That's fine we can just add them to the ignore list.  
  
If the control panel receives any of the following alert/warning messages, they will be IGNORED.  Any other messages will be emailed to alerts@readinghydro.com  
`158	Generator 1 Excessive Flow  Calculated`   
`238	Generator 2 Excessive Flow  Calculated`  
`70037	Cannot send e-mail`  

