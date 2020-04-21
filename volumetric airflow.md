# Volumetric Airflow Sensors

## Hardware:

- DAQ USB-6001 (1)
- Airflow sensors (3)

## How the vi Works:

![](images/massFlowSensors.png)

LabVIEW continuously reads 3 voltages from the airflow sensors.  Each voltage reading is passed through an equation to calculate the CFM.  The average of the most recent 5 CFM readings from each sensor are displayed.

### The sub-vi:

Averages the last 5 voltage readings

![](images/avg5Terms_sub.png)

<div style="page-break-after: always;"></div>

### Formulas:

Formulas can be edited by double clicking on their icon.  The current ones used are based on previous calibration experiments.

#### Formula:

![](images/formula.png)

#### Formula2:

![](images/formula2.png)

#### Formula3:

![](images/formula3.png)
