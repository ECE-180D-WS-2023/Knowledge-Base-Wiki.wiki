# Arduino - Relay 

Relay modules are essential components in many control and automation systems. They are components that have the ability to switch on and off larger loads using a lower input power. In most laboratories, relays are used to control pumps and other timed equipment. Additionally, they are widely used in various fields such as industrial control systems, home automation (lights, fans), automotive electronics (ignition, fuel pumps), and telecommunications, among others. 

Relay modules have many advantages over traditional switches. They have the ability to  isolate the electrical components. This is useful for applications where the circuits are connected to multiple paths. Relays can also handle high voltage and high current loads, making them ideal for use in power control applications. 

### How the relay works

The basic structure of a relay module is comprised of an electromagnet, a spring-loaded armature (coil), and a set of normally open (NO) and normally closed (NC) contacts. The two inputs are low trigger and high trigger. The outputs are the open and closed contacts. 

![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Naz_1.png)
Detailed look into a relay. Note the coil and the armature used to energize and de-energize. 


When there is no voltage applied across the coil, the switch is open and the device is inactive. Once a sufficient voltage is applied across the coil, the switch closes and the device turns on. This is the case for a high level trigger that is normally open. The opposite is true for high level trigger in a normally closed case. 

Essentially, when the electromagnet is energized, the coil is attracted towards the electromagnet, causing the normally open (NO) contacts to close and the normally closed (NC) contacts to open. This connects the load to the power source, thus switching the high voltage or high current circuit. When the electromagnet is de-energized, the spring-loaded coil returns to its original position, disconnecting the load from the power source.


### How to set up with an Arduino

What you require to set up a flashing LED using a 1 channel relay module. 
1) An Arduino Uno
2) 1 Channel relay module 
3) 1 LED
4) A 5v External DC power supply
5) Jumper wires


![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Naz_3.png)
A one channel relay

### Wiring

Take three jumper wires and connect Vcc, ground, and input ports to a breadboard. Using additional jumper wires follow the connections below. 

![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Naz_4.png)

Relay → Arduino
Ground → Gnd
Vcc → 5 v
Input → any number 2-13. In this case 10 was used. 


Now take your LED. This can be inserted into the breadboard or connected using jumper wires. The shorter end of the LED needs to be grounded and the longer side has to be connected to the normally closed (NC) port on the relay. 

![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Naz_5.png)

Taking your external power supply, connect the negative side to ground on the breadboard and positive to  common contact (COM). Both the led and power supply ground can be connected to the same row used by the relay on the breadboard. As described above, we can determine the functionality of the relay by setting either NC or normally open (NO) to be the high level trigger. In this case we will be using NC.




 


