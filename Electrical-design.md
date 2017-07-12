# Electrical design

## Connecting the Dynamixel motors to Raspberry pi 3
 
For both the wheel (drive) and steering wheel motors Dynamixel AX 12 was used. Unlike other servos, the AX 12 doesn’t respond to PWM signals, but a slightly more complicated protocol of instructions for reading and writing onto its memory. This communication happens over a half-duplex UART port, using only one wire for both sending and receiving. What this means is that it is needed to build a small circuit that converts full-duplex into half-duplex. This can be done with a 74LS241 tri-state buffer and a 10k resistor.

This is circuit is visible here:

![Raspberry PI to AX12 circuit](http://www.sze.hu/~herno/robotics/Ax12RaspberryCircuit.png)

The motor script can be found in the `rpi` branch (`ax12.py`) and it is based on the 3 following scripts:

* Jesse Merritt: https://github.com/jes1510/python_dynamixels
* Josue Alejandro Savage: http://savageelectronics.blogspot.it/2011/01/arduino-y-dynamixel-ax-12.html
* Tulakan Ruangrong https://github.com/aimlabmu/dynamixel-rpi/blob/master/ax12/ax12.py
