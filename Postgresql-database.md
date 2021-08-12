# Introduction
We are storing a history of data from the Hydro control panel and environment sensor in the hydro building.
The data is stored in a Postgresql (v11) database on the readinghydro.org server.

# Installation of Postgresql
Here's how I set things up.  To repeat this you will need ssh and sudo powers on the server.
1. `sudo apt-get install postgresql`
This installs postgresql onto the server.  Ignore the instruction at the end to run pg_ctlcluster 11 main start - this only starts it once, whereas we want it always running, even after reboot.  So we start it as a service:
2. `sudo service start postgresql`
Next we need to create a user to own the database:
3. `sudo adduser hydrodbuser`
4. `sudo su - postgres`
This switches user to the postgres user.  From here we create a postgres database user and create the database called hydrodb owned by hydrodbuser:
5. `createuser --pwprompt hydrodbuser`
6. `createdb -O hydrodbuser hydrodb`
I used a script to create the database tables (it is a replica of one I made earlier) - see restore.sql
Use the script as the postgres user as follows:
7. `psql`
8. `\i /path/to/restore.sql`
9. `\q`
Then to check it has worked:
10. `psql hydrodb`
11. `\d`
This should display the tables as follows:

Schema  |          Name          |  Type    |    Owner  
--------+------------------------+----------+-------------  
public_ | data_feeds ____________ | table ____ | hydrodbuser  
public_ | hydro_data ____________ | table ____ | hydrodbuser  
public_ | sensor_data ___________ | table ____ | hydrodbuser  
public_ | sensors ________________ | table ____ | hydrodbuser  
public_ | sensors_sensor_ref_seq | sequence | hydrodbuser  
(5 rows)  

If so, then you are done!

# So what's in the database?
## data_feeds table
This contains the credentials for subscribing to the MQTT feeds that supply the data.  
## sensors table
This contains information about each of the LoRaWAN sensors that we are collecting data from.  
`ttn_device_id` is the name of the sensor as registered in The Things Network  
`ttn_application_id` is the name of the application that "owns" the devices in The Things Network  
`sensor_ref` is a unique sequential number used to identify each device by the API app  
`longitude` and `latitude` are used to geolocate the devices.  We don't currently use this information.  
## sensor_data table
This contains the history of the data records from the LoRaWAN / TTN sensors  
## hydro_data table
This contains the history of the data records from the Hydro control panel (via a Raspberry Pi) in the hydro building.  




