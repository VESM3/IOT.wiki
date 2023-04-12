### Message Queueing Telemetry Transport (MQTT)


MQTT is a Client-Server publish/subscribe messaging transport protocol. It is light weight, open, simple, and designed so as to be easy to implement. These characteristics make it ideal for use in many situations, including constrained environments such as for communication in Machine to Machine (M2M) and Internet of Things (IoT) contexts where a small code footprint is required and/or network bandwidth is at a premium, [MQTT.org](https://mqtt.org/).

- The standard for IoT messaging and M2M.
- small code footprint an minimal network bandwith
- MQTT allows for messaging between device to cloud and cloud to device
- MQTT communicates over TCP/IP, different port than HTTP
- MQTT connections can be public or encrypted and secured using usernames and passwords, or certificates.
- MQTT has a single broker and multiple clients.
- All clients connect to the broker, and the broker routes messages to the relevant clients.
- Messages are routed using named topics (rather than being sent directly to an individual client).
- A client can publish to a topic.
- Any clients that subscribe to that topic will receive the message.


> [MQTT Essentials](https://www.youtube.com/playlist?list=PLRkdoPznE1EMXLW6XoYLGd4uUaB6wB0wd).

---

#### Components in a MQTT Communication System
In the MQTT communication system contains 3 components with specific roles and objectives:

1. **Publisher** who generate and send data to the MQTT broker. In case of a smart home the publisher could be a weather station which sends temperature and humidity every 5 minutes to the broker.
1. **Broker** which is like a server to collect the messages from all publishers, save the data and distribute the data messages to the right subscribers.
1. **Subscriber** is a component which subscribes to a certain kind of messages coming from publishers. A subscriber in the smart home use case could be a monitor or panel which shows the different temperatures and/or humidity of the home and outside.

#### Topics
- Topics can have a hierarchy
- clients can subscribe to different levels of the hierarchy using wildcards
    - `/telemetry/temperature`
    - `/telemetry/humidity`
    - `/telemetry/*` 
- your cloud app (server code) subscribe to the `/telemetry/*` topic to receive both the temperature and humidity telemetry messages.

#### Messages
- Messages can be sent with a quality of service (QoS), 
    - At most once - the message is sent only once (fire and forget).
    - At least once - until acknowledgement is received (multiple times).
    - Exactly once - to ensure only one copy of the message is received (assured delivery).
- MQTT supports a keep alive function that checks if the connection is still alive during long gaps between messages.

#### Commands
- Commands are messages sent by the cloud (server code) to a device, instructing it to do something. 
- Most of the time this involves giving some kind of output via an actuator.
- but it can be an instruction for the device itself, such as to reboot, or gather extra telemetry and return it as a response to the command.
-  If you wanted to send a command to a specific device, you could use multiple topics, named with a unique device id, such as /commands/device1, /commands/device2. That way a device can listen on messages just meant for that one device.


#### on_message handler  
- If you write code that listens to multiple topics, you can get the topic that the message was sent to from the message object passed to the handler function.

---

#### MQTT Tutorials

- [The Easy-to-understand Guide to MQTT Protocol](https://www.emqx.com/en/mqtt)
- [How to Use The Paho MQTT Python Client for Beginners](http://www.steves-internet-guide.com/into-mqtt-python-client/)
- [IoT for beginners: MQTT](https://github.com/microsoft/IoT-For-Beginners/blob/main/1-getting-started/lessons/4-connect-internet/README.md#introduction) 
- [Send data from ESP8266 or ESP32 to Raspberry Pi via MQTT](https://diyi0t.com/microcontroller-to-raspberry-pi-wifi-mqtt-communication/)