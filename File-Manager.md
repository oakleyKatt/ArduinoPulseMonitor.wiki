# File Manager
This part of the code handles the saving, loading, and managing of patient data files. It uses the Python ```os``` library, which gives programmers the access to miscellaneous operating system interfaces. In this project, I use it to manage a directory of patient files called ```Patient_Files/```. Each patient that chooses to **Save** their data has their own directory within ```Patient_Files/``` which stores their pulse data (waveforms), BPM, and sample period. This is all done by a ```file_manager``` class located in ```file_manager.py```
 
## Code
First we need to import all the necessary files
```
import os
from pulse_data import *
from patient import *
```
The class itself is focused on creating and loading patient data files from within their directories, but it also maintains a list of the previous patient names- which is used to verify whether a patient name is available.
When a ```file_manager``` object is initialized, it gathers a list of the patient directories within ```Patient_Files/```, as well as their paths.
```
class file_manager():

    def __init__(self):
        # Populate with data files from Patient Data directory
        # list of filenames (for easy searching)
        self.id = 1
        self.dir_path = os.getcwd() + "/Patient_Files"
        # Load Patient Directory Paths
        self.patient_dir_path = [x[0] for x in os.walk(self.dir_path)]
        # First path is current working directory - not a Patient Directory
        # Separate Patient Directory Names from their paths
        self.patient_dir_names = []
        for i in range(1,len(self.patient_dir_path)):
            self.patient_dir_names.append(os.path.basename(os.path.normpath(self.patient_dir_path[i])))
        print self.patient_dir_names
```
The ```file_manager``` class also has revisional functionality, as ```update_dir()``` allows the ```file_manager``` to keep an updated list of patient directories
```
    # Update File Manager's Patient Directory path and name lists
    def update_dir(self):
        # Load Patient Directory Paths
        self.patient_dir_path = [x[0] for x in os.walk(self.dir_path)]
        # First path is current working directory - not a Patient Directory
        # Separate Patient Directory Names from their paths
        self.patient_dir_names = []
        for i in range(1,len(self.patient_dir_path)):
            self.patient_dir_names.append(os.path.basename(os.path.normpath(self.patient_dir_path[i])))
        print self.patient_dir_names
```
When a new patient wants their data to be saved, the GUI calls the ```save_all_data()``` method, passing the ```file_manager``` the patient's ```name```, ```directory name```, and the ```pulse_data``` object generated from the pulse measurement (and subsequent analysis).
```
    # name @param should be formatted before passed
    def save_all_data(self, name, dir_name, this_pulse_data):
        # Check if name exists in database
        if self.check_name(dir_name) == 1:
            print "Directory name not taken"
            # Create directory for new Patient
            os.makedirs(os.getcwd() + "/Patient_Files/" + dir_name)
            print os.getcwd()+"/"+dir_name
            self.update_dir()
            # Get last entry from Patient Directory Path list
            n = self.patient_dir_names.index(dir_name)+1
            self.save(self.patient_dir_path[n],"data_clean",this_pulse_data.data_clean)
            self.save(self.patient_dir_path[n],"data_filtered1",this_pulse_data.data_filtered1)
            self.save(self.patient_dir_path[n],"data_filtered2",this_pulse_data.data_filtered2)
            self.save(self.patient_dir_path[n],"data_final",this_pulse_data.data_final)
            # Save Test Information (bpm, sample_period)
            data_info = [this_pulse_data.bpm, this_pulse_data.sample_period]
            self.save(self.patient_dir_path[n],"data_info",data_info)

            # Save Patient Information (name, directory name)
            patient_info = name
            self.save(self.patient_dir_path[n],"patient_info",patient_info)
        else:
            print "Directory already exists"
```
The ```save()``` method is used within the ```save_all_data()``` method to write each individual data file within the patient directory.
```
    # Writes patient data to specified filename
    # filename availability (should) be checked before passing it
    # but if not; add number to the end of it
    def save(self, path, filename, data):
        
        filename = filename + '.txt'
        fullpath = path + '/' + filename
        data_file = open(fullpath, 'w')

        for i in range(len(data)):
            # Data written to .txt file
            data_file.write(str(data[i]) + '\n')
        print filename + "Saved to: " +fullpath
        # Close data file
        data_file.close()
```
The next base of functionality is the ability to **load** patient data from their respective directory
```
    # Take information from Patient Directory of the specified name
    # Load .txt files into appropriate pulse_data @params during intialization
    # Patient name choosen from list of Patient Directory names supplied by
    # the file_manager --> assume no incorrect directory name
    def load_all_data(self, name):
        n = self.patient_dir_names.index(name)+1
        # Load data_clean file
        data_clean = self.format_float(self.load(self.patient_dir_path[n]+'/data_clean.txt'))
        # Load data_filtered1 file
        data_filtered1 = self.format_float(self.load(self.patient_dir_path[n]+'/data_filtered1.txt'))
        # Load data_filtered2 file
        data_filtered2 = self.format_float(self.load(self.patient_dir_path[n]+'/data_filtered2.txt'))
        # Load data_final file
        data_final = self.format_float(self.load(self.patient_dir_path[n]+'/data_final.txt'))
        # Load data_info file
        data_info = self.format_float(self.load(self.patient_dir_path[n]+'/data_info.txt'))
        bpm_val = data_info[0]
        sample_period = data_info[1]
        return pulse_data(data_clean, data_filtered1, data_filtered2, data_final, bpm_val, sample_period)

        # Take information from .txt file and format into list
        def load(self, fullpath):
            return [line.rstrip('\n') for line in open(fullpath)]
```
The method ```format_float()``` simply formats whatever data comes from the patient's ```.txt``` data files into ```float```'s. This is called within ```load_all_data()``` in order simplify the loading of data into the GUI.
```
    # Format unformatted data (from .txt file) as float
    def format_float(self, raw):
        x = []
        for i in range(len(raw)):
            x.append(float(raw[i]))
        return x
```
The last bit of functionality from within the ```file_manager``` class is it's ```check_name()``` method. Which searches the list of patient names for the given ```name```, and says whether the name is available.
```
    # Checks database for matching Patient Directory
    # returns 0 if Patient Directory name is taken
    # returns 1 if Patient Directory is available
    # name @param is NOT formatted when passed
    def check_name(self, name):
        print "-----"
        dir_name = name.replace(" ","_")
        print name
        print dir_name == self.patient_dir_names[0]
        print self.patient_dir_names.count(dir_name)
        if self.patient_dir_names.count(dir_name) > 0:
            return 0
        return 1
```
This is utilized for maintaining patient files, checking name availability for new patients, and many other purposes in future builds.

*All code referenced on this page can be found [here](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/functionality-committed-final/file_manager.py)*