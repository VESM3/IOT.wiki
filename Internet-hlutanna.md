
**Internet hlutanna** (IoT) er samþætting tækja og hugbúnaðar tengda netinu, sem geta deilt og greint gögn og upplýsingar úr umhverfinu og miðlað þeim. IoT samskipti eru með mismunandi móti útfrá mismunandi þörfum ss. orkunotkun, fjarlægð, áreiðanleika, bandvídd og kostnaði.

IOT kerfi er samsett af þremur grunn hlutum:
1. Things; sensors, actuators osfrv.
1. Netkerfi og protocols.
1. Platforms, öpp og þjónustur.

Dæmi um IoT verkefni; [Instructables IOT](https://www.instructables.com/search/?q=iot&projects=all), [IoT Adafruit](https://learn.adafruit.com/category/internet-of-things-iot) og [Hackster.io](https://www.hackster.io/projects/tags/internet+of+things)



<!-- [myndbönd](https://www.digikey.com/en/resources/iot-resource-center/videos) -->

---

### IoT
The term 'Internet of Things' was coined by Kevin Ashton in 1999, to refer to connecting the Internet to the physical world via sensors. Since then, the term has been used to describe any device that interacts with the physical world around it, either by gathering data from sensors, or providing real-world interactions via actuators (devices that do something like turn on a switch or light an LED), generally connected to other devices or the Internet.

- **Sensors** gather information from the world, such as measuring speed, temperature or location.
- **Actuators** convert electrical signals into real-world interactions such as triggering a switch, turning on lights, making sounds, or sending control signals to other hardware, for example, to turn on a power socket.

IoT as a technology area is more than just devices - it includes cloud-based services that can process the sensor data, or send requests to actuators connected to IoT devices. It also includes devices that don't have or don't need Internet connectivity, often referred to as edge devices. These are devices that can process and respond to sensor data themselves, usually using AI models trained in the cloud.

IoT is a fast growing technology field. It is estimated that by the end of 2020, 30 billion IoT devices were deployed and connected to the Internet. Looking to the future, it is estimated that by 2025, IoT devices will be gathering almost 80 zettabytes of data or 80 trillion gigabytes. That's a lot of data!

> [What is IoT?](https://medium.com/@salmenzouari/what-is-internet-of-things-iot-absolute-beginners-5e1cd2817d4c) <br>
 All the Internet of Things; [Transports](https://learn.adafruit.com/alltheiot-transports), [Protocols](https://learn.adafruit.com/alltheiot-protocols), [Services](https://learn.adafruit.com/all-the-internet-of-things-episode-three-services)

---

### Telemetry

Data gathered from sensors and sent to the cloud is called telemetry. 
<br>

Telemetry is the automatic recording and transmission of data from remote or inaccessible sources to an IT system in a different location for monitoring and analysis. Telemetry data may be relayed using radio, infrared, ultrasonic, GSM, satellite or cable, depending on the application (telemetry is not only used in software development, but also in meteorology, intelligence, medicine, and other fields). [What Is Telemetry? How Telemetry Works](https://stackify.com/telemetry-tutorial/)

- Stuttar vegalengdir: WiFi, Bluetooth, Radio, mesh networks, Ethernet.
- Langar vegalengdir: Cellular, LPWAN (LoRa), Satellite.

> [Types of IoT connectivity](https://www.digiteum.com/internet-of-things-connectivity-technologies). 

---

### M2M
Machine to machine [(M2M)](https://en.wikipedia.org/wiki/Machine_to_machine) is direct communication between devices using any communications channel, including wired and wireless. M2M derives from telemetry technology and generally refers to data exchange between various devices (usually) through the Internet without human participation. See also [IoT vs M2M](https://www.avsystem.com/blog/iot-and-m2m-what-is-the-difference/)

---

### IoT devices and MQTT

From gathering measurements (data) from the sensors connected to the device to the cloud (telemetry), to sending messages to control the **actuators**. IoT devices typically connect to a single **cloud IoT service** using a standard communication protocol, and that service is connected to the rest of your IoT application, from AI services to make smart decisions around your data, to web apps for control or reporting. 

MQTT is a communication protocols IoT devices can use to connect to the cloud, and the types of data they might send or receive. It is the most popular communication protocol for IoT devices. Others protocols include HTTP/HTTPS.

- [IoT Protocols (HTTP REST, MQTT)](https://learn.adafruit.com/alltheiot-protocols)
- [MQTT vs HTTP](https://medium.com/mqtt-buddy/mqtt-vs-http-which-one-is-the-best-for-iot-c868169b3105)

---