# Arduino - Relay 

Relay modules are essential components in control and automation systems that have the ability to switch on and off larger loads. In most laboratories, relays are used to control pumps and other timed equipment. Additionally, they are widely used in fields such as industrial control systems, home automation (lights, fans), automotive electronics (ignition, fuel pumps), and telecommunications. 

Relay modules have many advantages over traditional switches, such as the ability to isolate electrical components. This is useful for applications where circuits are connected to multiple paths. Relays can also handle high voltage and high current loads, making them ideal for use in power control applications. This tutorial will explore the different types of relays, their functionalities, and how to implement one on an Arduino microcontroller. 

### How the relay works

The basic structure of a relay module is comprised of an electromagnet, a spring-loaded armature (coil), and a set of normally open (NO) and normally closed (NC) contacts. The two inputs are low trigger and high trigger while the outputs are the open and closed contacts. 

<p align="center">
  <img width=70% height=70% src="https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Naz_1.png">
</p>

<p align="center">
Detailed look into a relay. Note the coil and the armature used to energize and de-energize. 
</p>



A relay determines how to switch on/off based on specific contacts being energized. For example, when there is no voltage applied across the coil, the switch is open and the device is inactive. Once a sufficient voltage is applied across the coil, the switch closes and the device turns on. This is the case for a high level trigger that is normally open. The opposite is true for high level trigger in a normally closed case.  

Essentially, when the electromagnet is energized, the coil is attracted towards the electromagnet, causing the normally open (NO) contacts to close and the normally closed (NC) contacts to open. This can be seen in the image above. When the coil is energized, it moves the armature and makes contact with the moveable contact. The contact connects the load to the power source, thus switching the high voltage or high current circuit. When the electromagnet is de-energized, the spring-loaded coil returns to its original position, disconnecting the load from the power source.


### How to set up with an Arduino

What is required to set up a flashing LED using a 1 channel relay module. 
1) An Arduino Uno
2) 1 Channel relay module 
3) 1 LED
4) A 5v External DC power supply
5) Jumper wires

<p align="center">
  <img width=70% height=70% src="https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Naz_3.png">
</p>

<p align="center">
A one channel relay. There are only one NC, CC, and NO ports. 
</p>



### Wiring

Take three jumper wires and connect Vcc, ground, and input ports to a breadboard. Using additional jumper wires follow the connections below. 

<p align="center">
  <img width=70% height=70% src="https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Naz_4.png">
</p>

Relay → Arduino

Ground → Gnd

Vcc → 5 v

Input → any number 2-13. In this case 10 was used. 


Now take your LED. This can be inserted into the breadboard or connected using jumper wires. The shorter end of the LED needs to be grounded (black wire on LED) and the longer side (red wire on LED) has to be connected to the normally closed (NC) port on the relay. 

Using an external power supply, connect the negative side to ground on the breadboard and positive to  common contact (COM). Both the led and power supply ground can be connected to the same row used by the relay on the breadboard. As described above, we can determine the functionality of the relay by setting either NC or normally open (NO) to be the high level trigger. In this case we will be using NC.

### Some Code
```
#define relayPin 10 // can define your own pin used 

void setup() {
  pinMode(relayPin, OUTPUT);

}

void loop() {
    digitalWrite(relayPin, LOW); 
    delay(10000); // how long you want it to stay in that position 1000=1 second
    digitalWrite(relayPin, HIGH);
    delay(10000);
}
```


When setting the relayPin to low, there is 0V being sent to the relay keeping the light off. After 10 seconds, the arduino programs the pin to high (5v) making the LED turn on for 10 seconds. This will keep repeating until the user disconnects. 

This code can be expanded upon as relays come with multiple channels and can be used to control many devices at once. There are also many different types of relays. In this example an electromechanical relay was used. Other types include Solid-State, reed, and hybrids of electromagnets and semiconductor materials. 

All of the relay types mentioned have fast switching speeds and low power consumption, making them suitable for general use. However, solid-state relays have limited voltage and current ratings making them not suitable for high inrush current. Reed relays, on the other hand, are ideal for their small size and high reliability, but may suffer from contact bounce (unintended toggling between open and closed). Ultimately, if cost is not a concern, hybrids are usually the best option due to their high switching frequency, reliability, and high voltage and current ratings.



### Further Applications

Relay modules are a simple and cost-effective solution that offer several advantages. With just a coil voltage, they can be easily controlled, eliminating the need for complicated circuits involving mosfets and gate drivers as switches. This makes them ideal for high-quality industrial applications. However, relays have slower switching speeds compared to mosfet-based approaches, which restricts their use for applications like BLDC motor drivers that require high switching speeds to drive the motor. Another downside is that relays tend to be excessively sized. 

Relays are the ideal choice for applications that prioritize simplicity and cost-effectiveness in non-fast switching scenarios. In control and automation systems, relay modules are vital components that offer reliability, durability, and versatility. They also provide a safe and controlled method to switch high voltage or high-power circuits while maintaining electrical isolation. With the advancements in technology and the growing demand for automation and control systems, relay modules are likely to play an even more important role in the future.


### Sources 

- “4 Channel 5V Relay Module.” Wiki, http://wiki.sunfounder.cc/index.php?title=4_Channel_5V_Relay_Module. 
- “5V Single-Channel Relay Module.” Components101, https://components101.com/switches/5v-single-channel-relay-module-pinout-features-applications-working-datasheet.
- Dickinson, Ryan. “How Does a Relay Work? Learn Relay Basics: MRO Electric.” MRO Electric Blog, 28 Apr. 2022, https://www.mroelectric.com/blog/how-does-a-relay-work/. 

Word count: 953



