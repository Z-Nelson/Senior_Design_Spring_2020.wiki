<div class='markdown-body' style="font-size:14px; font-family:Cambria;">
# <font color='#75540F'>Getting Started</font>

***

## <font color='#2FBF70'>Installation</font>

- Install LabVIEW on your computer.  For instructions on this, go to [http://www.ni.com/tutorial/13413/en/](http://www.ni.com/tutorial/13413/en/).
- Go to the GitHub Repository found at [https://github.com/TerryMcGinnis01/dcvZoningApparatusLabVIEW](https://github.com/TerryMcGinnis01/dcvZoningApparatusLabVIEW).  Here, click "Clone or download" and then click "Download ZIP".  Extract the Compressed Folder to a desired location. You can also look at the Wiki on the Repository as another resource for using this apparatus.

![](images/repositoryZip.png)

***

<div style="page-break-after: always;"></div>

## <font color='#2FBF70'>Using the Apparatus</font>

### 1. Open the VI

1. Go to the file location of the folder extracted from the GitHub repository.  Inside of the extracted folder, open the "everything" folder.

![](images/everythingLocation.png)

2. From there, open the "everything.vi".  LabVIEW will open the file, and the VI should show the following Front Panel.

![](images/frontPanelStartup.png)

### 2. Configure the DAQ (only needs to be done once per computer)

1. Plug in the USB on the apparatus to a port on the computer. Ensure that the DAQ, Arduino Mega and Arduino Uno are powered on. There are light indicators on each device that can be seen by looking at the devices on the back panel of the apparatus.
2. Open the block diagram.
3. Double click to the DAQ Assistant in the Airflow loop. The DAQ Assistant window will open.

![](images/error-201003-1.png)

4. In the DAQ Assistant window, right click Flow Meter 3 and click "Change Physical Channel...".

![](images/error-201003-2.png)

<div style="page-break-after: always;"></div>

5. Click the appropriate channel, then click "OK". For Flow Meter 3, choose channel "ai3".

![](images/error-201003-3.png)

6. Repeat steps 4 and 5 for the other flow meters.  Flow Meter 2 and Flow Meter 1 channels are "ai2". and "ai1", respectively. Once done, click "OK" in the DAQ Assistant window. This will rebuild the DAQ Assistant.
7. Repeat steps 5-7 for the DAQ Assistant in the plenum fan loop.  The channel to switch to is "ao0".

![](images/error-201003-4.png)

8. Save the VI.

<div style="page-break-after: always;"></div>

### 3. Configure the Arduinos (only needs to be done once per computer)

1. Unplug the USB going to the Arduino Uno from the 4-port USB hub located on the back panel of the apparatus. Leave the Arduino Mega plugged in.

![](images/usbHub.png)

2. On the Front Panel, click the dropdown menu on the "VISA- Arduino Mega".  There should show 3 COM options. If not, click the "Refresh" option located under the COM options on the LabVIEW Front Panel, and check that the Arduino Mega is plugged in.

![](images/megaConfigure.png)

3. Click on the COM option that is neither COM5 nor COM6.
4. Plug the Arduino Uno back into the USB hub located on the back panel of the apparatus.
5. On the Front Panel, click the dropdown menu on the "VISA- Arduino Uno". There should show four COM options now.

<div style="page-break-after: always;"></div>

6. Click on the COM option that was not previously shown.

![](images/unoConfigure.png)

7. The Arduinos have been configured. The COM for each Arduino will not change as long as you use the same computer, so make a note of which COM to use for the next time you open the VI.

### 4. Run the VI

1. Ensure all valves are closed.
2. Plug in the Apparatus to an outlet.
3. Click on the "Run" arrow, located in the top left of the Front Panel. You should hear a click from the apparatus as the stepper motors lock up for a second.

![](images/run.png)

<div style="page-break-after: always;"></div>

### 5. Try the Controls

![](images/functions.png)

#### <font color='blue'>Plenum Fan:</font>

Enter 0-100 to control the fan's speed.

#### <font color='green'>Lights & Circulation Fans:</font>

Change between 0 or 1. 0 is off, 1 is on.

#### <font color='red'>Motors:</font>

Enter 0-100 to control the % the valves are open. 0 is closed, 100 is fully open.

### 6. Stopping the VI

To stop the VI, click on the STOP button on the Front Panel.
</div>
