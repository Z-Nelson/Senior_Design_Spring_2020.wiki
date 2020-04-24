<div class='markdown-body' style="font-size:14px; font-family:Cambria;">
# <font color='#75540F'>Volumetric Airflow Sensors</font>

## <font color='#2FBF70'>Hardware:</font>

- DAQ USB-6001 (1)
- Airflow sensors (3)

## <font color='#2FBF70'>How the vi Works:</font>

![](images/massFlowSensors.png)

LabVIEW continuously reads 3 voltages from the airflow sensors.  Each voltage reading is passed through a calibration equation (shown in "Formulas" below) to calculate the CFM.  The average of the most recent 5 CFM readings from each sensor are displayed. The sensors have a range of 0-10 CFM.

<div style="page-break-after: always;"></div>

### Averaging Terms Sub-VI:

![](images/avg5Terms_sub.png)

### Formulas:

Formulas can be edited by double clicking on their icon.  The current ones used are based on previous calibration experiments.

#### Formula 1, 2 & 3 respectively:

![](images/formula.png)

![](images/formula2.png)

![](images/formula3.png)

</div>
