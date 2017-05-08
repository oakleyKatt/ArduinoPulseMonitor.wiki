## **Signal Processing**
The signal processing in first version of this project was done in MATLAB, which has a plethora of useful and easy-to-use tools for signal processing. So in this version I had to port the existing MATLAB functions I used in the previous build, onto the Raspberry Pi Zero. This meant translating MATLAB functions into Python so I wouldn't have to get rid of my previous (working) Pulse Analysis code (```pulseAnalysisFunction.m```). The aforementioned program used three built-in MATLAB functions: 
```smooth()```, ```diff()```, and ```findpeaks()```
which I will break down and show how I translated them into Python.


# Smooth
### Definition
```smooth()``` is a **Running Average** or **Moving Average** filter is a simple Lowpass FIR (Finite Impulse Response) filter that is commonly used to *"smooth"* a signal. For my project; I used this filter to reduce the amount of noise in the signal in order to more easily discern the signal's **peaks** which signified a **pulse**:
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/smooth_example.png)
The cyan waveform is the unfiltered signal, with 25 peaks; and the blue waveform is the filtered signal, with 5 peaks. This method aids in the processing and analyzing the patient's pulse signal in a more efficient, and accurate way.

### Code
**MATLAB**
In the original Pulse Analysis code I used ```smooth()```                     [TO BE IMPLEMENTED]
From the [MATLAB Documentation](https://www.mathworks.com/help/curvefit/smooth.html), the function 
```
yy = smooth(y)
``` 
is defined as
```
yy(1) = y(1)
yy(2) = (y(1) + y(2) + y(3))/3
yy(3) = (y(1) + y(2) + y(3) + y(4) + y(5))/5
yy(4) = (y(2) + y(3) + y(4) + y(5) + y(6))/5
...
```
with a default **span** of 5.

# Diff
### Definition
```diff()``` stands for **Differences and Approximate Derivatives**, which in more simpler terms means it calculates the difference between adjacent elements in a list. This is an important tool in Signal Processing, and for this project I used this function to remove **Baseline Wander**


[INSERT PICTURE]



which is common in ECG/EKG readings. Due to the **TSL235R**'s high sensitivity in light to frequency conversion, I wanted to account for the possibility of changes in ambient light. This, in effect, would cause would cause the **TSL235R** to output a higher **base** frequency on which the oscillating **pulse** frequency would "ride". Without accounting for possible **baseline wander**, analyzing and displaying the pulse waveform would be hindered severely.

### Code
**MATLAB**
[brief description]
From the [MATLAB Documentation](https://www.mathworks.com/help/matlab/ref/diff.html), the function 
```
Y = diff(X)
``` 
for vector ```X``` of length ```m```, returning a vector ```Y``` of length ```m-1```, is defined as
```
Y = [X(2)-X(1) X(3)-X(2) ... X(m)-X(m-1)]
```



# Findpeaks
### Definition



## References
*My MATLAB code referenced on this page can be found in ```pulseAnalysisFunction.m```* [GitHub Path](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/Pulse_Analysis_Code/pulseAnalysisFunction.m)

*My Python code referenced on this page can be found in ```math_methods.py```* [GitHub Path](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/Pulse_Analysis_Code/math_methods.py)
