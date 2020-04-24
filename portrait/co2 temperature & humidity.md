<div class='markdown-body' style="font-size:14px; font-family:Cambria;">
# <font color='#75540F'>CO2, Temperature & Humidity Sensors</font>
## <font color='#2FBF70'>Hardware:</font>

- Arduino Uno (1)
- 8-channel multiplexer (1)
- Grove - CO2 & Temperature & Humidity Sensors for Arduino - SCD30 (https://www.seeedstudio.com/Grove-CO2-Temperature-Humidity-Sensor-SCD30-p-2911.html) (6)

## <font color='#2FBF70'>How the Arduino Code Works:</font>

The Arduino code scans through the 8 channels of the multiplexer and if there is data available to read from the sensor, it will read the data and write to the buffer 2 "identifier" bytes plus the data read.
## <font color='#2FBF70'>How the VI Works:</font>

![](images/co2.png)

LabVIEW checks the buffer for incoming bytes.  The first 2 bytes received determine the indicator it will be shown in.  It displays each reading in a separate indicator.  The data is timestamped and appended to a plain text file.

<div style="page-break-after: always;"></div>

### Indicators (Sub-VI):

A case structure for knowing which indicator to go to. Note the temperature cases convert from Celsius to Fahrenheit.

![](images/co2subvi1.png)

![](images/co2subvi2.png)

![](images/co2subvi3.png)

## <font color='#2FBF70'>Example:</font>

If the Arduino sends "t521.3" at 5:31 pm, LabVIEW interprets this as the temperature from sensor 5 (t5).  So 21.3 is displayed in the t5 indicator. It appends to the text file "5:31:05 PM - t521.3" in a new line.
</div>
