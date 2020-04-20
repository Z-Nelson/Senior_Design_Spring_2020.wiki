# Getting Started

***

## Installation

- Install LabVIEW on your computer.  For instructions on this, you can go to [http://www.ni.com/tutorial/13413/en/](http://www.ni.com/tutorial/13413/en/).
- Go to the GitHub Repository found at [https://github.com/TerryMcGinnis01/Senior_Design_Spring_2020](https://github.com/TerryMcGinnis01/Senior_Design_Spring_2020).  Here, click "Clone or download" and then click "Download ZIP".  Extract the Compressed Folder to a desired location. Also, you can look at the Wiki on the Repository as another resource for using this apparatus.

![](images/repositoryZip.png)

***

## Using the Apparatus

### 1. Open the VI

1. Go to the file location of the folder extracted from the GitHub repository.  Inside of the extracted folder, open the "everything" folder.

![](images/everythingLocation.png)

2. From there, open the "everything.vi".  LabVIEW will start up, and the VI should show the following front panel.  This VI can be used to test that each component in the apparatus is working.

![](images/frontPanelStartup.png)

### 2. Configure the DAQ (only needs to be done once per computer)

1. Plug in the usb on the apparatus to a port on the computer. Ensure that the DAQ, Arduino Mega and Arduino Uno are powered on. There are light indicators on each device.

2. Open the block diagram.
3. Double click to the DAQ Assistant in the Airflow loop. The DAQ Assistant window will open.

![](images/error-201003-1.png)

4. In the DAQ Assistant window, right click Flow Meter 3 and click "Change Physical Channel...".

![](images/error-201003-2.png)

5. Click the appropriate channel, then click "OK". For Flow Meter 3, choose channel "ai3".

![](images/error-201003-3.png)

6. Repeat steps 4 and 5 for the other flow meters.  Flow Meter 2 and Flow Meter 1 channels are "ai2". and "ai1", respectively. Once done, click "OK" in the DAQ Assistant window. This will rebuild the DAQ Assistant.
7. Repeat steps 5-7 for the DAQ Assistant in the plenum fan loop.  The channel to switch to is "ao0".

![](images/error-201003-4.png)

8. Save the VI.

### Configure the Arduinos

1. On the apparatus, unplug the Arduino Uno from the USB hub.
2. On the front panel,
