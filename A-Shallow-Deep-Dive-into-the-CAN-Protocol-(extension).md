# A Shallow Deep Dive Into the CAN Protocol

What if I told you that there exists a simple low-cost technology that you can utilize in your projects to land that much coveted summer internship? This versatile technology also has the potential to bring autonomous driving into a reality of our everyday lives.

Join me on this journey of discovering what this protocol is about and, to give a little incentive, I guide you on a simple application where we create a reflex game between two people using this technology.

You CAN do this!

## What is CAN

Controller Area Network or CAN is a network technology primarily used in embedded systems that provide fast communication amongst microcontrollers while being cost-effective. Notably, a network can function as a series of nodes and operate without a host computer [[1](#links)]. 

*Ok, but what does that mean!?* It means that there isn't a central computer delegating tasks and controlling how messages are sent or received. Like some cryptocurrencies, a CAN bus is a decentralized network that is able to send messages efficiently across its network. With the way the CAN is implemented, industries such as automotive, medical, and defense did not have to spend most of their funding on network implementation. The automotive industry created the protocol to reduce wiring across the multiple instruments in a car. In the medical field, CAN is used for real-time control between Class III medical devices (devices that sustain or support life) and peripheral. [[6,7](#links)]. Finally, one of my coworkers was telling me that they used CAN for satellites in Boeing.

Some characteristics of CAN [[2](#links)]:
- ~~preserving foods~~
- needs only two wires to communicate
- operates at data rates up to 1 Mb/s
- supports a max of 8 Bytes per message frame
- supports message priority
- supports ID lengths of of 11-bits and 29-bits

Some other industries of where CAN is used:
- manufacturing
- railroads
- elevators and escalators (where I use it for my job :nail_care:)

Similar technologies to CAN [[4](#links)]:
- ~~electric can-opener~~
- ethernet w/ TCP/IP (expensive :thumbsdown:)
- FPD-link

## More use cases for CAN:
One of the most exciting potential use cases for the CAN protocol is in the development of
autonomous vehicles. Autonomous vehicles, also known as self-driving cars, have the potential
to revolutionize transportation as we know it, but they require highly reliable and secure
communication systems to function safely and efficiently. The CAN protocol provides a proven
and robust means of transmitting data between different components of a vehicle's control
system, making it an ideal choice for autonomous vehicles.

With the CAN protocol, different components of a self-driving car, such as the sensors, the
computer that processes sensor data, and the actuators that control the vehicle's movement,
can communicate with each other in real-time. This enables the car to make split-second
decisions based on the data it receives, ensuring that it can operate safely and smoothly.
One key advantage of using the CAN protocol in autonomous vehicles is its fault-tolerant
nature. If a component fails, the CAN protocol can quickly and reliably reroute data to another
component to ensure that the vehicle continues to operate without interruption. This is crucial for
ensuring the safety of passengers and other road users.

Another advantage of using the CAN protocol in autonomous vehicles is its flexibility. As
autonomous vehicle technology evolves and new sensors and components are added to
vehicles, the CAN protocol can easily be updated to support these changes. This means that
the same communication infrastructure can be used across different generations of autonomous
vehicles, reducing the need for costly and time-consuming re-engineering.

Finally, the use of the CAN protocol in autonomous vehicles has the potential to reduce the
complexity and cost of vehicle wiring. With the traditional wiring systems used in non-
autonomous vehicles, each component requires its own wiring and connectors, leading to a
complex and expensive wiring harness. By contrast, with the CAN protocol, all components can
share a single wiring harness, reducing the amount of wiring required and simplifying the overall
system.

While CAN has many advantages, there are also some disadvantages to consider. One of the
main drawbacks is its limited bandwidth, which can make it challenging to transmit large
amounts of data quickly. Additionally, the lack of built-in security features can leave networks
vulnerable to hacking and other security breaches. Another potential issue is the potential for
electromagnetic interference, which can disrupt signal transmission and cause errors in
communication. Finally, the cost of implementing a CAN network can be high, particularly for
smaller systems, making it less accessible for some applications. Overall, while CAN is a
powerful tool for communication in many contexts, it may not always be the best choice
depending on the specific needs of a given application.

The use of the CAN protocol in autonomous vehicles has the potential to revolutionize the
transportation industry by enabling the development of safe, reliable, and cost-effective self-
driving cars. With its fault-tolerant nature, flexibility, and ability to reduce wiring complexity, the
CAN protocol is an ideal choice for the complex communication systems required for
autonomous vehicles. As self-driving car technology continues to evolve, we can expect to see
the use of the CAN protocol become increasingly widespread in the automotive industry.


## Digging Deeper into :canned_food:

### Hardware Principles

As mentioned earlier, a network using CAN only needs two wires to operate:

<img width="1440" alt="image" src="https://user-images.githubusercontent.com/66290894/218182132-b87afaed-96fc-472a-818d-404dfaf79e87.png"> [[1](#links)]

This significantly reduces the wires needed to connect the network, and is why it was and still is popular in the automobile industry. The motivation behind the CAN protocol was to reduce costs by reducing the use of copper wire:

![image](https://user-images.githubusercontent.com/66290894/218182038-5c71639b-a748-4b06-8a9f-f547c59a5874.png) [[2](#links)]

We can break down a node into three parts:

<img width="770" alt="image" src="https://user-images.githubusercontent.com/66290894/218181390-546e2749-774b-40f2-89ee-fbb928902026.png"> [[1](#links)]

1. Microprocessor
   <p>
      The microprocessor is responsible for decoding messages received and decides what messages to transmit.
   </p>
2. CAN controller
   <p>
      The controller is responsible for receiving and storing messages until a full message frame is received to process.
   </p>
4. Transceiver
   <p>
      The tranceiver converts the data from the bus to a format that the CAN controller can understand. It also converts the message from the controller to a format the bus accepts. 
   </p>
[[1](#links)]

### Software Principles

*Well that's cool and all, but how CAN I use this!?* I gotchu!

There are many abstractions and API's created for the user to be able to use the CAN protocol. In my job, I am able to use CAN on python, C++, and C to interact and send signals to the elevator system.

Really, all we need to focus on as users are:
1. Message ID's
   <p>
      There exists two different standards for the protocol: Standard CAN and Extended CAN.
   
      Standard CAN has a message ID of 11 bits, therefore, we can have 2<sup>11</sup> or 2048 different identifiers from 0 to 2047.
      Extended CAN has a message ID of 29 bits, therefore, we can have 2<sup>29</sup> or 536(ish) million identifiers from 0 to 536870911 [[3](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/can-protocol_warren-pagsuguiron.md#links)].
   
      Pretty crazy huh? And as programmers we can even design how we want to use these messages. Do we potentially want 536 million different nodes? Do we want to have 536 million different types of messages we can send? The skies the limit or really 2<sup>29</sup>, but you get what I mean.
   </p>
2. The actual message
   <p>
      Regardless of whether you choose standard or extended, the protocol still give us 8 bytes to send our message in.
      
      And again, as programmers we have the ability to design how we want to encode our data:
      <ol>
         <li>we can use one-hot encoding where only one of the 64 bits (8 bytes * 8 bits/byte) are set to a high</li>
         <li>we can use the whole range of the 64 bits with either binary or hexadecimal</li>
         <li>we can even send strings as longs as we bound it to 8 characters since a character will take up 1 byte each</li>
      </ol>
   </p>
3. What speed we want to send things through the bus
    <p>
        Before using a the CAN bus we must first initialize and set all nodes to read and write data at a certain speed. Remember that we are bounded by 1 Megabit per second, but something else that we should consider is the length of the transmission cable we are going to use. The higher the data rate, the shorter we can send data.

        A good rule of thumb to follow is that 1Mb/s can reach 40 meters while 125kb/s can reach 500 meters.
    </p>

*Ethernet and CAN - For Thoroughness*

As an aside, I believe its important to compare similar technologies to get a better sense when one is advantageous over the other in context.

Both ethernet and CAN are packetized systems with bidirectional sending of information.

Where they differ are in the speeds in which you can send data. Ethernet is good for mid-bandwidth (12.5 to 112.5 MB/s) applications, meaning it can transport over a 100 times faster [[4](#links)]. However, Ethernet nodes cost per node is higher than CAN - CAN is the effective cheaper option when it comes to applications that don't need a lot of bandwidth.

## A Simple Walkthrough: CAN we make a :video_game:

Have you ever imagined what its like to be a cowboy at a stand-off? Well, no need to keep imagining because we're going to use CAN to simulate one!

Parts we are going to need:
- 1 breadboard
- 2 buttons or dip-switches
- 2 4.7 kOhm resistors
- 2 USB-C cables
- 2 Feather M4 CAN microcontrollers [[8](#links)]
- 10 jumper wires

Configuration of board:

![IMG_0826](https://user-images.githubusercontent.com/66290894/227677846-bc25ed28-a070-4846-b713-f739c095c13e.jpeg)

Before we begin, we have to initialize our environment. Follow the steps in [this](https://learn.adafruit.com/adafruit-feather-m4-can-express/arduino-can-examples) and [this](https://github.com/adafruit/Adafruit_NeoPixel) link to properly set up your Arduino environment.

Some things to look out for:
- the positive side of the resistor is connect to 'RX' of the Feather board
- make sure the same terminal are connected on the board (CAN_H to CAN_H, CAN_L to CAN_L, etc.)
- we are using GPIO pins with max voltage at 3.3v - make sure to use the 3.3v pin from the Feather board

Player 1 code:
```
#include <CAN.h>
#include <Adafruit_NeoPixel.h>

const long HOST_ID = 0x000;
const long PLAYERS_ID = 0x001;
const long CAN_BPS = 250000;
const int MESSAGE = 1;
const int WAIT_TIME = 4;
const int GPIO_INPUT = 0;
bool play = false;
bool in = true;

Adafruit_NeoPixel strip(1, PIN_NEOPIXEL, NEO_GRB + NEO_KHZ800);

void setup() {
    Serial.begin(9600);

    strip.begin();
    strip.setBrightness(50);

    pinMode(GPIO_INPUT, INPUT); // set the correct pin as input

    if (!CAN.begin(CAN_BPS)) {
        Serial.println("Starting CAN failed");
        while (true);
    }

    delay(5000); // delay by 5 seconds so that other nodes are initialized
}

void loop() {
    if (play) {
        if (digitalRead(GPIO_INPUT) && in) { // send data to other nodes
            CAN.beginPacket(PLAYERS_ID);
            CAN.write(MESSAGE);
            CAN.endPacket();
            in = false;
        }

        int packetSize = CAN.parsePacket();
        if (packetSize) { // received a message
            if (CAN.packetId() == PLAYERS_ID) { // received a message from another player
                int payload = 0;
                while (CAN.available()) {
                    payload = CAN.read();
                }

                if (payload) { // another player unalived me
                    strip.setPixelColor(0, strip.Color(255, 0, 0)); // set LED to red
                    strip.show();
                    Serial.print("Winner - Player ");
                    Serial.println(payload);
                }

                play = false;
                in = true;
                delay(3000);

                strip.setPixelColor(0, strip.Color(0, 0, 0)); // turn off LED to continue game
                strip.show();

                CAN.beginPacket(HOST_ID); // send a reset to all players
                CAN.write(MESSAGE);
                CAN.endPacket();
            }
            if (CAN.packetId() == HOST_ID) { // another node asked for a reset
                int payload = 0;
                while (CAN.available()) {
                    payload = CAN.read();
                }
                strip.setPixelColor(0, strip.Color(0, 0, 0)); // set LED to off
                strip.show();
                play = false;
                in = true;
            }
        }
    }
    else { // player's are not available to play yet
        Serial.println("Get Ready!");
        for (int i = 0; i <= WAIT_TIME; i++) { // flash yellow sequence to alert players that game is about to begin
            if (i % 2)
                strip.setPixelColor(0, strip.Color(255, 255, 0)); // set LED to yellow for standby
            else
                strip.setPixelColor(0, strip.Color(0, 0, 0));

            strip.show();
            delay(1000);
        }

        // send begin to other nodes
        CAN.beginPacket(HOST_ID);
        CAN.write(MESSAGE);
        CAN.endPacket();

        play = true;
        Serial.println("Go!");
        strip.setPixelColor(0, strip.Color(0, 255, 0)); // set LED to green to alert players game has started
        strip.show();
    }
}
```

This code has a sentinel 'play' value. If we are not currently in play mode, player 1 initiates the game by flashing a yellow LED, then turns the LED to green, and send sends the go signal to other nodes in the network. In the 'play' block, the code checks for an input from the user and if it detects a press/switch, we send a CAN message to all other nodes. On the other hand, if another player sends us a message first, we are the ones that are shot and we switch the LED from green to red. We wait a few seconds, reset the LED, and send a reset signal to all other nodes.

Player 2 code:
```
#include <CAN.h>
#include <Adafruit_NeoPixel.h>

const long HOST_ID = 0x000;
const long PLAYERS_ID = 0x001;
const long CAN_BPS = 250000;
const int MESSAGE = 2;
const int WAIT_TIME = 3;
const int GPIO_INPUT = 0;
bool play = false;
bool in = true;

Adafruit_NeoPixel strip(1, PIN_NEOPIXEL, NEO_GRB + NEO_KHZ800);

void setup() {
    Serial.begin(9600);

    strip.begin();
    strip.setBrightness(50);

    pinMode(GPIO_INPUT, INPUT);

    if (!CAN.begin(CAN_BPS)) {
        Serial.println("Starting CAN failed");
        while (true);
    }
}

void loop() {
    Serial.print("Play Mode: ");
    Serial.println(play);
    
    if (play) {
        if (digitalRead(GPIO_INPUT) && in) {
            CAN.beginPacket(PLAYERS_ID);
            CAN.write(MESSAGE);
            CAN.endPacket();
            in = false;
        }

        int packetSize = CAN.parsePacket();
        if (packetSize) {
            if (CAN.packetId() == PLAYERS_ID) {
                int payload = 0;
                while (CAN.available()) {
                    payload = CAN.read();
                }

                if (payload) {
                    strip.setPixelColor(0, strip.Color(255, 0, 0)); // set LED to red
                    strip.show();
                    Serial.print("Winner - Player ");
                    Serial.println(payload);
                }

                play = false;
                in = true;
                delay(3000);

                strip.setPixelColor(0, strip.Color(0, 0, 0));
                strip.show();
                
                CAN.beginPacket(HOST_ID);
                CAN.write(MESSAGE);
                CAN.endPacket();
            }
            if (CAN.packetId() == HOST_ID) {
                int payload = 0;
                while (CAN.available()) {
                    payload = CAN.read();
                }
                strip.setPixelColor(0, strip.Color(0, 0, 0)); // set LED to off
                strip.show();
                play = false;
                in = true;
            }
        }
    }
    else { // player's are not available to play yet
        int packetSize = CAN.parsePacket();
        Serial.println("Waiting for GO signal from host");
        if (packetSize && CAN.packetId() == HOST_ID) {
            Serial.println("Recived GO signal from host");
            int payload = 0;
            while (CAN.available()) {
                payload = CAN.read();
            }

            strip.setPixelColor(0, strip.Color(0, 255, 0)); // set LED to green
            strip.show();
            play = true;
        }
    }
}
```

The code for both nodes is essentially the same. The only difference is that player 1 is the node that initiates the game, hence the difference in code in the last 'else' statements.

Known bugs:
- sometimes the CAN bus may not send the reset signal, when that happens you should press the RESET button of the culprit FEATHER board - the one that remains lit up
- plug in player 2 before powering player 1

Photos of the game working:
![IMG_0828](https://user-images.githubusercontent.com/66290894/227689731-0ef693cc-6d40-4ed6-9ac5-b7dc0e583328.jpeg)
*Player 1 node blinking yellow telling all players to get ready*

![IMG_0829](https://user-images.githubusercontent.com/66290894/227689760-25baf8a7-2b3e-4ced-bf2e-58e536255fc5.jpeg)
*All nodes are lit green to tell players that they should make a move*

![IMG_0830](https://user-images.githubusercontent.com/66290894/227689785-66c53cc6-bcc7-4ddd-9808-5d818d543134.jpeg)
*Player 1 unalived player 2*

## Sealing this CAN Post

Controller Area Network is an easy and cheap solution to any type of application that needs linked communication. In this post, I have given a brief overview of what CAN is, it's components, and how we can use it.

It is a technology that is used in many of the things we interact with and now you know how to use it!

## Links

1. [Wikipedia](https://en.m.wikipedia.org/wiki/CAN_bus)
2. [CopperHillTech](https://copperhilltech.com/a-brief-introduction-to-controller-area-network/)
3. [TexasInstruments-1](https://www.ti.com/lit/an/sloa101b/sloa101b.pdf?ts=1675960976305&ref_url=https%253A%252F%252Fwww.google.com%252F)
4. [TexasInstruments-2](https://www.ti.com/lit/an/slyt560/slyt560.pdf?ts=1676009390287&ref_url=https%253A%252F%252Fwww.google.com%252F#:~:text=Still%2C%20Ethernet%20can%20transport%20data,provid%2D%20ing%20much%20more%20bandwidth)
5. [Adafruit](https://learn.adafruit.com/adafruit-feather-m4-can-express)
6. [SterlingMedicalDevices](https://sterlingmedicaldevices.com/our-work/medical-device-projects/can-protocols/)
7. [FDA](https://www.fda.gov/medical-devices/consumers-medical-devices/learn-if-medical-device-has-been-cleared-fda-marketing)
8. [Adafruit](https://www.adafruit.com/product/4759)