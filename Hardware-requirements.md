# Overview
For this project, you need:
* a raspberry pico
* a groovebox allowing MIDI CLOCK in signal; with USB Midi plug (e.g. Novation Circuit)
* a switch
* a LED and 220 Ohm resistor (optional)

# Electronics
Electronic diagram is very easy.  
## Block diagram
![](https://github.com/denybear/midibeat/blob/main/pictures/Picture1.png)

## Breadboard
* Switch is connected to GP16
* Optional LED is connected to GP17
* Onboard LED is connected to GP25
* Power is 5V, 500mA-1A (connected to VBUS - GND)  

Note that electronics is based on "pull-up" of switch GPIO pin, ie. when the switch is not active (that is open), GPIO is considered as UP. When switch is active, GPIO pin is brought DOWN by connecting to the ground via the closed switch. 

This design avoids sending voltage to pico GPIO pins, saving extra resistors (which would be required to limit current in case we would input voltage to pico pins).  


![](https://github.com/denybear/midibeat/blob/main/pictures/Picture2.png)

## Finished product
To make it easier to use:
* I put PICO in a case, outputting a USB type A cable to connect to power pack (phone charger). I soldered USB cable power threads to pico's VBUS and GND.
* PICO micro-USB plug is connected to groovebox MIDI USB input plug.
* I separated switch from the pico, so the singer can have it easily in hand and press the button when required; I integrated my switch and optional LED + resistor to a plastic tube; it is connected to pico through a regular stereo jack cable that I use to transport signals (ground, GP16, GP17).    

My finished project actually looks like this:  

![](https://github.com/denybear/midibeat/blob/main/pictures/Picture3.png)
 
