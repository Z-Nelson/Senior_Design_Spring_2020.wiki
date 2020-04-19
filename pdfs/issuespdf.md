# Troubleshooting

## Error -1073807343 occurred at Property Node

One or both of the arduinos are not configured.  Make sure the usb is connected and that the VISA names are declared properly.  The COM ports will vary with each computer.  You may connect the arduinos one at a time, and use the dropdown menu in labview to determine which COM to use.  

![](.\images\error-1073807343.png)

## Error -201003 occurred at DAQmx Create Channel

The DAQ is not configured.  Steps to fix:

1. Ensure that the DAQ is connected and powered
2. Open the block diagram
3. Double click to the DAQ Assistant in the Airflow loop
![](.\images\error-201003-1.png)
4. In the DAQ Assistant window, right click Flow Meter 3 and click "Change Physical Channel..."
![](.\images\error-201003-2.png)
5. Choose the channel matching the Current Physical Channel(s)
![](.\images\error-201003-3.png)
6. Repeat steps 4 and 5 for each other channel, then select "OK"
7. Do the same for the DAQ Assistant in the plenum fan loop
![](.\images\error-201003-4.png)


## Error -224606 Internal Software Error in MIO

This is a timing error.  Data is still in the buffer when trying to acquire new data.  This error is occurring in the airflow sensor loop.  To solve, set the wait time higher, the rate higher, or the number of samples lower.  This may need to be adjusted sometimes for longer runtimes.

![](.\images\error-224606.png)

## Motors not moving:

Check that the grounds are connected to the arduino mega.  If one is not, the motor will make a distinct buzzing noise while powered, and will be locked.
