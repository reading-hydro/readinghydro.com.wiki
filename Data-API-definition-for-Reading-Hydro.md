# Data API definition for Reading Hydro

Data sources currently are:
* "plc" for the PLC data via hydro-pi; 
* "ttn" for the TTN environment data - namely Elsys ERS, Netvox door sensor, and Zenner smoke detector
* "setlevel" for the agreed "Set Level"  - which is something the lock-keeper can tell us to adjust.
* "sluice" for the sluice gate sensor - which shows how many mm the sluice gate is opened.
* "meter" for the electricity meter readings - import and export values.

The api is also presented on port 9445, so can be accessed by https://readinghydro.org:9445/api/... 

The design of this API allows for the possible future addition of other data sources.  

The API also tells us whether the Turbine Hall alarms are currently active, and this can be set by the Ops team. URL for this is /api/th_alarms   

## Data from the Hydro Control Panel

|Endpoint  - URL starts as: https://readinghydro.org | POST/GET | Purpose | Expects | Returns |
|--------------------------------|----------|---------|---------|---------|
|/api/plc/current | GET | Returns the most recent JSON formatted record from the Hydro control panel (PLC) |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
|/api/plc/today | GET | Returns all of today’s records from the Hydro control panel (PLC) as a JSON array |  | Success: StatusOK (200) Failure:  StatusInternalServerError (500) if it hits a problem |
| /api/plc/since/{startDate} | GET | Returns all records from the Hydro control panel (PLC) since the given date as a JSON array | startDate is formatted as yyyymmdd, e.g: https://readinghydro.org/api/plc/since/20210701 to see records since 1st July 2021 | Success: StatusOK (200) Failure: StatusBadRequest (400) if the date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/plc/between/{startDate}/{endDate} | GET | Returns all records from the Hydro control panel (PLC) between the given dates as a JSON array | startDate and endDate are formatted as yyyymmdd, e.g https://readinghydro.org/api/plc/between/20210701/20210708  to see records between 1st and 8th July 2021 | Success: StatusOK (200) Failure: StatusBadRequest (400) if either date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/plc/all | GET | Returns all stored records from the Hydro control panel (PLC) as a JSON array |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |


