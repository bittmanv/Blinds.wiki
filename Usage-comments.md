# Usage experience for more than 1 year

## Wifirouter connection stability

I experienced lost connections/blocked boards when our cheap kitchen/living room wifi router was blocked.  Blinds controllers in this case needed restarts 

## End stops not needed 

I'm using devices without endstops on blinds, because in 99% cases position stored in filesystem was enough. In case of troubles I'm using MQTT command to explicitly force position of motor to current position.

There is just one limit, that motor position and status are stored only when both motors are stopped. During debugging process I found significant trouble when saving files to filesystem, most probably related to interrupts from Rotary encodeds. ( as for my motors for total length about 1 meter, I have 400k encoder steps). Leftover from this debugging is also usage of Preferences functionality to persistently keep some data during restarts.

## Manuall buttons
On one window I have buttons to manually start/stop each motor, single press control (wife handling). Tested and works fine.