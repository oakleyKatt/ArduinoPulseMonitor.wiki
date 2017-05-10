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
I implemented this function in Python by hardcoding the first two values of the moving average
```
ans.append(float(x[0]))
ans.append(float((x[0]+x[1]+x[2])/3.0))
```
Then I iterated through the given n-length signal array from 2 to n-2, calculating the moving average for each iteration
```
for i in range(2,n-2):
    ans.append(float(np.sum(x[i-2:i+3])/5.0))
```
*Python note: ```x[i-2:i+3]``` accesses array indices from ```i-2``` to ```i+2```*
Lastly, I hardcoded the last two values of the moving average (like I did the first two)
```
ans.append(float((x[n-3]+x[n-2]+x[n-1])/3.0))
ans.append(float(x[n-1]))
```


# Diff
### Definition
```diff()``` stands for **Differences and Approximate Derivatives**, which in more simpler terms means it calculates the difference between adjacent elements in a list. This is an important tool in Signal Processing, and for this project I used this function to remove **Baseline Wander**

![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/baseline_wander_removal.png)
*Top graph has baseline wander, while the bottom is has been corrected*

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
Which in plain terms simply means that the computed array ```Y``` is the difference between each adjacent element in the given array ```X```.
I implemented this function in Python by iterating through the given n-length array from indices 0 to n-1
```
for i in range(n-1):
    ans.append(x[i+1]-x[i])
```
And subtracting the next element by the current one.

# Findpeaks
### Definition
```findpeaks()``` finds the **local maxima** in a signal. This is especially useful in detecting individual pulses within a signal created by the flow of blood within a person's finger. There are many ways to implement a **local maxima** detection function, and MATLAB defined a ```local peak``` as a data point that is larger than it's two neighboring data points. 
### Code
**MATLAB**
[brief description]
From the [MATLAB Documentation](https://www.mathworks.com/help/signal/ref/findpeaks.html), the function 
```
pks = findpeaks(data)
```
simply iterates through the ```data``` array, storing the values which fit the aforementioned ```peak``` criteria.
I implemented the following function in Python by iterating through a given length-n signal array from index 1 to n-1
```
for i in range(1,n-1):
```
then adding any data point ```x[i]``` that was greater than both it's neighbors ```x[i-1]``` and ```x[i+1]```

```
    if x[i] > x[i-1] and x[i] > x[i+1]:
        ans.append(i)
```
I used this method to count the number of ```peaks``` (or pulses) where in the signal data. I also wrote a small method for this called ```bpm()```, which takes the ```peaks``` found in the above function, as well as the ```sample_period```.
The ```sample_period``` is the time interval in which the pulse measurements were taken (*typically 10, 20, 30,..., 60 seconds*), and is used to calculate the number of pulses, or "**B**eats **P**er **M**inute" (BPM). This was implemented as such
```
(len(peaks)*60)/sample_period
```
With ```len(peaks)``` returning the length of the ```peaks``` array (or number of beats), and mapping it to the standard minute long sample period.

## References
*My MATLAB code referenced on this page can be found in ```pulseAnalysisFunction.m```* [GitHub Path](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/Pulse_Analysis_Code/pulseAnalysisFunction.m)

*My Python code referenced on this page can be found in ```math_methods.py```* [GitHub Path](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/Pulse_Analysis_Code/math_methods.py)