The data will be returned in JSON format as follows.  Please note that the “received_at” date/time is set to ISO format and shows UTC rather than UK local time - so to the eye it looks to be an hour early during BST.  Also with JSON the order of key:value pairs is not always guaranteed.
```javscript
{“received_at”:”2021-08-09T10:41:49.426372Z", downstream":35.398,"forebay_1":35.513, "forebay_2":35.492,"upstream":36.758,
"gen1_power_kw":0,"gen1_drive_rpm":0,"gen1_screw_rpm":0,"gen1_torque":0,"gen1_inverter_amp":0,"gen1_flow_ls":0,
"gen1_energy_mwh":0.2,"gen1_total_flow_m3":86592,"gen1_gearbox_temp":18.8,"gen1_operating_hours":12,
"gen2_power_kw":0,"gen2_drive_rpm":0,"gen2_screw_rpm":0,"gen2_torque":0,"gen2_inverter_amp":0,"gen2_flow_ls":0,
"gen2_energy_mwh":0.1,"gen2_total_flow_m3":32617,"gen2_gearbox_temp":18.6,"gen2_operating_hours":3,
"room_temp":22.2,"control_panel_temp":27.8}
````

Where multiple data points are requested these are returned as a JSON array. The normal interval between readings is 10 minutes. But if you request large time period you will get either average hour readings, or daily average readings. This is to manage the volume of data returned. If the requested data period is greater than 336 hours, then hourly averages are returned, if greater than 2232 hours then daily average is returned. 

```javascript
[{"received_at":"2021-08-29T13:30:41.038966Z","downstream":35.328,"forebay_1":35.517,"forebay_2":35.498,"upstream":36.787,
"gen1_power_kw":0,"gen1_drive_rpm":0,"gen1_screw_rpm":0,"gen1_torque":0,"gen1_inverter_amp":0,"gen1_gearbox_temp":17.4,
"gen1_flow_ls":0,"gen1_energy_mwh":0,"gen1_total_flow_m3":125271,"gen1_operating_hours":18,"gen2_power_kw":0,"gen2_drive_rpm":0,
"gen2_screw_rpm":0,"gen2_torque":0,"gen2_inverter_amp":0,"gen2_gearbox_temp":17.3,"gen2_flow_ls":0,"gen2_energy_mwh":0,
"gen2_total_flow_m3":60335,"gen2_operating_hours":7,"room_temp":19.1,"control_panel_temp":27.8},
{"received_at":"2021-08-29T13:20:41.016267Z","downstream":35.323,"forebay_1":35.518,"forebay_2":35.497,"upstream":36.791,
"gen1_power_kw":0,"gen1_drive_rpm":0,"gen1_screw_rpm":0,"gen1_torque":0,"gen1_inverter_amp":0,"gen1_gearbox_temp":17.4,
"gen1_flow_ls":0,"gen1_energy_mwh":0,"gen1_total_flow_m3":125271,"gen1_operating_hours":18,"gen2_power_kw":0,"gen2_drive_rpm":0,
"gen2_screw_rpm":0,"gen2_torque":0,"gen2_inverter_amp":0,"gen2_gearbox_temp":17.3,"gen2_flow_ls":0,"gen2_energy_mwh":0,
"gen2_total_flow_m3":60335,"gen2_operating_hours":7,"room_temp":19,"control_panel_temp":27.7},

    <snip>

{"received_at":"2021-08-29T00:00:40.341201Z","downstream":35.321,"forebay_1":35.519,"forebay_2":35.497,"upstream":36.802,
"gen1_power_kw":0,"gen1_drive_rpm":0,"gen1_screw_rpm":0,"gen1_torque":0,"gen1_inverter_amp":0,"gen1_gearbox_temp":18.5,
"gen1_flow_ls":0,"gen1_energy_mwh":0,"gen1_total_flow_m3":125271,"gen1_operating_hours":18,"gen2_power_kw":0,"gen2_drive_rpm":0,
"gen2_screw_rpm":0,"gen2_torque":0,"gen2_inverter_amp":0,"gen2_gearbox_temp":18.4,"gen2_flow_ls":0,"gen2_energy_mwh":0,
"gen2_total_flow_m3":60335,"gen2_operating_hours":7,"room_temp":17.6,"control_panel_temp":27.9}]
```

## Data from The Things Network - the environment sensor, door sensor and smoke detector

| Endpoint  - URL starts as: https://readinghydro.org | POST/GET | Purpose | Expects | Returns |
|-------------------------------------------------------------|----------|---------|---------|---------|
| /api/ttn/current | GET | Returns the most recent JSON formatted record from the TTN sensors |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
| /api/ttn/today | GET | Returns all of today’s records from the TTN sensors as a JSON array |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
| /api/ttn/since/{startDate} | GET | Returns all records from the TTN sensors since the given date as a JSON array | startDate is formatted as yyyymmdd, e.g: https://readinghydro.org/api/plc/since/20210701 to see records since 1st July 2021 Success: StatusOK (200) Failure: StatusBadRequest (400) if the date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/ttn/between/{startDate}/{endDate} | GET | Returns all records from the TTN sensors between the given dates as a JSON array startDate and endDate are formatted as yyyymmdd, e.g https://readinghydro.org/api/plc/between/20210701/20210708  to see records between 1st and 8th July 2021 | Success: StatusOK (200) Failure: StatusBadRequest (400) if either date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/ttn/all | GET | Returns all stored records from the TTN sensors as a JSON array |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |


The data will be returned in JSON format as follows.  Please note that the “received_at” date/time is set to ISO format and shows UTC rather than UK local time - so to the eye it looks to be an hour early during BST.  Also with JSON the order of key:value pairs is not always guaranteed.

```javascript
{ “received_at”:”2021-08-09T10:41:49.426372Z", device_id:”rdg-hydro-ers001”, “light”: 10, “motion”: 11, “temperature”: 12.3, “humidity”: 13, “vdd”: 14,
 “doorStatus”: “closed”, "smokeStatus": "Surrounding area monitoring"}  
