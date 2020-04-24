# Lights, Motors & Circulation Fans</font>

## Hardware:

- Arduino Mega 2560 R3 (1)
- TB6600 Stepper Motor Drivers (10)
- 4-Wire NEMA 17 Stepper Motors (10)
- Relays (4)

## How the vi Works:

![](images/SimultaneousControl.png)

LabVIEW checks the buffer for a "ready to receive" byte from Arduino.  When received, LabVIEW sends a string containing a confirmation byte, motor positions, and on/off for each relay.

The string sent from LabVIEW breaks down as follows:
- a confirmation "!" character.
- 5 digit integers for each motor #1-10, with left padding of any needed 0's. The controls used on the Front Panel are normalized for the gate and needle valves.
- a single 0 or 1 for all circulation fans.
- a 0 or 1 for each relay.

## How the Arduino Code Works:

Arduino communicates to LabVIEW via serial protocol.  It sends a signal if it is ready to receive information, and waits until LabVIEW sends and acknowledged signal, followed by information about lights, circulation fans & stepper position for each motor. Arduino stores that information, closes communication and moves everything to the right place.  It sends an open signal once it is finished, and the process repeats.
