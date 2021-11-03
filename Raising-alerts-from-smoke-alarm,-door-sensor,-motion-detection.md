# Proposal agreed between Ops team and Data team  
## The challenge  
The turbine room contains a smoke detector, door sensor and motion detector.
We need to alert the duty operators if any of these sensors are triggered as it means something unexpected (and probably bad) has happened in the building.
These will require urgent action whenever they occur.  Consequently an email alert isn't good enough - we need something more intrusive to grab the duty operator's attention.  
  
However, sometimes the door and motion sensors will get triggered because the duty operator or someone else from the team is working on site.  So the duty operator needs a method of suppressing the alerts while work is carried out, otherwise they will be inundated with "motion detected" alerts!  Of course, this means the duty operator also needs to turn the alarms back on once the work has been completed.

## Proposal from the data team meeting 20th Oct 2021  
(Participants: Mark Stanley, Lynda Chater, Sophie Paul, Neil Bonner)
1. Smoke alerts, door sensor alerts and motion alerts will trigger an automated phone call to the duty operator. They will also send an email alert in the normal way.  
__Update: Austin says to use the call-out number. Agreed__  
2. We will develop a simple app for your phone which allows the duty operator to turn on/off the alerts for when site visits occur. This will be password protected to make it difficult for anyone not on the team to turn the alarms off remotely.  
__Update: Tony suggests smoke alarm should always be ON - Agreed__ 
3. In case the duty operator forgets to turn the alarms back on, they will automatically turn themselves on an hour after the door is shut and there has been no motion detected. 
__Update: Tony suggests an hour is too long and 20 mins should be fine - Agreed__ 
4. Alerts from these 3 sensors can happen day or night and need to be handled with urgency.  Consequently duty operators must keep their phones with them and not silence the ringtone - we want the alert to wake you up at 3am if there's a fire or a break-in.

## Next steps
This has been discussed and updated with suggestions from the Ops team.  The Data team will now design, develop and test it before making it operational.

## Suggested design (for discussion in the data team)
Mark proposes the following:
1. We use Twilio to create the Voice calls to the call-out number.  Twilio can also do SMS in case that is desirable in the future.  
2. Update Hydro-Collector app and the database so we can have some rules about what triggers an alert, and the database will also hold the current alarm-on status (true/false).  Any message (PLC, Hydro-alerts, TTN) should be able to trigger any alert type (Email, SMS, Voice call).  TTN alerts (the Alarms for smoke, door and motion) will only be sent if the alarm-on status is true.  
3. Update Hydro-API to have two new features: a HTTP GET request to return the alarm-on status (true/false) and an HTTP POST request to set the alarm-on status.  This will set in the database. __Update: DONE__  
4. In Wordpress, create a separate, private page for the Ops team, that requires a login/password to see.  On this page we can display the useful but private data the Ops team wants to see (see separate discussion) - and the status of the smoke/door/motion sensors as well as whether the Alarms are on or off (using the new HTTP GET request to hydro-api).  
5. On the same private page there will be a toggle button which will allow the Ops team to set the Alarms to On or OFF.  The button will use the HTTP POST request to Hydro-API to change the alarm settings.  

Stuart / Lynda - are you happy with this?  Would you prefer something different?  
I believe there are several Login/Password plugins for Wordpress.  I think it makes sense to use Wordpress rather than write a separate app 