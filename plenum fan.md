<div class='markdown-body' style="font-size:14px; font-family:Cambria;">
# <font color='#75540F'>Plenum Fan</font>

## <font color='#2FBF70'>Hardware:</font>

- DAQ USB-6001 (1)
- 0-10 V input variable speed fan (1)

## <font color='#2FBF70'>How the vi Works:</font>

This takes a % input, and interpolates to find the required voltage to output between 0-10 V to the plenum fan.

![](images/plenumFan.png)

### Plenum Fan (Sub-VI)

This interpolates to find the required voltage output based on the % Power input.

![](images/plenumFansubvi.png)

</div>
