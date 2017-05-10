## Sensor Interface
A key aspect of this project is creating an environment in which software can seamlessly interact with data transmitted from the hardware. In this case: the interaction between the **Arduino** and the **TSL235R- Light to Frequency Converter**. I will be covering both the **Hardware** and **Software** aspects of this Interface.

# Hardware
I described how to connect the **Arduino** and **TSL235R** on the [Getting Started- Hardware](https://github.com/oakleyKatt/ArduinoPulseMonitor/wiki/Hardware) page of the wiki, so feel free to reference that for more details.

![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/TSL235R_pins.png)

But essentially you just need to connect:
- TSL235R Ground (GND) pin --> Arduino GND
- TSL235R Power (VCC) pin --> Arduino 5V
- TSL235R Data (OUT) pin --> Arduino Digital Pin 2


# Software
I will walk through what the Arduino code does and how it interfaces with the TSL235R.
Firstly, **Pin Definitions**
```
// Pin definitions
//Out of TSL235R connected to Digital pin 2
# define TSL235R 2
//Red LED anode (long lead) connected to Digital pin 12
# define LED0 12
```
Very straightforward, nothing out of the ordinary.
Now setting up the variables which will log the measurements from the TSL235R. First is the time interval between prints to ```Serial```

```
//Number of milliseconds between printing, and reseting each light frequency measurement
int period = 50;
```

This simply provides the Arduino with a 50 millisecond *buffer* period to increment and print the frequency ```pulses``` created by the TSL235R's square wave output

```
//Holds number of pulses from TSL235R, equivalent to frequency
volatile long pulses = 0;
```

*```pulses``` must be declared as a ```volatile``` variable so that it's value can change when triggered by an interrupt.*
The measurement data is then stored in ```pulseString``` (after the allotted buffer period) that will be sent through ```Serial```

```
//Used to print pulses to Serial
char pulseString[50] = {0};
```

In ```setup()``` we need to initialize ```Serial```

```
void setup() {

  //Configure the serial port
  Serial.begin(9600);

```
at 9600 bps (bits per second). Then we attach fan interrupt to the default pin ```0``` (which is Digital Pin 2 on the Arduino hardware) to be triggered when the input voltage is ```RISING```.
```
  //Configure TSL235R interrupt pin to trigger PulseCount method to run when
  //interrupt pin goes from LOW to HIGH
  attachInterrupt(0, PulseCount, RISING);
```
When the interrupt is triggered, it calls the method ```PulseCount()```
```
void PulseCount(){
  //Increment pulses count
  pulses++;
}
```
Which simply increments ```pulses```. Now we need to set the ```pinMode()``` for the Red LED and TSL235R
```
  //Set TSL235R data pin to input
  pinMode(TSL235R, INPUT);
  
  //Set Red LED pin to output
  pinMode(LED0, OUTPUT);
```
And finally initialize ```pulses```
```
  //Initialize the TSL235R's pulse counter
  pulses = 0;
}
```
And the ```setup()``` is complete.
The Arduino ```loop()``` method does just that: loops. It sets the LED pin to always be ```HIGH``` (on)
```
void loop(){
  //Red LED should ALWAYS be on during measurement
  digitalWrite(LED0, HIGH);
```
Then converts the value of ```pulses``` from Decimal to Hexadecimal, and stores it into the character array ```pulseString```
```
  //Convert measured pulse count to hex
  sprintf(pulseString,"%02X",pulses);
  
  //Then print (hex) pulse count to serial
  Serial.println(pulseString);
```
Which is then transmitted to the **Raspberry Pi Zero** via the ```Serial``` USB connection.
Once the data is transmitted, ```pulses``` is reset
```
  //Reset the pulses counter
  pulses = 0;

  //Wait x milliseconds before writing next pulse measurement
  delay(period);                        
}
```
and the program waits for the allotted buffer period, as to allow for ```pulses``` to properly accumulate the measurements taken by the TSL235R.

## Source Code
You can find the above Arduino code [here](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/singleDelayLFT-rpi.ino)