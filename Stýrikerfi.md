
Raspberry Pi styður mismunadi útgáfur af Linux; Raspberry Pi OS (áður kallað Raspbian), OpenElec, Kodi, Ubuntu Mate, Fedora, Arch Linux sem og fleiri stýrikerfi.


### Uppsetning á Raspberry Pi OS

Mælt er með því að byrjendur notist við [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/), sem er auðveld leið til að setja upp Raspberry Pi OS og önnur stýrikerfi á SD kort fyrir Raspberry Pi. Leiðbeiningar, [uppsetning á stýrikerfi](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system)

### Raspberry Pi OS

- [how to use the Raspberry Pi OS](https://projects.raspberrypi.org/en/projects/raspberry-pi-using/0)
- [Raspberry Pi OS Documentation](https://www.raspberrypi.com/documentation/computers/os.html)
- [Stillingar á Pi OS (config)](https://www.raspberrypi.org/documentation/configuration/)


---

### Að tengjast Raspberry Pi

- [Þráðlaus tenging](https://www.raspberrypi.org/documentation/remote-access/)
- [How to SSH into a Raspberry Pi [Beginner’s Tip]](https://itsfoss.com/ssh-into-raspberry/)
- [Wifi Stilling heima og skóli](https://github.com/VESM3/H20/blob/master/wifi.md)
-  VNC client (algengt vandamál): [How to Fix Raspberry Pi's 'Cannot Currently Show the Desktop' Error](https://www.tomshardware.com/how-to/fix-cannot-currently-show-desktop-error-raspberry-pi)

---

### Að finna IP addressu á RPi
[How to Find IP Address in Linux Command Line](https://linuxhandbook.com/find-ip-address/). In most cases your Raspberry Pi will be assigned a local IP address which looks like 192.168.x.x or 10.x.x.x

- in terminal `ping raspberrypi.local` or `hostname -I`
- Í terminal `sudo arp -a`
- with nmap `sudo nmap -sn 192.168.1.0/24` or `sudo nmap -sn 10.11.44.0/22` 
- [Advanced IP scanner](https://www.advanced-ip-scanner.com/), 10.11.44.0/22 fyrir wifi Taekniskolinn.
- FRING (android app) 

---

### Linux skipanir 

* [Basic Linux Commands for Beginners](https://maker.pro/linux/tutorial/basic-linux-commands-for-beginners)
* [Using Linux](https://www.raspberrypi.com/documentation/computers/using_linux.html)

---

### Python og RPi söfn
- passaðu þig á á `pip` og `pip3` við viljum helst nota python3 þegar það er hægt (stundum eru söfn aðeins gerð fyrir `python2`)
- `pip list` til að sjá lista af söfnum


<!--
#### 2. SSH (terminal)
- If you don't need access to a graphical user interface (GUI)
- [SSH (Secure Shell)](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md)
- [Adafruit's Raspberry Pi Lesson 6. Using SSH](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-6-using-ssh)
- [Vefgrein: SSH: Remote control your Raspberry Pi](https://magpi.raspberrypi.org/articles/ssh-remote-control-raspberry-pi)
   
#### 3. VNC (desktop) 
-  Access to the full desktop of the Raspberry Pi, meaning you can use graphical programs from the connected computer.
-  [VNC (Virtual Network Computing)](https://www.raspberrypi.org/documentation/remote-access/vnc/README.md)
-  [Adafruit's Raspberry Pi Lesson 7. Remote Control with VNC](https://learn.adafruit.com/adafruit-raspberry-pi-lesson-7-remote-control-with-vnc)
     
#### 4. Headless uppsetning, öll skrefin (Wifi, SSH og VNC)
- [Connecting a Raspberry Pi to a Laptop Display](https://spin.atomicobject.com/2019/06/09/raspberry-pi-laptop-display/)
-->
