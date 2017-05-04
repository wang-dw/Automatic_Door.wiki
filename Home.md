Welcome to the Automatic_Door wiki!
# Introduction

[[**Video Demo**](https://youtu.be/TQqBGuSrVks)]

![](https://github.com/wang-dw/Automatic_Door/blob/master/Media/Final_pic.jpg)

For this automatic door system, I will be opening the doors using a BYJ48 stepper motor along with HC-SR501 PIR Motion sensor. When motion is detected, the door will open and close after a certain amount of time. If the PIR Motion Sensor senses anything, the door will not close and instead stay open and repeat. When it is closing, I will use the HC-SR04 Ultrasonic sensor to detect whether or not there is something in the way of the door as a safety feature. If there is something in between the door, a piezo buzzer will go off and it will reopen for a bit and repeat. There will also be a push button implemented as a locking feature to prevent any functions of the door from working until it is pressed again.

## Parts Required

* Arduino Uno
* BYJ-48 Stepper Motor
* ULN2003 Motor Driver
* HC-SR501 PIR Motion Sensor
* HC-SR04 Ultrasonic Sensor
* Push Button
* Piezo Buzzer
* 10k Ohm Resistor
* M-to-M Jumper Wires
* M-to-F Jumper Wires