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
```
# Returns value
patient_name.get()
# Sets value
patient_name.set()
```
### Patient Name Submit Button
This button is used to submit the patient's name. The method called when the button is clicked is ```submit_name_button_func()``` which checks: if the name is already taken, and if a name has been entered. If both are true then it disables the Entry box and Submit button.

### Sample Period Entry and Button
This is the same as above, except it is for entering the sample period for the measurement. The Entry box is linked to the String variable ```sample_period``` and the button method called is ```submit_measure_button_func()``` which checks that a number greater than zero was submitted. Once the number is checked and approved, the Entry box and Submit button are disabled.

### Start Measurement
This button calls ```start_measure_button_func()``` which checks if the ```patient_name``` and ```sample_period``` have been submitted. If true, it calls ```take_measurements()``` which handles reading data from Serial.

### Load Patient Option Menu and Load Button
When clicked, the ```None``` button reveals a drop-down menu containing a list of all Patient directories.

![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/drop_down_menu.png)

Once a name is clicked, the Load button will be set to active and if clicked will load the Patient waveform, name, and BPM onto the GUI. The Option menu is linked to ```load_plot_var``` which is a String variable that stores the current word being displayed on the drop-down menu. The Load button calls ```load_plot_button_func()``` which calls the ```File Manager``` to load the patient data, and then updates the displayed information.

### Save Patient Data
The last elements are a Save button and Entry box, which allow you to save a patient's data into a local directory. The Entry box can be used to change the name of the directory, which is linked to the String variable ```save_filename```. The Save button calls ```save_patient_data_button_func()``` which calls the ```File Manager``` to create and save the current patient data to a directory.

## Right Frame
This frame is used to display the patient's waveform, and allows user input to navigate it.

![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/right_frame_gui_map.png)

### Plot
The plot is an ```matplotlib``` canvas embedded into the ```TKinter``` frame. The plot is updated in the ```refresh_plot()``` method which sets the axis, x/y labels, title, and plot data
```
def refresh_plot():
    global patient_waveform, start_idx, end_idx, s_idx, s, e_idx, e, patient_pulse_data
    a.clear()
    y_min = min(patient_waveform[int(s_idx[s]):int(e_idx[e])])
    y_max = max(patient_waveform[int(s_idx[s]):int(e_idx[e])])
    a.axis([s_idx[s], e_idx[e], y_min, y_max])
    a.plot(patient_waveform, color='blue')
    plot_title = patient_name.get() + " Waveform"
    a.set_title(plot_title, fontsize=14)
    a.set_ylabel("Y", fontsize=14)
    a.set_xlabel("X", fontsize=14)
    # Update/Draw new waveform --> canvas
    canvas.draw()
```
### Show Plot Button
All this does is activate once the measurement data has been gathered, and once clicked it calls ```refresh_plot()``` which graphs the new data.

### Navigation Buttons
The Zoom In/Out buttons are used to navigate the waveform plot. Both call ```zoom_button_func()``` which checks the current Zoom status, sets the plotted start and end indices accordingly, then calls ```refresh_plot()``` to update the plot.
The **>>>** and **<<<** buttons are used when the plot is Zoomed in. These buttons iterate along five linearly spaced subsections of the waveform via ```e``` and ```s``` index variables.

# Gathering Measurements
The GUI has one method which interacts with both external codes involving the gathering and processing of patient data: ```poll_sensor_norm.py``` and ```pulse_analysis.py```. The primary interaction takes place in ```take_measurements()``` when it calls the ```poll_sensor()``` method in ```poll_sensor_norm.py```:
```
patient_waveform_raw = poll_for(int(sample_period.get()))
```
retrieving the raw sensor data from the Arduino. The program then takes that data and the sample period and calls ```pulse_analysis()``` in ```pulse_analysis.py```:
```
patient_pulse_data = pulse_analysis(patient_waveform_raw, sample_period.get())
```
which returns a ```pulse_data``` object containing all relevant pulse data for the patient. This data is formatted into the various elements within the GUI to display the patient's pulse waveform and BPM.


*All code referenced on this page can be found [here](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/functionality-committed-final/pulse_monitor_GUI_wholepage.py)*