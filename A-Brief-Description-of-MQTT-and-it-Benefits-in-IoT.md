**Introduction**

***


IoT(Internet of Things) technology has grown significantly in the past few years with new devices entering the market with lots of different applications. The percentage of businesses using IoT devices increased from 13% to 25% between 2014 and 2019[1].  According to Fortune Business Insights, by 2029 the IoT market will grow to $2,465.26 billion, an increase of $1,986.9 billion from 2022.[2] Across a wide array of industries multitudes of devices such as sensors, smartphones, and more are connected communicating data back and forth. Often in IoT, devices like sensors are in small form factors or in remote locations where both battery power and computational power are limited. Therefore within this technology, there is a need for a protocol to communicate between devices that satisfy all the unique requirements of IoT communication. The MQTT protocol is one such protocol that meets the specifications while being easy to use.


**A Brief Communications Model Background**

***

A communications protocol is a set of rules that devices follow during the communication of data and governs things like syntax, formatting, error correction, and more. Protocols are typically established and agreed upon before communication, and for communication between entities, there are multiple different types of protocols used existing at different layers. 

![Communcations across a Network and between Layers. Source: https://networkhope.in/the-internet-protocol-suite-tcp-ip/](https://networkhope.in/wp-content/uploads/2020/07/TCP-IP-1.jpg)
**Source:https://networkhope.in/wp-content/uploads/2020/07/TCP-IP-1.jpg**

There are different models to abstract communication across a network, but for the sake of IoT and MQTT, it can be viewed from the TCP(Transmission Control Protocol)/IP model in which there are 4 Layers in the order of the Application, Transport, Internet, and Network Access/Physical layers. Each layer sends requests for services in the form of control information and messages to be sent to the layer below it. The Network Access(Link)/Physical Layers deal with the physical hardware involved with transmitting data, a series of binary bits called packets, across a single connection. This often involves some form of modulation, where depending on the scheme a certain series of bits is converted into an electromagnetic signal to be sent across a medium. The physical layer only knows the next router along that path to the desired receiving computer. During communications across the network, there are a series of routers between end destinations. These typically only contain this layer and the one above it to shuffle messages along.

The Internet Layer typically is responsible for routing the packets along the best path in the Network to get to the desired destination. It's the only layer that has an understanding of the large-scale structure of the routers in a network and how to best navigate it. The Transport layer controls and negotiates things such as reliability, error correction/detection being the two entities communicating, as well as converting Application layer messages into potentially multiple packets to be sent. TCP is one such protocol at this level; specifically, it is a connection-oriented protocol, meaning that a connection between two end users is established prior to the communication of data. As opposed to the connectionless oriented UDP(User Datagram Protocol), TPC is generally more reliable as packets do not arrive out of order, making it suitable for the unreliable networks MQTT was designed for. 

The Application Layer is the highest and closest to the user and includes applications that connect the user to communication networks and sends a request for transmission to the Transport Layer. Each layer sends requests for services to the layer below it. For choosing protocols for IoT communications discussed in the article, it is a choice of which Application Layer Protocol to use with MQTT being one such option.


**What is MQTT?**

***

MQTT is a protocol developed in 1999 by Andy Stanford-Clark and Arlen Nipper to connect sensors on oil pipelines with satellites. They had to develop a protocol that could be used be used communicate between multiple devices over unreliable satellites on limited bandwidth. It was designed to be open source, easy to implement, and lightweight on networks. As IoT grew, the original design specifications of MQTT and the principles it was built on meant it became a suitable option for IoT communications, and eventually, it became an OASIS standard. Note that MQTT, while it used to be an acronym for Message Queuing Telemetry Transport, was changed to simply being called MQTT with no meaning.

![](https://c.a.segger.com/fileadmin/images/products/MQTT/mqtt-PubSub-diagram.svg)
**Source:https://www.segger.com/products/security-iot/emmqtt/**

MQTT is based on a client-server publish/subscribe model in which there are two types of entities, a broker and clients. Under this architecture, clients, which can be any device such as a sensor or computer, connect to a broker using a TCP connection. The broker is a server that handles all messages from all the clients connected to it. Clients take two forms, a publisher and a subscriber. A publisher publishes messages to the broker under a given topic. Topics are labels for the given messages and they determine who receives the message. They are typically written in the form “section1/section1.1/section 1.1.1”, where the backslashes provide some kind of detail as the structure of the network. A subscriber informs the broker which topics they are subscribed to and receives any messages published on that topic by the broker. A given can client device can both act as a publisher and a subscriber, allowing for two-way communication via the broker. 

With this paradigm, the broker handles sending the message to all the clients subscribed to the topic, and a publisher does not need to know the addresses of all the subscribers. Generally, the broker does not hold onto messages, though there are situations in which it can, and communication with clients is only done when there are new messages to be sent with a given topic. When clients connect to a broker they can choose to have a session be persistent, meaning that any messages sent to a topic that a client is subscribed to while they are offline can be received once they reconnect, depending on the quality of service(QoS) chosen by the subscriber. 

MQTT has three levels of service: level 0 or at most once, level 1, or at least once, and level 2 which is exactly once.  These can simply be specified by one addition integer argument to a publish call. Under at most once, the publisher guarantees to only attempt to send a message to the broker once, regardless of whether or not the message was received.  With at least once, it is guaranteed that a message sent by a publisher is received by the broker. If the publisher does not receive an acknowledgment, the message will be repeatedly sent until the broker sends one. 

The first two QoS also apply to messages between brokers and subscribers.  For example, under at least once QoS, the broker will continue to send the message until it receives an acknowledgment from the subscriber. The QoS for messages between brokers and subscribers is determined by the client during the connection. This choice in QoS supersedes any QoS determined by the publisher. This means that a message could have been sent to the broker with a QoS of 1, but only with a QoS of 0 between the broker and the subscriber. Finally, under exactly once, messages sent by the publisher are guaranteed to be received by the subscriber only once. Note that as the QoS increases, the time between sending a message and sending another message increases. This is due to the overhead required for acknowledgment and repeated sending of messages. The various levels of service and the ease with which they can be set allow MQTT to work on less reliable networks.

There are two final key features in the MQTT protocol, and they have to do with the beginning and end of the communication. MQTT allows publishers to a topic to assign a retained message, which is a message that will get sent to all new subscribers regardless of how long ago the message was sent by the publisher. This supersedes the idea of a persistent session, as no matter whether the client has a persistent session or not, a retained message will be sent to them. The final feature is called last will and testament, and it has to do with sudden disconnections from the network. When a client disconnects unexpectedly from the next work, they can have a pre-designated message sent by the broker to all subscribers. This is ideal for use on unreliable networks, as subscriber clients can perform the necessary actions required if an unexpected disconnect occurs if they receive a last will and testament message.

**Why MQTT?**

***


MQTT is a standard for IoT communication because of the principles it was originally designed on and has many benefits. It is easy to implement and understand, and lightweight on networks. The code is light, meaning it is less stressful on IoT devices that lack computational power. Messages are only sent when a publisher publishes a message(ignoring specific cases to be described above), so there is no unnecessary communication between clients and brokers. Furthermore, the transport overhead, which is part of a message that is sent that is control information used by the broker and client to facilitate the communication, is only 2 bytes, meaning there are very few bytes wasted on overhead. This means the effective bandwidth is higher compared to a protocol with higher overhead. This is ideal for IoT as fewer messages and less overhead means less battery and computation power used. MQTT is also good for IoT systems because of the scalability of the protocol. New devices can be added to an existing network with ease, as long as they are subscribed to the right topics, and devices once again do not need to know the address of all other client devices. Bidirectional communication is easy as well with MQTT, as clients need only need to be subscribed to the correct corresponding topics to communicate with each other. Additionally, MQTT is open source with ready-made implementations in multitudes of languages. This along with publicly available brokers make setting up communication between different devices and applications quick. 

**Conclusion**

***

As the IoT market continues to grow, the need for low-computation, low-energy communications that can work across unreliable networks is only more prominent. MQTT fills this niche well, as its simple, scalable, and widely available implementations make product development easy. We learned the basics of MQTT, where it sits in the communications pipelines, and its key features that make it a prime choice for IoT protocols. Using this knowledge can help quicken the integration of IoT systems with a communication network in future projects. Potential areas of further research like the specifics of how brokers are set up and other topics involving security were not discussed but can be useful in utilizing MQTT for specific projects.




**References**

***
Word Count:1793

[1] https://www.mckinsey.com/industries/private-equity-and-principal-investors/our-insights/growing-opportunities-in-the-internet-of-things

[2]
https://www.fortunebusinessinsights.com/industry-reports/internet-of-things-iot-market-100307


https://www.airtel.in/blog/business/role-of-mqtt-protocol-in-iot-messaging/#:~:text=The%20MQTT%20protocol%20is%20thus,connections%20between%20devices%20are%20unreliable.

https://www.integrasources.com/blog/mqtt-protocol-iot-devices/

https://www.spiceworks.com/tech/iot/articles/what-is-mqtt/

https://mqtt.org/mqtt-specification/

https://developer.ibm.com/articles/iot-mqtt-why-good-for-iot/

https://ies.solutions/en/mqtt-a-standard-communication-protocol-for-the-internet-of-things/

https://www.concurrency.com/blog/june-2019/introduction-to-mqtt-protocol-for-iot-applications

https://cedalo.com/blog/http-vs-mqtt-for-iot/

https://www.process.com/resources/tcpip/library_tcpip3_chap6.html#:~:text=Transport%20layer%20%E2%80%94%20Provides%20the%20reliable,file%20access%2C%20and%20electronic%20mail

https://www.paessler.com/it-explained/mqtt#:~:text=MQTT%20was%20originally%20created%20by,their%20data%20to%20remote%20servers.

https://blog.paessler.com/a-brief-history-of-mqtt

https://www.hivemq.com/blog/mqtt-essentials-part-1-introducing-mqtt/

https://thenewstack.io/mqtt-protocol-iot/

https://nordicapis.com/the-difference-between-client-server-and-publisher-subscriber/#:~:text=Whereas%20the%20client%2Dserver%20relationship,upon%20a%20set%20of%20circumstances.
https://www.u-blox.com/en/blogs/insights/mqtt-beginners-guide

https://www.networxsecurity.org/members-area/glossary/c/communications-protocol.html

https://developer.ibm.com/articles/iot-lp101-connectivity-network-protocols/

https://www.avg.com/en/signal/what-is-tcp-ip#

https://www.geeksforgeeks.org/tcp-ip-model/

https://www.inductiveautomation.com/resources/podcast/the-coinventor-of-mqtt-andy-stanfordclark-from-ibm

https://cedalo.com/blog/understanding-mqtt-qos/

https://assetwolf.com/learn/mqtt-qos-understanding-quality-of-service

https://www.segger.com/products/security-iot/emmqtt/

