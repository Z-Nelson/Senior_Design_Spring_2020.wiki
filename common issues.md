# Common Issues

## Error -1073807343 occurred at Property Node

One or both of the Arduinos are not configured. See "3. Configure the Arduinos" on page 7 for steps on how to resolve this issue.

## Error -201003 occurred at DAQmx Create Channel

The DAQ is not configured.  See "2. Configure the DAQ" on page 5 for steps on how to resolve this issue.


## Error -224606 Internal Software Error in MIO

This is a timing error.  Data is still in the buffer when trying to acquire new data.  This error is occurring in the airflow sensor loop.  To solve, set the wait time higher, the rate higher, or the number of samples lower.  This may need to be adjusted sometimes for longer runtimes.

![](images/error-224606.png)

## Motors not moving:

Check that the grounds are connected to the Arduino Mega.  If one is not, a stepper motor will make a distinct buzzing noise while powered, and will be locked.
</div>
