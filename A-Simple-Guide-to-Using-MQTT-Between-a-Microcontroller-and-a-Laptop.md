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

In the above diagram, three components can be seen: publisher, subject, and subscriber. Using these three components, the flow of MQTT is described as follows:

1. Publishers create their own unique and specific subjects, also known as topics. These subjects will serve as the label for their data.
2. Publishers then send their data labeled with a subject/topic into an MQTT broker which is an intermediary between a publisher and a subscriber.
3. The MQTT broker sends the data to the specific subscriber that is subscribed to the subject/topic created by the publisher.
Subscriber receives data from publisher.

This is a high-level description of how MQTT works. The major component of MQTT is the broker which allows the publisher and subscriber to communicate to each other. The MQTT broker takes the messages published by the publisher, filters these messages according to their subjects/topics, and then proceeds to send them to the subscribers (Chaurasia, 2020).

## Tutorial

In this tutorial, we will enable an ESP32 microcontroller to send data to a laptop using MQTT. The data that will be sent for this tutorial is a simple integer, but these data can easily be replaced by sensor or telemetry values.

There are two MQTT broker that can be used in these tutorial. They are both open-source – [test.mosquitto.org](https://test.mosquitto.org/) or [mqtt.eclipseprojects.io](http://mqtt.eclipseprojects.io/).

At the end of this tutorial, one will be able to establish an MQTT connection between an ESP32 microcontroller and a Laptop.

## Materials Needed (Hardware and Software)

1. Laptop
2. ESP32 Microcontroller
3. Python3 Installed in your Laptop
4. Arduino IDE
5. WiFi with known SSID and Password (not 5G)
6. Directory in your Laptop where you want to store the contents of this tutorial call it MQTT_Basic

## Setting up the Laptop

1. Install and download [Miniconda](https://conda.io/miniconda.html) in accordance with your Operating System.
2. Create an environment in your Laptop and install the MQTT library for Python. This can be done by executing the following commands **(macOS)**:
```
$ cd [path to MQTT_Basic directory]
$ conda update conda
$ conda create -n yourenvname python
$ conda activate yourenvname
$ pip install paho-mqtt
$ conda deactivate
```

## Setting up the Arduino IDE

1. Add ESP32 boards in your Arduino. Follow this [tutorial](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/).
2. Install the PubSubClient by Nick O’Leary

## Understanding the Code

The MQTT code tutorial will be divided into two sections, the ESP32 side and the laptop side. In this tutorial, the ESP32 will be the publisher and the laptop will be the subscriber. Below are the instructions and explanations of some important code snippets.

Link to full code:
ESP32 as the publisher code
Laptop as the subscriber Code
