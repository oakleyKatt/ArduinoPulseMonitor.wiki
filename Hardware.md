There are two main hardware components: **Arduino** and **Raspberry Pi Zero**, that I will cover. I will list the parts needed in each part, and what connections to make.

# RPi zero
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/rpi_zero_parts.png)
## Parts
### 5V 1A **MICRO-USB** power supply
Powers the RPi Zero.
### [Mini HDMI to HDMI Adapter/Cord](https://www.amazon.com/gp/product/B014I8UEGY/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1)
Used to display the Pi's user interface. I prefer HDMI but any display and adapter that interfaces with the RPi Zero will work.
### [USB 2.0 A Female to Micro B Male Adapter](https://www.amazon.com/gp/product/B01735VBCK/ref=oh_aui_detailpage_o02_s01?ie=UTF8&psc=1)
The RPi Zero only has one USB port available for peripherals. So I bought an adapter then hooked up the below USB Port hub to it.
### [Hi-Speed USB 2.0 4-Port Hub](https://www.amazon.com/AmazonBasics-4-Port-USB-2-0-Ultra-Mini/dp/B003M0NURK/ref=sr_1_3?ie=UTF8&qid=1494457252&sr=8-3&keywords=4-port+usb+2.0)
The use of three USB ports is necessary for this project, I used the fourth port for a Wifi-Adapter. If you are using a Raspberry Pi 2-3 then you won't need this, as they come with 4-USB Ports.
### [USB Mouse](https://www.amazon.com/Logitech-Wireless-Mouse-M185-910-002225/dp/B004YAVF8I/ref=sr_1_6?s=electronics&ie=UTF8&qid=1494457183&sr=1-6&keywords=wireless+mouse) + [Keyboard](https://www.amazon.com/gp/product/B009UZQTT2/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1)
To program and interact with the Project's GUI

## Connections
Just plug everything I listed (above) into the RPi Zero and the setup on this end is good. Next onto the Arduino!

# Arduino Uno
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/arduino_uno_part.jpg)
## Parts
### USB 2.0 A Male to B Male
Standard power cable that comes with the Arduino

### [TSL235R Light-to-Frequency Converter](https://www.sparkfun.com/products/9768)
Very cheap and effective component, used to detect the changes in light intensity as it travels through a finger.

### Red LED
Light source used when measuring pulse.

### 220-Ohm Resistor
So the LED doesn't bust.

### Finger splint
Houses the TSL235R and LED, also designed to hold fingers in place- so I utilized this to reduce on user error during the pulse measurement period.
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/finger_splint_part.JPG)

### Wires
Used to connect the TSL235R and Red LED to the Arduino.

## Connections
The main component of this is the TSL235R, and luckily interfacing with it is fairly simple. It has three pins that plug directly into the Arduino

![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/TSL235R_pins.png)

The out pin outputs a Square-wave (50% duty cycle) as the converted frequency. This will be used to measure the amount of light the blood in a finger absorbs- which fluctuates with the pumping of blood:
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/conc_absorb.gif)
[Source](https://www.howequipmentworks.com/pulse_oximeter/)

A 220-Ohm resistor is needed for the Red LED, which will act as the source of light for our pulse readings.

### Arduino Pins
**Schematic**
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/arduino_schematic.png)

### Finger Splint
**My Final Product**
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/finger_splint0.jpg)
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/finger_splint1.jpg)
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/finger_splint2.jpg)
I soldered all the connections except the actual connections to the Arduino's GPIO, then secured the TSL235R and LED to the finger splint with black electrical tape (which also helps absorb ambient light).

# Put it all together!
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/final_build0.jpg)
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/final_build1.jpg)
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/final_build2.jpg)
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/final_build3.jpg)
Future improvements would include a case to put it all in (which would help with the cord management). The case would (preferably) have a built-in monitor and a keyboard+mouse combination. 