```
  

## Data from the sluice gate sensor

| Endpoint  - URL starts as: https://readinghydro.org | POST/GET | Purpose | Expects | Returns |
|-------------------------------------------------------------|----------|---------|---------|---------|
| /api/sluice/current | GET | Returns the most recent JSON formatted record from the sluice gate sensor |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
| /api/sluice/today | GET | Returns all of today’s records from the sluice gate sensor as a JSON array |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
| /api/sluice/since/{startDate} | GET | Returns all records from the sluice gate sensor since the given date as a JSON array | startDate is formatted as yyyymmdd, e.g: https://readinghydro.org/api/sluice/since/20210701 to see records since 1st July 2021 Success: StatusOK (200) Failure: StatusBadRequest (400) if the date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/sluice/between/{startDate}/{endDate} | GET | Returns all records from the sluice gate sensor between the given dates as a JSON array startDate and endDate are formatted as yyyymmdd, e.g https://readinghydro.org/api/sluice/between/20210701/20210708  to see records between 1st and 8th July 2021 | Success: StatusOK (200) Failure: StatusBadRequest (400) if either date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/sluice/all | GET | Returns all stored records from the sluice gate sensor as a JSON array |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |


The data will be returned in JSON format as follows.  Please note that the “date” date/time is set to ISO format and shows UTC rather than UK local time - so to the eye it looks to be an hour early during BST.  Also with JSON the order of key:value pairs is not always guaranteed. This is the time provided by the clock on the meter itself, which may drift as it is free running and not synchronised.  Also note that gate_raised_mm can show a small negative number when the sluice gate is closed.

```javascript
{"date":"2022-02-17T12:58:06Z","sensor":"sluice_2","gate_raised_mm":18, "accuracy_mm":6}  
```
  

## Data from the electricity meter

| Endpoint  - URL starts as: https://readinghydro.org | POST/GET | Purpose | Expects | Returns |
|-------------------------------------------------------------|----------|---------|---------|---------|
| /api/meter/current | GET | Returns the most recent JSON formatted record from the electricity meters. We have 2 meters so 2 records are returned. |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
| /api/meter/today | GET | Returns all of today’s records from the electricity meters as a JSON array |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
| /api/meter/since/{startDate} | GET | Returns all records from the electricity meters since the given date as a JSON array | startDate is formatted as yyyymmdd, e.g: https://readinghydro.org/api/meter/since/20210701 to see records since 1st July 2021 Success: StatusOK (200) Failure: StatusBadRequest (400) if the date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/meter/between/{startDate}/{endDate} | GET | Returns all records from the electricity meters between the given dates as a JSON array startDate and endDate are formatted as yyyymmdd, e.g https://readinghydro.org/api/meter/between/20210701/20210708  to see records between 1st and 8th July 2021 | Success: StatusOK (200) Failure: StatusBadRequest (400) if either date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/meter/all | GET | Returns all stored records from the electricity meters as a JSON array |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |


The data will be returned in JSON format as follows.  Please note that the “date” date/time is set to ISO format and shows UTC rather than UK local time - so to the eye it looks to be an hour early during BST.  Also with JSON the order of key:value pairs is not always guaranteed. The original meter is 70150046 this reads the total energy imported and exported since commissioning. The second meter, OB737 shows the electricity generated before parasitic loads.

```javascript
[{"date":"2025-02-18T15:00:13Z","meter":"OB737","import":4.6,"export":424700.1},
{"date":"2025-02-18T15:00:05Z","meter":"70150046","import":2538.458,"export":856210.8}]
```

## Data from the Set Level - authorisation from the lock-keeper

| Endpoint  - URL starts as: https://readinghydro.org | POST/GET | Purpose | Expects | Returns |
|-------------------------------------------------------------|----------|---------|---------|---------|
| /api/setlevel/current | GET | Returns the most recent JSON formatted record for the Set Level |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |
| /api/setlevel/between/{startDate}/{endDate} | GET | Returns all records for the Set Level between the given dates as a JSON array startDate and endDate are formatted as yyyymmdd, e.g https://readinghydro.org/api/setlevel/between/20210701/20210708  to see records between 1st and 8th July 2021 | Success: StatusOK (200) Failure: StatusBadRequest (400) if either date is invalid. StatusInternalServerError (500) if it hits a problem |
| /api/setlevel/change| POST | Adds a new Set Level record into the database |  | Success: StatusOK (200) Failure: StatusInternalServerError (500) if it hits a problem |

The data will be returned in JSON format as follows.  Please note that the “timestamp” date/time is set to ISO format and shows UTC rather than UK local time - so to the eye it looks to be an hour early during BST.  Also with JSON the order of key:value pairs is not always guaranteed.

```javascript
{ “timestamp”:”2021-08-09T10:41:49.426372Z", userid:”mark”, “level”: 36.737}  
```

## Conversion of the JSON into .csv

The JSON array can easily be turned into a Comma Separated Variable (.csv) file using the jq utility

```bash
curl https://readinghydro.org/api/meter/all | jq -r '.[] | [.date, .meter, .import, .export] | @csv'
```

## Interpretation of the data values

The torque is the percentage of the available generator torque used and is calculated by the inverter. If you wanted to display this as Nm you can convert it as a percentage of 193.2Nm.

The power output displayed on the control panel is measured by the inverters at the generator connection points. Therefore, when operating at full power, it is representative of the Total Installed Capacity (TIC) of the system, Refer to Ofgem documentation for the exact definition. Essentially this is the maximum power that the plant can operate at before any on-site loads or losses. During operation the plant has to power the control panel, inverters, cooling fans, solenoids, hydraulics, building services etc. These loads are all connected between the Generator connection and the Grid Meter, therefore they are deducted from the TIC.

| Value | Description |
|-------|-------------|
| Power Generation (kW) | Electrical power being generated in thousands of watts (kilowatts). |
| Screw Speed (RPM) | The number of revolutions the screw turbine makes per minute. |
| Drive Speed (RPM) | The number of revolutions the drive makes per minute.  A gearbox converts the screw speed to the much higher drive speed that is needed to run the generator at optimal efficiency. |
| Inverter Amps | the the current in Amperes at the inverter output. this is the total across the 3 phases. |
| flow ls | the amount of water passing through the turbines in Liters per second |
| Energy MWh | Total electrical power generated since commissioning |
| Total Flow | The total amount of water through the turbine since commissioning (Cubic Meters) 1m^3 = 1,000l |
| Total Operating (Hours) | The total number of hours that this turbine has been operating since it was commissioned. |
| Upstream (metres AOD) | The level of the river upstream of the hydro plant. AOD means ‘above ordnance datum’. The ordnance datum is a fixed reference level from which vertical heights on maps are measured. |
| Downstream (metres AOD) | The level of the river downstream of the hydro plant. AOD means ‘above ordnance datum’. The ordnance datum is a fixed reference level from which vertical heights on maps are measured. A more accurate version of Sea Level. |
| Head (metres) | This is the difference between the upstream and downstream water levels, which is the distance the water falls going over the weir. The head needs to be above an agreed level for the water falling through the turbines to have sufficient force to turn them and thus drive the electrical generators. |
| Temperature | The temperature inside the turbine house, in degrees Celsius (centigrade). |
| Relative Humidity | The maximum amount of water vapour that air can hold increases with the temperature of the air. Relative humidity is the amount of water vapour in the turbine house air expressed as a percentage of this maximum. |
| meter import & export | The total electricity imported and exported to the grid in kWh since commissioning. The meter is positioned after parasitic loads used by the equipment but does not include any transmission losses on between the Turbine House and the gid termination point in the Reading Lido. |