# Controlling by MQTT
## Channel commands
Commands are received by se 
_/digitalcomm/[roomnumber]/setPosition/[channel]_

[roomnumber] from json config 

Channels are following

0,1 - individual motors/blinds configured in controller 

2  -  same position for both motors/blinds  

Payload - string with expected opened percentage, usually 0-fully opened, 100-full extent, STOP-Stop now(supported only for channel 0,1!)

_/digitalcomm/[roomnumber]/portOn/[channel]_

[channel]   4 for controlling SSR relay and light attached to controller

Payload 0-turn off , 1-turn on  both as string 

_/digitalcomm/[roomnumber]/forcePos/[channel]_

[channel] - 0,1 - manually say to motors on which position in steps they are

## Status messages
_/digitalstate/[roomnumber]/[channel]/opened_    - current open state in percentage

_/digitalstate/[roomnumber]/[channel]/count_     - current stepcount based on rotary encoder *

_/digitalstate/[roomnumber]/[channel]/fcount_     - current stepcount based on config file *

_/digitalstate/[roomnumber]/[channel]/prefcount_     - current stepcount based on esp preferences *

* these informations are leftovers from debugging of status change

_/digitalstate/[roomnumber]/uptime_    - current uptime of controller in secs **

_/digitalstate/[roomnumber]/restarts_    - achieved amount of restarts 

** updates used to monitor online status of controller 





