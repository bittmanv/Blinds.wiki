# Code 
## Memory filesystem 
I have used option Minimal SPIFFS (large apps with OTA) 
### Files in filesystem 
in data folder of sketch is example 
wificonf.json 
`{

	"ssid": "Wifinet",

	"pwd": "WifiPwd",

	"host" : "espRollerT5",

	"roomNum": 105,

	"mqtt" : [192,168,1,5],

	"len" : 390000,

        "len2" : 380000,

 	"maxpwm" : 255,

	"minpwm" : 100

}
`

**ssid**-  WIFI Network to connect

**pwd**- wifi network password

**host**- mDNS host name for easy selection during OTA programming 

**roomNum**- roomnumber/node number used in MQTT Channels to select proper window ( I have 3 controllers)

**mqtt**- MQTT Server IP (usually openhab :-) 

**len**- total length for channel 0 in steps reported by rotary encoder. Value depends on ratio/rated rpms of motor, I suggest to start with smaller values and extend 

**len2**- total length for channel 1 in steps reported by rotary encoder 

**maxpwm**- maximum PWM duty cycle to power motors

**minpwm**- minimul duty cycle, if PID controller will generate this and lower value of PWM, motor will be stopped

for each motor will be autocreated json file to remember current position in case, when motor is inactive/stopped. Used when device is powered off. No manual maintenance is needed

## Libraries
ESP 32 Standard libraries

ESP32OTA 

**ArduinoJson** for parsing config files 

**SPIFFS**  for managing filesystem

**PubSubClient**  for MQTT handling 

**PIDController**  for motor position controll 

**ErriezRotaryFullStep**  for handling of rotary encoder on motor, working properly on ESP32 platform


## Deployment/installation 
I suggest to start with selection of right board

1. Configure memory layout and compile/upload standard OTA Sample sketch. 

1. With OTA or Serial connection upload your `wificonf.json` 

1. Last step is upload main sketch by serial or OTA

# MH Mini controller 
Simple board, it can be selected from ESP32 core menu MH ET Live ESP32MiniKit as it is with built-in Serial bridge, simple handling. 

# Generic ESP Dev module
I used board option ESP32 Dev Module, upload was working according to online manuals, I had just troubles with my RED FTDI USB2Serial module (which works with all arduinos or ESP8266, but upload to ESP32 not, I spend almost 2 days to find this issue and broken one PCB)