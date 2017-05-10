## Setting up the Raspberry Pi Zero 
There are no special installation or configuration stuffs needed for this project, so I won't get into the play-by-play of setting up the Pi. I just did a plain boot on NOOBS operating system, which can be downloaded from the Adafruit website. I will, however, link the fantastic [Raspberry Pi NOOBS](https://www.raspberrypi.org/help/noobs-setup/2/) setup guide on the RPi website- it is very useful. 
Now onto some **Libraries** you'll need to install on the Pi for this project...

![](https://github.com/oakleyKatt/ArduinoPulseMonitor/blob/master/PulseMonitor-WikiImages/rpi_logo.jpg)

# Libraries
## To Install
### matplotlib
[matplotlib](https://matplotlib.org/) is the plotting tool I used for displaying the pulse waveform. All you need to do to install it on the Pi is type this command into the Terminal
```
sudo apt-get install python-matplotlib
```

## Pre-installed
Since NOOBS already comes pre-installed with lots of programming goodies, you won't need install any other libraries. But I still wanted to include a list of links for some main libraries I use in this project:

[Python 2.7](https://www.python.org/download/releases/2.7/)

[TKinter](https://wiki.python.org/moin/TkInter)

[os](https://docs.python.org/2/library/os.html)

## Arduino
There are no external libraries you need to install on the Arduino, so once you upload ```singleDelayLFT-rpi.ino``` onto the Arduino board, it's plug-n-play from there.
