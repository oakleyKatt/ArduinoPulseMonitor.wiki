There are three code elements to this project:
1. Arduino measurement data extraction
2. Processing data formatting
3. MATLAB data processing

# Libraries used:
Firmata Library for Processing
https://github.com/firmata/processing/releases/tag/latest
used for communication between Arduino and Processing program

# Data Extraction
```
/**
 * Author: Oakley Katterheinrich
 * Last Edited: 3/15/17
 * Arduino Ver. 1.6.7
 */

/**
 * Libraries used:
 *  Firmata Library for Processing
 *  https://github.com/firmata/processing/releases/tag/latest
 *  - used for communication between Arduino and Processing program
 */

#include <Boards.h>
#include <Firmata.h>

/**
 * TSL235R Wiring:
 *    GND    GND
 *    Vcc    +5V
 *    Data   Digital pin 2
 *    
 * Datasheet: http://www.sparkfun.com/datasheets/Sensors/Imaging/TSL235R-LF.pdf
 */

// Pin definitions
//Out of TSL235R connected to Digital pin 2
# define TSL235R 2
//Red LED anode (long lead) connected to Digital pin 12
# define LED0 12

//Number of milliseconds between printing, and reseting each light frequency measurement
int period = 50;

//Holds number of pulses from TSL235R, equivalent to frequency
volatile long pulses = 0;
//Must be 'volatile' so value can change when triggered by interrupt, definition below:
/* 'volatile' - directs the compiler to load the variable from RAM and not from a storage register
 * A variable should be declared volatile whenever its value can be changed by something beyond 
 * the control of the code section in which it appears
 */

void setup() {
 /* Serial.begin(speed) speed in bps
  * Rates: 300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 28800, 38400, 57600, or 115200
  */
  //Configure the serial port
  Serial.begin(9600);

  //Configure TSL235R interrupt pin to trigger PulseCount method to run when
  //interrupt pin goes from LOW to HIGH
  attachInterrupt(0, PulseCount, RISING);

  //Set TSL235R data pin to input
  pinMode(TSL235R, INPUT);
  
  //Set Red LED pin to output
  pinMode(LED0, OUTPUT);

  //Initialize the TSL235R's pulse counter
  pulses = 0;
}

void loop(){
  //Red LED should ALWAYS be on during measurement
  digitalWrite(LED0, HIGH);
  
  //Print the measured pulse count to serial
  Serial.println(pulses);

  //Reset the pulses counter
  pulses = 0;

  //Wait x milliseconds before writing next pulse measurement
  delay(period);                        
}

/**
 * Method called when interrupt is triggered by TSL235R. 
 * Higher frequency = more interrupts per period = higher pulse count
 */
void PulseCount(){
  //Increment pulses count
  pulses++;
}
```

# Data Formatting
```
/**
  Author: Oakley Katterheinrich
  Last Edited: 3/15/17
  Processing Ver. 3.2.4
*/

//Allows the program to read values from serial
import processing.serial.*;

//The serial port used to retrieve measurement data from the Arduino
Serial myPort;        

//Counts the number of measurements retrieved from serial port
int count;    

//Writer object used to write to the data .txt file
PrintWriter output;

//Delay between the Arduino's measurements, make sure it is the same as the Arduino value
int delay = 50;

// User Interface
int barWidth = 400, barHeight = 50;
float loadbar;
color barFilled = color(225, 0, 45);
color barStroke = color(15, 0, 175);

void setup () {
  size(500,150);
  //Initialize data counter
  count = 0;
  
  //Creates a new file in the sketch folder and a Writer object to write to it
  output = createWriter("pulseData50.txt");
  
  //Lists available serial ports, choose whichever your Arduino is using
  println(Serial.list());
  
  //Open whichever port the Arduino is using, match the Arduino's bps rate (9600)
  myPort = new Serial(this, Serial.list()[1], 9600);

  //Wait to generate the serialEvent() until you get a new line
  myPort.bufferUntil('\n');
}

void draw () { 
}

/**
  Stops retrieving measurements from serial and closes/saves data .txt file
*/
void writePulseData(){
  //Writes the remaining data to the file
  output.flush();
  //Closes the file
  output.close(); 
  //Ends the program
  exit(); 
}

/**
  Manual way to stop retrieving measurements and close data file. 
  Press and key to call this method
*/
void keyPressed() {
  //Writes the remaining data to the file
  output.flush();
  //Closes the file
  output.close(); 
  //Ends the program
  exit(); 
}

/**
  Retrieves measurement data from the Arduino via the serial port
*/
void serialEvent(Serial myPort){
  //Retrieve the ASCII string from the serial port
  String inString = myPort.readStringUntil('\n');

  //Check to make sure the serial input has a value
  if (inString != null) {
    //Breaks input string into String array in case a space somehow made it into serial
    String[] temp = split(inString, ' ');
    //Write measurement data to its respective .txt file
    output.println(float(temp[0]));
    //Incriment data count
    count++;
    //Print data count and its respective measurement value to the console
    println(count+": "+float(temp[0]));
    //Once a full minute of data has been measured, the program closes the file
    if(count*delay >= 60000){
      writePulseData();
    }
  }
}
```

# Data Processing
```
function [] = waver(filename)

% load .txt file of provided 'filename'
% file should list data vertically, with a new 
% line separating every data point
x = load(filename);

% clean up signals from NaN values and outliers
idx = find(isnan(x));
x(idx) = [];
x = x(x > 1000);
x = x(x < 10000);

% reduce noise w/ moving average filter
%signal data after being filtered once
smx0 = smooth(x);
%signal data after being filtered twice
smx1 = smooth(smx0);
%any further noise reduction would result in loss
%of signal data

% adjust for baseline wander w/ difference method
%original signal data w/ noise
xd = diff(x);
fx = smooth(xd);
%signal data w/ some noise
xd0 = diff(smx0);
fx0 = smooth(xd0);
%signal data w/ least amount of noise
xd1 = diff(smx1);
fx1 = smooth(xd1);

% Display the results
figure(1)
%This data range allows for users to better see 
%their pulse waveforms
title('Data Range [0, 10] seconds')
plot(1:200,fx(1:200),'y',1:200,fx0(1:200),'c',1:200,fx1(1:200),'b')
legend('fx','fx0','fx1')

figure(2)
%This data is the full minute-long waveform
title('Full Data Range [0, 60] seconds')
plot(1:length(fx),fx,'y',1:length(fx0),fx0,'c',1:length(fx1),fx1,'b')
legend('fx','fx0','fx1')

% Each pulse has a peak in which the measured
% light is highest- this represents the tail 
% end of a pulse, when the blood is leaving
bpm = length(findpeaks(fx1));

fprintf('BPM: %d\n',bpm);

% The final pulse waveform
pulseWaveform = fx1;
end
```
# Final Output
## Command Window
Beats per minute (BPM)
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/Screen%20Shot%202017-03-16%20at%206.58.54%20PM.png)
## Waveforms
10 second waveform
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/10secWaveform.png)
Full minute waveform
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/10secWaveform.png)