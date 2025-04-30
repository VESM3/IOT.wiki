### RFID
[RFID](https://en.wikipedia.org/wiki/Radio-frequency_identification) stands for Radio Frequency Identification. RFID technology employs 2-way radio transmitter-receivers to identify and track tags associated with objects. It is a power-efficient technology that implies using RFID tags and a system of readers that enable communication. There’s a great range of RFID tags in form, size and application. Hér eru dæmi um nokkra [NFC/RFID](https://www.adafruit.com/category/55) íhluti. Sjá [(myndband)](https://learn.adafruit.com/collins-lab-rfid) og vefgrein [What is RFID? How It Works?](https://lastminuteengineers.com/how-rfid-works-rc522-arduino-tutorial/).

- **Active** RFID tags has its own battery and can continuously send small portions of data to a reader
- **Passive** RFID tags activate only when a reader pings them. 


Dæmi um [RFID verkefni](https://www.instructables.com/search/?q=rfid&projects=all) 


#### RC522 RFID og ESP32-S3

Lestu þér til um [RC522 RFID](https://lastminuteengineers.com/how-rfid-works-rc522-arduino-tutorial/). 

1. Tengdu svo RC522 RFID við ESP32-S3 á brauðbretti samkvæmt þessari [mynd](https://raw.githubusercontent.com/VESM3/IOT/main/Myndir/verkefni_1_3_rfid_tenging.png): 
1. Settu svo inn eftirfarandi kóða (þú finnur mfrc522 klasasafnið [hér](https://github.com/cefn/micropython-mfrc522/blob/master/mfrc522.py)):
     ```python
     from mfrc522 import MFRC522
     from machine import Pin, SoftSPI

     sck = Pin(3) 
     mosi = Pin(7)
     miso = Pin(5) # algeng önnur nöfn: SCL og TX
     rst = 4
     nss = 9 # algeng önnur nöfn: SS, SDA, CS og RX

     # Búa til og virkja SPI tenginguna
     spi = SoftSPI(baudrate=100000, polarity=0, phase=0, sck=sck, mosi=mosi, miso=miso)
     spi.init()

     # Búa til tilvik af RFID lesarann og tengjast honum með SPI
     rfid_lesari = MFRC522(spi=spi, gpioRst=rst, gpioCs=nss)

     print("Skannaðu kort!")

     while True:
          (stada, korta_tegund) = rfid_lesari.request(rfid_lesari.REQIDL)
          if stada == rfid_lesari.OK: # ef eitthvað er til að lesa
               (stada, kortastrengur) = rfid_lesari.anticoll()
               if stada == rfid_lesari.OK:
                    # kortanúmerið er í bytearray og því gott að 
                    # breyta því í heiltölu áður en unnið er með það
                    kortanumer = int.from_bytes(kortastrengur, "big")
                    print(kortanumer)
     ```

> Kynntu þér SPI samskipti með því að lesa þessa [grein](https://www.circuitbasics.com/basics-of-the-spi-communication-protocol) og/eða horfa á þetta [myndband](https://www.youtube.com/watch?v=ldRkXTBw9_o) og 
---

### NFC

[NFC](https://en.wikipedia.org/wiki/Near-field_communication) (Near Field Communications) is a way for two devices very close to each other to communicate. Sort of like a very short range bluetooth that doesn't require authentication. It is an extension of RFID, so anything you can do with RFID you can do with NFC. Because it can read and write tags, you can always just use this for RFID-tag projects. Sjá nánar um NFC og RFID í [Connectivity of the Internet of Things](https://learn.sparkfun.com/tutorials/connectivity-of-the-internet-of-things/rfid-and-nfc) vefgrein.

NFC has two types of devices (one thing to note is that, in NFC, the device can act as a tag or a reader):

- **Initiator:** The device that initiates the communication is labeled as the initiator. It actively generates an RF field that can power the passive target.
- **Target:** This is the device that receives the information from the initiator. The target can either be passive (in the case of simple NFC tags) or active for peer to peer communication, such as in smartphones.


Dæmi um [NFC verkefni](https://www.instructables.com/search/?q=nfc&projects=all)

