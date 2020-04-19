# Volumetric Air Flow Sensing:

## Hardware:

- 1 DAQ
- 3 airflow sensors

## How the vi Works:

![](images/massFlowSensors.gif)

LabVIEW continuously reads 3 voltages from the airflow sensors.  Each voltage is passed through an equation to calculate the CFM.  The average of the most recent 5 CFM readings from each sensor are displayed.

### The sub-vi:

averages 5 terms

![](images/avg5Terms_sub.png)
