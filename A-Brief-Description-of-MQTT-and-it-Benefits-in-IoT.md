# Introduction

**Word Count:2247**

IoT(Internet of Things) technology has grown significantly in the past few years
with new devices entering the market for many applications. The
percentage of businesses using IoT devices increased from 13% to 25% between
2014 and 2019 [1]. According to Fortune Business Insights, by 2029 the IoT
market will grow to $2,465.26 billion, an increase of $1,986.9 billion from
2022 [2]. Across a wide array of industries, multitudes of connected devices such as
sensors, smartphones, and more are sending data back and forth.
Often in IoT, devices like sensors are in small form factors or in remote
locations where battery and computational power are limited.
Therefore, a protocol must satisfy all of the requirements of IoT communication.
The MQTT protocol is one such protocol that meets the above specifications while being
easy to use.

# A Brief Communications Model Background

A communications protocol is a set of rules that devices follow during the
communication of data and governs things like syntax, formatting, error
correction, and more [ADD_CITATION]. Protocols are typically established and agreed upon before communication, and for communication between entities, there are multiple
different types of protocols used existing at different layers.

![Communcations across a Network and between Layers. Source: https://networkhope.in/the-internet-protocol-suite-tcp-ip/](https://networkhope.in/wp-content/uploads/2020/07/TCP-IP-1.jpg)
*Source: [networkhope.in](https://networkhope.in/wp-content/uploads/2020/07/tcp-ip-1.jpg)*

There are different models to abstract communication across a network, but for
the sake of MQTT, it can be viewed from the TCP(Transmission Control
Protocol)/IP model in which there are 4 Layers in the order of the Application,
Transport, Internet, and Network Access/Physical layers. Each layer sends
requests for services in the form of control information and messages to be sent
to the layer below it. The Network Access(Link)/Physical Layers deal with the
physical hardware involved with transmitting data, a series of binary bits
called packets, across a single connection. This often involves some form of
modulation, where depending on the scheme a certain series of bits is converted
into an electromagnetic signal to be sent across a medium. The physical layer
only knows the address of the next-hop router along that path to the desired
receiving computer. During communications across the network, there are a
series of routers between end destinations. These typically only contain this
layer and the one above it to shuffle messages along.

The Internet Layer typically is responsible for routing the packets along the
best path in the network to get to the desired destination. It's the only layer
that has an understanding of the large-scale structure of the routers in a
network and how to best navigate it. The Transport layer controls and negotiates
things such as reliability, error correction/detection being the two entities
communicating, as well as converting Application layer messages into potentially
multiple packets to be sent. TCP is one such protocol at this level;
specifically, it is a connection-oriented protocol, meaning that a connection
between two end users is established prior to the communication of data. As
opposed to the connectionless oriented UDP(User Datagram Protocol), TCP is
generally more reliable as packets do not arrive out of order, making it
suitable for the unreliable networks MQTT was designed for.

The Application Layer is the highest and closest to the user and includes
applications that connect the user to communication networks and sends a request
for transmission to the Transport Layer. Each layer sends requests for services
to the layer below it. For choosing protocols for IoT communications discussed
in the article, it is a choice of which Application Layer Protocol to use with
MQTT being one such option.

# What is MQTT?

MQTT is a protocol developed in 1999 by Andy Stanford-Clark and Arlen Nipper to
connect sensors on oil pipelines with satellites. They set out to design a protocol
that could be used be used communicate between multiple devices over unreliable
satellites on limited bandwidth. It was designed to be open source, easy to
implement, and lightweight on networks. As IoT grew, the original design
specifications of MQTT and the principles it was built on meant it became a
suitable option for IoT communications, and eventually, it became an OASIS
standard. Note that MQTT, while it used to be an acronym for Message Queuing
Telemetry Transport, was changed to simply being called MQTT with no meaning.

![MQTT Architecture Diagram](https://c.a.segger.com/fileadmin/images/products/MQTT/mqtt-PubSub-diagram.svg)
*Source: [segger.com](https://www.segger.com/products/security-iot/emmqtt/)*

MQTT is based on a client-server publish/subscribe model in which there are two
types of entities, a broker and clients. Under this architecture, clients, which
can be any device such as a sensor or computer, connect to a broker using a TCP
connection. The broker is a server that handles all messages from all the
clients connected to it. Clients take two forms, a publisher and a subscriber. A
publisher publishes messages to the broker under a given topic. Topics are
labels for the given messages and they determine who receives the message. They
are typically written in the form “section1/section1.1/section 1.1.1”, where the
slashes provide some kind of detail as the structure of the network. A
subscriber informs the broker which topics they are subscribed to and receives
any messages published on that topic by the broker. A given can client device
can both act as a publisher and a subscriber, allowing for two-way communication
via the broker.

With this paradigm, the broker handles sending the message to all the clients
subscribed to the topic, and a publisher does not need to know the addresses of
all the subscribers. Generally, the broker does not hold onto messages, though
there are situations in which it can, and communication with clients is only
done when there are new messages to be sent with a given topic. When clients
connect to a broker they can choose to have a session be persistent, meaning
that any messages sent to a topic that a client is subscribed to while they are
offline can be received once they reconnect, depending on the quality of
service(QoS) chosen by the subscriber.

MQTT has three levels of service: level 0: at most once, level 1: at least
once, and level 2: exactly once. These can simply be specified by one
addition integer argument to a publish call. At QoS level 0, the publisher
guarantees to only attempt to send a message to the broker once, regardless of
whether or not the message was received.  At QoS lebel 1, it is guaranteed
that a message sent by a publisher is received by the broker. If the publisher
does not receive an acknowledgment, the message will be repeatedly sent until
the broker sends one.

The first two QoSs also apply to messages between brokers and subscribers. For
example, under at least once QoS, the broker will continue to send the message
until it receives an acknowledgment from the subscriber. The QoS for messages
between brokers and subscribers is determined by the client during the
connection. This choice in QoS supersedes any QoS determined by the publisher.
This means that a message could have been sent to the broker with a QoS of 1,
but only with a QoS of 0 between the broker and the subscriber. Finally, under
exactly once, messages sent by the publisher are guaranteed to be received by
the subscriber only once. Note that as the QoS increases, the time between
sending a message and sending another message increases. This is due to the
overhead required for acknowledgment and repeated sending of messages. The
various levels of service and the ease with which they can be set allow MQTT to
work on less reliable networks.

There are two final key features in the MQTT protocol, and they have to do with
the beginning and end of the communication. MQTT allows publishers to a topic to
assign a retained message, which is a message that will get sent to all new
subscribers regardless of how long ago the message was sent by the publisher.
This supersedes the idea of a persistent session, as no matter whether the
client has a persistent session or not, a retained message will be sent to them.
The final feature is called last will and testament, and it has to do with
sudden disconnections from the network. When a client disconnects unexpectedly
from the next work, they can have a pre-designated message sent by the broker to
all subscribers. This is ideal for use on unreliable networks, as subscriber
clients can perform the necessary actions required if an unexpected disconnect
occurs if they receive a last will and testament message.

# Why MQTT?

MQTT is a standard for IoT communication because of the principles it was
originally designed on and has many benefits. It is lightweight, easy to implement, and
easy to understand. The code is light, meaning it is less stressful on IoT
devices that lack computational power. In fact, MQTT consumes on average 170
times less energy on 3G networks compared to HTTP. Messages are only sent when a
publisher publishes a message (ignoring specific cases to be described above),
so there is no unnecessary communication between clients and brokers.
Furthermore, the transport overhead, which is the part of the message that is
sent that is control information used by the broker and client to facilitate the
communication, is only 2 bytes. There are very few bytes spent on overhead. This
means the effective bandwidth is higher compared to a protocol with higher
overhead. This is ideal for IoT as fewer messages and less overhead means less
battery and computational power used. MQTT is also good for IoT systems because
of the scalability of the protocol. New devices can be added to an existing
network with ease, as long as they are subscribed to the right topics, and
devices once again do not need to know the address of all other client devices.
Bidirectional communication is easy as well with MQTT, as clients need only need
to be subscribed to the correct corresponding topics to communicate with each
other. Additionally, MQTT is open source with ready-made implementations in
multitudes of languages. This along with publicly available brokers make setting
up communication between different devices and applications quick.

Another great aspect of MQTT is the topic system. The hierarchacial structure of
topics allow publishers to publish to a very specfic 'topic branch' and
subscribers to subscribe to the higher level and still receive the messages from
the more specific sub-topics. For example, in the case of a smart home with
multiple lightbulbs, each light bulb can puplish to a topic
`mysmarthome/[ROOM]/lights/[NUMBER]` where `[ROOM]` and `[NUMBER]` are unique
for each light bulb. If the subsciber wants to know the status of all the lights
in, say, the living room, it would just have to subscribe to
`mysmarthome/living_room/lights/+` which will listen to all lights from the
living room. This heirarchical topic system helps ease the burden of the user of
the protocol since they do not need to subscribe to an aribitrary number of
topics without knowing if they exist or not. However, MQTT does support the use
of TSL/SSL for encrypting connections, but it does not protect the application
layer.

# Why Not MQTT?

Although MQTT is a powerful, lower power protocol, there are some tradeoffs that
have been taken to get the performance. For example, in order to implement the
QoS system, MQTT must have a higher latency than other protocols. In addition,
all data that a client publishes must first be sent to a broker server before a
subscriber can see it, adding to the latency. If one is looking to transmit data
with low latency, MQTT is not the correct choice. Another reason to not use MQTT
is that it requires a different way of thinking about communication from the
standard HTTP's request/response protocol. If there is an existing network in
place that uses a request/response protocol format instead of a
publisher/subscriber format, it may be worthwhile to evaluate other low power
IoT communication protocols like
[CoAP](https://en.wikipedia.org/wiki/Constrained_Application_Protocol). Finally,
a major issue with MQTT is that it is designed with privacy and security in
mind. There are ways to build security into and on top of MQTT, such as
performing client authentication and providing certificates, but this is rarely
done for most projects. In Addition, a MQTT message payload is not encrypted, so
it should never be used to transmit sensitive data unless it is certain the
device performs encryption before sending a sensitive payload. This, again, was
a deliberate tradeoff in the protocol because payload encryption would cause
more power draw. Furthermore, in the basic IoT security framework it was assumed
that most edge devices (acting as publishers) would not have sensitive data to
transmit. If there is a need for an edge device to send secret info, it should
be handled on a device by device basis.

# Conclusion

As the IoT market continues to grow, the need for low-computation,
low-energy communications that can work across unreliable networks is only more
prominent. MQTT fills this niche well, as its simple, scalable, and widely
available implementations make product development easy. We learned the basics of
MQTT, where it sits in the communications pipelines, and its key features that
make it a prime choice for IoT protocols. Futhermore, we learned the key pros and
cons of MQTT. Using this knowledge can help quicken the evaluation and
integration of IoT systems with a communication network in future projects.
Potential areas of further research like the specifics of how brokers are set
up, other IoT communication protocols, and in depth discussion on security were
not covered but can be useful initializing MQTT for specific projects.

# References

[1] https://www.mckinsey.com/industries/private-equity-and-principal-investors/our-insights/growing-opportunities-in-the-internet-of-things

[2]
[Fortune Business Insights](https://www.fortunebusinessinsights.com/industry-reports/internet-of-things-iot-market-100307)

[3]
[Airtel](https://www.airtel.in/blog/business/role-of-mqtt-protocol-in-iot-messaging/#:~:text=The%20MQTT%20protocol%20is%20thus,connections%20between%20devices%20are%20unreliable.)

[4] [Integra Sources](https://www.integrasources.com/blog/mqtt-protocol-iot-devices/)

[5] [Spiceworks](https://www.spiceworks.com/tech/iot/articles/what-is-mqtt/)

[6] [MQTT Specification](https://mqtt.org/mqtt-specification/)

[7] [IBM: IOT MQTT Why Good for IOT](https://developer.ibm.com/articles/iot-mqtt-why-good-for-iot/)

[8] [IES Solutions](https://ies.solutions/en/mqtt-a-standard-communication-protocol-for-the-internet-of-things/)

[9] https://www.concurrency.com/blog/june-2019/introduction-to-mqtt-protocol-for-iot-applications

[10] https://cedalo.com/blog/http-vs-mqtt-for-iot/

[11] https://www.process.com/resources/tcpip/library_tcpip3_chap6.html#:~:text=Transport%20layer%20%E2%80%94%20Provides%20the%20reliable,file%20access%2C%20and%20electronic%20mail

[12] https://www.paessler.com/it-explained/mqtt#:~:text=MQTT%20was%20originally%20created%20by,their%20data%20to%20remote%20servers.

[13] https://blog.paessler.com/a-brief-history-of-mqtt

[14] https://www.hivemq.com/blog/mqtt-essentials-part-1-introducing-mqtt/

[15] https://thenewstack.io/mqtt-protocol-iot/

[16] https://nordicapis.com/the-difference-between-client-server-and-publisher-subscriber/#:~:text=Whereas%20the%20client%2Dserver%20relationship,upon%20a%20set%20of%20circumstances.
https://www.u-blox.com/en/blogs/insights/mqtt-beginners-guide

[17] https://www.networxsecurity.org/members-area/glossary/c/communications-protocol.html

[18] https://developer.ibm.com/articles/iot-lp101-connectivity-network-protocols/

[19] https://www.avg.com/en/signal/what-is-tcp-ip#

[20] https://www.geeksforgeeks.org/tcp-ip-model/

[21] https://www.inductiveautomation.com/resources/podcast/the-coinventor-of-mqtt-andy-stanfordclark-from-ibm

[22] https://cedalo.com/blog/understanding-mqtt-qos/

[23] https://assetwolf.com/learn/mqtt-qos-understanding-quality-of-service

[24] https://www.segger.com/products/security-iot/emmqtt/
