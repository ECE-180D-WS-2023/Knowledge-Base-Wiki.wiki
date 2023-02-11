**Introduction**

***


IoT(Internet of Things) technology has grown significantly in the past years with new devices entering the market with lots of different applications. Across a wide array of industries multitudes of devices such as sensors, smartphones, and more are connected communicating data back and forth. Often in IoT, devices like sensors are in small form factors or in remote locations where both battery power and computational power are limited. Therefore within this technology, there is a need for a protocol to communicate between devices that satisfy all the unique requirements of IoT communication. The MQTT protocol is one such protocol that meets the specifications while being easy to use.

**A Brief Communications Model Background**

***

In communications, a protocol is a set of rules that devices follow during the communication of data and governs things like syntax, formatting, error correction, and more. Protocols are typically established and agreed upon before communication, and for communication between entities, there are multiple different types of protocols used existing at different layers. There are different models to abstract communication across a network, but for the sake of IoT and MQTT, it can be viewed from the TCP(Transmission Control Protocol)/IP model in which there are 4 Layers in the order of the Application, Transport, Internet, and Network Access/Physical layers. Each layer sends requests for services in the form of control information and messages to be sent to the layer below it. The Network Access/Physical Layers deal with the physical hardware involved with transmitting data, a series of binary bits called packets, across a single connection. This often involves some form of modulation, where depending on the scheme a certain series of bits is converted into an electromagnetic signal to be sent across a medium. The Internet Layer typically is responsible for routing the packets along the best path in the Network to get to the desired destination. The Transport layer controls and negotiates things such as reliability, error correction/detection being the two entities communicating, as well as converting Application layer messages into potentially multiple packets to be sent. TCP is one such protocol at this level; specifically, it is a connection-oriented protocol, meaning that a connection between two end users is established prior to the communication of data. As opposed to the connectionless oriented UDP(User Datagram Protocol), TPC is generally more reliable as packets do not arrive out of order, making it suitable for the unreliable networks MQTT was designed for. The Application Layer is the highest and closest to the user and includes applications that connect the user to communication networks, and sends a request for transmission to the Transport Layer. Each layer sends requests for services to the layer below it. For choosing protocols for IoT communications discussed in the article, it is a choice of which Application Layer Protocol to use with MQTT being one such option.

**What is MQTT?**

***

MQTT is a protocol developed in 1999 by Andy Stanford-Clark and Arlen Nipper to connect sensors on oil pipelines with satellites. They had to develop a protocol that could be used be used communicate between multiple devices over unreliable satellites on limited bandwidth. It was designed to be open source, easy to implement, and lightweight on networks. As IoT grew, the original design specifications of MQTT and the principles it was built on meant it became a suitable option for IoT communications, and eventually, it became an OASIS standard. Note that MQTT, while it used to be an acronym for Message Queuing Telemetry Transport, was changed to simply being called MQTT with no meaning.
MQTT is based on a client-server publish/subscribe model in which there are two types of entities, a broker and clients. Under this architecture clients, which can be any device such as a sensor or computer, connect to a broker using a TCP connection. The broker is a server that handles all messages from all the clients connected to it. Clients take two forms, a publisher and a subscriber. A publisher publishes messages to the broker under a given topic. Topics are essentially a label for the given message and they determine who receives the message. They are typically written in the form “section1/section1.1/section 1.1.1”, where the backslashes provide some kind of detail as the structure of the network. A subscriber informs the broker which topics they are subscribed to and receives any messages published on that topic by the broker. A given can client device can both act as a publisher and a subscriber, allowing for two-way communication via the broker. Thus with this paradigm, the broker handles sending the message to all the clients subscribed to the topic, and a publisher does not need to know the addresses of all the subscribers. Generally, the broker does not hold onto messages, though there are situations to be discussed later which it can, and communication with clients is only done when there are new messages to be sent with a given topic. When clients connect to a broker they can choose to have a session be persistent, meaning that any messages sent to a topic that a client is subscribed to while they are offline can be received once they reconnect, depending on the quality of service chosen by the subscriber.

//Note that there are a lot more specifics of MQTT that I researched that I plan on including, I just did not have enough time to explain all the exact specifics involving QoS and other topics

**Why MQTT?**

***


As described before, MQTT is a standard for IoT communication because of the principles it was originally designed on and has many benefits. It is easy to implement and understand, and lightweight on networks. The code is light, meaning it is less stressful on IoT devices that lack computational power. Messages are only sent when a publisher publishes a message(ignoring specific cases to be described above), so there is no unnecessary communication between clients and brokers. Furthermore, the transport overhead, which is part of a message that is sent that is control information used by the broker and client to facilitate the communication, is only 2 bytes, meaning there are very few bytes wasted on overhead. This means the effective bandwidth is higher compared to a protocol with a higher overhead. This is ideal for IoT as fewer messages and less overhead means less battery and computation power used. MQTT is also good for IoT systems because of the scalability of the protocol. New devices can be added to an existing network with ease, as long as they are subscribed to the right topics, and devices once again do not need to know the address of all other client devices. Bidirectional communication is easy as well with MQTT, as clients need only need to be subscribed to the correct corresponding topics to communicate with each other. Additionally, MQTT is open source with ready-made implementation in multitudes of languages and publicly available brokers that make setting up communication between different devices and applications quickly. In conclusion, MQTT is an easy communication protocol that has many benefits for the unique situations of IoT.



**References**

***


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
