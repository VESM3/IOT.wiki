## Message Queueing Telemetry Transport(MQTT)

- The standard for IoT messaging and M2M.
- small code footprint an minimal network bandwith
- extremely lightweight publish/subscribe messaging transport
- MQTT allows for messaging between device to cloud and cloud to device
- MQTT uses TCP/IP protocol

**MQTT** is a Client Server publish/subscribe messaging transport protocol. It is light weight, open, simple, and designed so as to be easy to implement. These characteristics make it ideal for use in many situations, including constrained environments such as for communication in Machine to Machine (M2M) and Internet of Things (IoT) contexts where a small code footprint is required and/or network bandwidth is at a premium. 


- [MQTT](https://mqtt.org/)
- [IoT for beginners: MQTT](https://github.com/microsoft/IoT-For-Beginners/blob/main/1-getting-started/lessons/4-connect-internet/README.md#communication-protocols)
- [How to Use The Paho MQTT Python Client for Beginners](http://www.steves-internet-guide.com/into-mqtt-python-client/)
- [MOSQUITTO MQTT test server/broker](https://test.mosquitto.org/) 

---

### IoT devices and MQTT
From gathering measurements from the sensors connected to the device, to sending messages to control the actuators. IoT devices typically connect to a single cloud IoT service using a standard communication protocol, and that service is connected to the rest of your IoT application, from AI services to make smart decisions around your data, to web apps for control or reporting. 

MQTT is a communication protocols IoT devices can use to connect to the cloud, and the types of data they might send or receive. It is the most popular communication protocol for IoT devices. Others protocols include AMQP and HTTP/HTTPS.