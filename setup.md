#Using the apparatus

## Installation

1. Download the "everything" folder.

## Setup and Procedure
1. Ensure all valves start in the closed position on the physical apparatus.
2. Plug in usb to computer, and ensure DAQ & Arduinos are powered on.
3. Plug in the apparatus.
4. Open the "everything.vi".  Ensure all SubVI's are in the same folder.
5. Open the block diagram.  Change the channels in each DAQ Assistant to the channel name on the connected DAQ.

![](images/error-201003-1.png)
![](images/error-201003-4.png)

6. Choose the correct COM on the Arduino Mega and Arduino Uno.

![](images/setupCom.png)

7. Ensure the switches "Airflow", "plenum fan", "co2 & temp", and "motors" are set to true.
8. Click run. The apparatus should be running smoothly.  
9. Once completed, set all controls to zero. Switch "Airflow", "plenum fan", "co2 & temp", and "motors" off. The vi should stop.
