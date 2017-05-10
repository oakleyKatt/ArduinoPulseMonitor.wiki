# TKinter Library
Tkinter is a GUI (Graphical User Interface) module in the standard library for Python. It is easy and fun to use, so I won't go into any technical details about the API. If you are interested in learning more about the library, I have links to some helpful tutorials at the bottom of the page.

# GUI Element Map
This is what the GUI looks like when you first boot up the program
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/gui_start_image.png)
and once you input user data, measurements, etc.
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/gui_patient_image.png)
The GUI is split into two ```frames```: **Left Frame** and **Right Frame** as indicated below
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/left_frame_right_frame_map.png)

## Left Frame
This frame handles the input of patient data, as well as the saving and access of it. I'll go through the elements (left to right) and say what they do within the functionality of the program
![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/left_frame_gui_map.png)
### Enter Patient Name
This is an ```Entry``` box that takes string inputs and edits a ```StringVar``` connected to it. In this case, it updates the ```patient_name``` String variable, who's value can be accessed as so
``
# Returns value
patient_name.get()
# Sets value
patient_name.set()
```

## Right Frame
- map of the GUI, with each interactable element (entry, button) mapped (color coded) to it's respective ```def``` method

# Main Methods
take_measurement()
refresh_plot()
 