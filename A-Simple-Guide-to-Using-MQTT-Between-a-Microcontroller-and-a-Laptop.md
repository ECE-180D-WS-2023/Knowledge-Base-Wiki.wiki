## Introduction

A microcontroller is an integrated circuit designed to act as the brain of an embedded system. Currently, there are several types of microcontroller in the market, but the main focus of this article is a microcontroller called ESP32. The ESP32 is being extensively used by roboticists, students, and engineers in this era due to its ability to connect and exchange data with other sensors or software over the internet. This structure of connection is what is called the Internet of Things (IoT). This process is very important but intricate to develop, and this article covers a tutorial of the most basic form of IoT which is connecting a microcontroller to a laptop.

## Wired vs. Wireless Communication

So, how do you send data from a microcontroller to a laptop and vice versa?

Establishing a communication between these two can occur in two ways, wired and wirelessly. Most of the time, a wired connection in the form of USB (Universal Serial Bus) is used to send or receive data from one device to another. One good example is the common way of uploading a code from an electronic prototyping platform like Arduino. Wired connections are regularly supported by most devices. When a microcontroller is bought, one can instantly hook it up with a laptop using USB and begin controlling or getting data from it.

The downside is that one always needs a wire to do this. This is suitable if the proximity between the devices does not matter. However, when one decides to use an ESP32 microcontroller with a camera sensor to implement a color-detecting flying robot and wants to get the data real-time from the robot, a wired connection will not work. This is when wireless communication is used.

Wireless communications between devices are mostly done through the use of the Wi-Fi/internet. This is the main backbone of the Internet of Things and how embedded systems like smartphones or wearable devices can send data to another device of the same kind. In this type of communication, wires do not matter, making proximity of devices longer.

There are several ways to establish wireless communications, but this article will mainly focus on a simple messaging protocol called MQTT which stands for Message Queuing Telemetry Transport. MQTT is a standard messaging protocol of IoT (Internet of Things) devices (MQTT.org, 2022). The said protocol is utilized in machine-to-machine communication using a simple publish/subscribe communication pattern (Bernstein et al., 2021).

## Publish/Subscribe Communication Pattern of MQTT

<p align="center">
<img src="https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/jnmp/publish-subscribe.png" width="800">
</p>

