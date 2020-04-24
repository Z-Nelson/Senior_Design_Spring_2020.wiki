<div class='markdown-body' style="font-size:14px; font-family:Cambria;">
# <font color='#75540F'>Common Issues</font>

## <font color='#2FBF70'>Error -1073807343 occurred at Property Node</font>

One or both of the Arduinos are not configured. Steps to fix:

1. On the apparatus, unplug the Arduino Uno from the USB hub.
2. On the Front Panel, click the dropdown menu on the "VISA- Arduino Mega".  There should show 3 COM options. If not, click refresh and ensure the Arduino Mega is plugged in.

![](images/megaConfigure.png)

3. Click on the COM option that is neither COM5 nor COM6.
4. Plug the Arduino Uno back into the USB hub.
5. On the Front Panel, click the dropdown menu on the "VISA- Arduino Uno". There should show 4 COM options now.

<div style="page-break-after: always;"></div>

6. Click on the COM option that was not previously shown.

![](images/unoConfigure.png)

7. The Arduinos have been configured. The COM for each Arduino will not change as long as you use the same computer, so make a note of which COM to use for the next time you open the VI.

![](images/error-1073807343.png)

<div style="page-break-after: always;"></div>

## <font color='#2FBF70'>Error -201003 occurred at DAQmx Create Channel</font>

The DAQ is not configured.  Steps to fix:

1. Plug in the usb on the apparatus to a port on the computer. Ensure that the DAQ, Arduino Mega and Arduino Uno are powered on. There are light indicators on each device.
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

## <font color='#2FBF70'>Error -224606 Internal Software Error in MIO</font>

This is a timing error.  Data is still in the buffer when trying to acquire new data.  This error is occurring in the airflow sensor loop.  To solve, set the wait time higher, the rate higher, or the number of samples lower.  This may need to be adjusted sometimes for longer runtimes.

![](images/error-224606.png)

## <font color='#2FBF70'>Motors not moving:</font>

Check that the grounds are connected to the Arduino Mega.  If one is not, the motor will make a distinct buzzing noise while powered, and will be locked.
</div>
