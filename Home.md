# Welcome to the Senior_Design_Spring_2020 wiki!

Here there are pages for setup, troubleshooting & understanding each function better.

## A single vi:

![](images/everything.png)

![](images/singleVi.png)

### How the vi Works:

This vi contains 4 simultaneously executed while loops, each performing a major function of the apparatus.  These 4 main functions are:

- Control of the plenum fan
- Control of the lights, circulation fans, and valves
- Sensor readings of airflow into each zone
- Sensor readings of the CO2, temperature, and humidity in each zone, inlet, outlet, and main return

The while loops are executed while true. To end the run, switch all 4 loops to false.
