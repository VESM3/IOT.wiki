## General purpose input output (GPIO)
* [GPIO and the 40-pin Header](https://www.raspberrypi.com/documentation/computers/os.html#gpio-and-the-40-pin-header)
* [Gagnvirkt GPIO yfirlit](https://pinout.xyz/pinout/pin7_gpio4)
* [Pins – Complete Practical Guide](https://roboticsbackend.com/raspberry-pi-3-pins/#:~:text=All%20GPIOs%20work%20at%203.3V.&text=In%20this%20case%2C%20no%20problem,signals%2C%20everything%20should%20be%20alright.)

### Helstu upplýsingar

- Allir pinnar vinna á **3.3V** í samskiptum. 
- Broadcom númer (BCM) eru formleg heiti á GPIO pinnum, önnur nafnakerfi eru stundum einnig notuð t.d. BOARD. 
- 40 digital pinnar, geta verið stilltir sem input (sjálfgefið) eða output.
- Raspberry Pi hefur enga analog input pinna (hægt að nota ADC converter)
- GPIO pinnar hafa ýmist pull-ups viðnám 3V3 enabled eða hafa pull-downs í 0V enabled. 
- Allir pinnar hafa möguleika á að vera notaðir sem e. software PWM (pulse-width modulation), 
- Hardware PWM eru á GPIO12, GPIO13, GPIO18, GPIO19, en bara tveir í einu (samnýta portin)
- Interfaces möguleikar: I2C, SPI, Serial, PWM. 

![Pi4 GPIO Pinout](https://github.com/VESM3/IOT/blob/main/Myndir/GPIO-Pinout.png)

### Varúð!

-  Ekki tengja jörð (GND) beint í pinna með straum (3.3V/5V) og öfugt, þannig **skemmir þú Raspberry Pi**
-  Ekki tengja í íhlut sem þarf mikinn straum eins og mótor, pinninn skemmist við það.
-  HAT or external circuitry should always be installed **before** attempting to power anything through these pins (ground and 5V/3.3V)

---

### GPIO söfn

* [GPIO Zero](https://gpiozero.readthedocs.io/en/stable/)
* [RPi.GPIO](https://sourceforge.net/p/raspberry-gpio-python/wiki/Examples/)
   - [RPi.GPIO Default State](https://roboticsbackend.com/raspberry-pi-gpios-default-state/)

---


