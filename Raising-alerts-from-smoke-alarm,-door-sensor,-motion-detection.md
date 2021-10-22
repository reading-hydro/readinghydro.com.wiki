# Draft proposal for discussion  
## The challenge  
The turbine room contains a smoke detector, door sensor and motion detector.
We need to alert the duty operators if any of these sensors are triggered as it means something unexpected (and probably bad) has happened in the building.
These will require urgent action whenever they occur.  Consequently an email alert isn't good enough - we need something more intrusive to grab the duty operator's attention.  
  
However, sometimes the door and motion sensors will get triggered because the duty operator or someone else from the team is working on site.  So the duty operator needs a method of suppressing the alerts while work is carried out, otherwise they will be inundated with "motion detected" alerts!  Of course, this means the duty operator also needs to turn the alarms back on once the work has been completed.

## Proposal from the data team meeting 20th Oct 2021  
(Participants: Mark Stanley, Lynda Chater, Sophie Paul, Neil Bonner)
1. Smoke alerts, door sensor alerts and motion alerts will trigger an automated phone call to the duty operator. They will also send an email alert in the normal way.  
__Update: Austin says to use the call-out number. Perfecto!__  
2. We will develop a simple app for your phone which allows the duty operator to turn on/off the alerts for when site visits occur. This will be password protected to make it difficult for anyone not on the team to turn the alarms off remotely.  
__Update: Tony suggests smoke alarm should always be ON__
3. In case the duty operator forgets to turn the alarms back on, they will automatically turn themselves on an hour after the door is shut and there has been no motion detected. 
__Update: Tony suggests an hour is too long and 20 mins should be fine__ 
4. Alerts from these 3 sensors can happen day or night and need to be handled with urgency.  Consequently duty operators must keep their phones with them and not silence the ringtone - we want the alert to wake you up at 3am if there's a fire or a break-in.

## Next steps
This is up for discussion/debate in the Ops team.  Once we have agreed how it works, the Data team will develop and test it before making it operational.
Any comments/suggested improvements to be directed at Mark Stanley on Slack.
