# Plenum Fan

## Hardware:

- DAQ USB-6001 (1)
- 0-10 V input variable speed fan (1)

## How the vi Works:

This takes a % input, and interpolates to find the required voltage to output between 0-10 V to the plenum fan.

![](images/plenumFan.png)

### Plenum Fan (Sub-VI)

This interpolates to find the required voltage output based on the % Power input.

![](images/plenumFansubvi.png)
