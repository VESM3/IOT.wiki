### Message Queueing Telemetry Transport (MQTT)

- The standard for IoT messaging and M2M.
- small code footprint an minimal network bandwith
- MQTT allows for messaging between device to cloud and cloud to device
- MQTT uses TCP/IP protocol

**MQTT** is a Client-Server publish/subscribe messaging transport protocol. It is light weight, open, simple, and designed so as to be easy to implement. These characteristics make it ideal for use in many situations, including constrained environments such as for communication in Machine to Machine (M2M) and Internet of Things (IoT) contexts where a small code footprint is required and/or network bandwidth is at a premium. 

- [MQTT.org](https://mqtt.org/)
- [MQTT Essentials](https://www.youtube.com/playlist?list=PLRkdoPznE1EMXLW6XoYLGd4uUaB6wB0wd) (myndbönd)
- [IoT Protocols (HTTP REST, MQTT)](https://learn.adafruit.com/alltheiot-protocols)
- [MQTT vs HTTP](https://medium.com/mqtt-buddy/mqtt-vs-http-which-one-is-the-best-for-iot-c868169b3105)

---

### IoT devices and MQTT

From gathering measurements (data) from the sensors connected to the device to the cloud (telemetry), to sending messages to control the **actuators**. IoT devices typically connect to a single **cloud IoT service** using a standard communication protocol, and that service is connected to the rest of your IoT application, from AI services to make smart decisions around your data, to web apps for control or reporting. 

MQTT is a communication protocols IoT devices can use to connect to the cloud, and the types of data they might send or receive. It is the most popular communication protocol for IoT devices. Others protocols include HTTP/HTTPS.


---

### MQTT Tutorials

- [The Easy-to-understand Guide to MQTT Protocol](https://www.emqx.com/en/mqtt)
- [How to Use The Paho MQTT Python Client for Beginners](http://www.steves-internet-guide.com/into-mqtt-python-client/)
- [IoT for beginners: MQTT](https://github.com/microsoft/IoT-For-Beginners/blob/main/1-getting-started/lessons/4-connect-internet/README.md#introduction) 
- [Send data from ESP8266 or ESP32 to Raspberry Pi via MQTT](https://diyi0t.com/microcontroller-to-raspberry-pi-wifi-mqtt-communication/)

---

### Nánar um MQTT

- MQTT has a single broker and multiple clients.
- MQTT communicates over TCP/IP, different port than HTTP
- MQTT connections can be public or encrypted and secured using usernames and passwords, or certificates.
- All clients connect to the broker, and the broker routes messages to the relevant clients.
- Messages are routed using named topics (rather than being sent directly to an individual client).
- A client can publish to a topic.
- Any clients that subscribe to that topic will receive the message.

---

#### Ferlið
1. Að tengjast Broker 
2. Telemetry: Hlutur sendir gildi með JSON sniðmáti til MQTT broker (Publish telemetry).
3. Server code / app: 
     - code you will deploy to a cloud service as part of a larger IoT application
     - hlustar eftir topic á MQTT Broker. (Subscribe to all or some telemetry)
     - getur notað þessi telemetry gögn og tekið frekari ákvarðanir (process data).
     - sendir skilaboð eða skipun á actuators (Publish commands).
4. Actuator: Hlutur Tekur við skilaboðum oftast skipunum (Subscribe to commands).

---

#### Topics
- Topics can have a hierarchy
- clients can subscribe to different levels of the hierarchy using wildcards
    - `/telemetry/temperature`
    - `/telemetry/humidity`
    - `/telemetry/*` 
- your cloud app (server code) subscribe to the `/telemetry/*` topic to receive both the temperature and humidity telemetry messages.

---

#### Messages
- Messages can be sent with a quality of service (QoS), 
    - At most once - the message is sent only once (fire and forget).
    - At least once - until acknowledgement is received (multiple times).
    - Exactly once - to ensure only one copy of the message is received (assured delivery).
- MQTT supports a keep alive function that checks if the connection is still alive during long gaps between messages.

---

#### Commands
- Commands are messages sent by the cloud to a device, instructing it to do something. 
- Most of the time this involves giving some kind of output via an actuator.
- but it can be an instruction for the device itself, such as to reboot, or gather extra telemetry and return it as a response to the command.
-  If you wanted to send a command to a specific device, you could use multiple topics, named with a unique device id, such as /commands/device1, /commands/device2. That way a device can listen on messages just meant for that one device.

---

#### on_message handler  
- If you write code that listens to multiple topics, you can get the topic that the message was sent to from the message object passed to the handler function.

---