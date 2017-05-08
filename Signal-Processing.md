## **Signal Processing**
The signal processing in first version of this project was done in MATLAB, which has a plethora of useful and easy-to-use tools for signal processing. So in this version I had to port the existing MATLAB functions I used in the previous build, onto the Raspberry Pi Zero. This meant translating MATLAB functions into Python so I wouldn't have to get rid of my previous (working) Pulse Analysis code (```pulseAnalysisFunction.m```). The aforementioned program used three built-in MATLAB functions: 
```smooth()```, ```diff()```, and ```findpeaks()```
which I will break down and show how I translated them into Python.

# Smooth
```smooth()``` is a **Running Average** or **Moving Average** filter is a simple Lowpass FIR (Finite Impulse Response) filter that is commonly used to *"smooth"* a signal. For my project; I used this filter to reduce the amount of noise in the signal in order to more easily discern the signal's **peaks** which signified a **pulse**.
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/smooth_example.png)