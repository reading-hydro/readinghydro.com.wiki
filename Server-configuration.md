# Firewall configuration

readinghydro:~$ sudo ufw status verbose

Status: active

Logging: off

Default: deny (incoming), allow (outgoing), disabled (routed)

New profiles: skip

|To                        |Action     |From
|--                        |------     |----
|22/tcp                    |ALLOW IN   |Anywhere                  
|80/tcp                    |ALLOW IN   |Anywhere                  
|443/tcp                   |ALLOW IN   |Anywhere                  
|8080/tcp                  |ALLOW IN   |Anywhere
|8883                      |ALLOW IN   |Anywhere                  
|9445                      |ALLOW IN   |Anywhere                  
|22/tcp (v6)               |ALLOW IN   |Anywhere (v6)             
|80/tcp (v6)               |ALLOW IN   |Anywhere (v6)             
|443/tcp (v6)              |ALLOW IN   |Anywhere (v6)             
|8080/tcp (v6)             |ALLOW IN   |Anywhere (v6)
|8883 (v6)                 |ALLOW IN   |Anywhere (v6)             
|9445 (v6)                 |ALLOW IN   |Anywhere (v6)             

