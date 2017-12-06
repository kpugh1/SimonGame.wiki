# Set up
 You should make sure that you have the arduino IDE on your computer. [Download](https://www.arduino.cc/en/Main/Software)

!["Image of Schematic"](http://i65.tinypic.com/2j67doz.png)
This is the schematic for the the circuit. 

## Placing the LED
When putting the Leds in place remember that an Led has a cathode and an anode. The anode is the positive charge while the cathode holds the negative charge. The anode is the longer metal coming out of the led. This side should be connected to the pin of the arduino. The cathode which is shorter should be connected to the ground state and the resistor.

## Placing the push button
When placing the push button make sure that both sides are getting the charge. The two pins on the push button that is parallel to one another should go to ground while the other pins parallel to one another should go to the power.For the pins connected to power the resistor should be in between the wire to the pin and the wire to power.

## Placing the Piezo buzzer
The Piezo buzzer is the most simple of the the three. You just have to connect the positive end to the pin of the arduino and the other is connected to ground.


![TinkerCad ](http://i65.tinypic.com/2mq6pl5.png)
In the end it should look like this 

The next step is to use the code in this repository and place it in the Arduino IDE that you should of downloaded. Compile the code and make sure you see "Successfully Compiled" . Then upload the code onto the Arduino and it should run properly.