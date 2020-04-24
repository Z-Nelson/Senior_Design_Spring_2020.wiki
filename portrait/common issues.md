<div class='markdown-body' style="font-size:14px; font-family:Cambria;">
# <font color='#75540F'>Common Issues</font>

## <font color='#2FBF70'>Error -1073807343 occurred at Property Node</font>

One or both of the Arduinos are not configured. See "3. Configure the Arduinos" on page 7 for steps on how to resolve this issue.

## <font color='#2FBF70'>Error -201003 occurred at DAQmx Create Channel</font>

The DAQ is not configured.  See "2. Configure the DAQ" on page 5 for steps on how to resolve this issue.


## <font color='#2FBF70'>Error -224606 Internal Software Error in MIO</font>

This is a timing error.  Data is still in the buffer when trying to acquire new data.  This error is occurring in the airflow sensor loop.  To solve, set the wait time higher, the rate higher, or the number of samples lower.  This may need to be adjusted sometimes for longer runtimes.

![](images/error-224606.png)

## <font color='#2FBF70'>Motors not moving:</font>

Check that the grounds are connected to the Arduino Mega.  If one is not, a stepper motor will make a distinct buzzing noise while powered, and will be locked.
</div>
