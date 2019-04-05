## Hardware:<br>
Raspberry Pi 2 Model B V1.1<br>
OS: Raspbian GNU/Linux 9 (stretch)<br>
LoRa Modules: E32-868T30D

***

## Connection to Raspberry:<br>
Via Lan cable connecting PC and raspberry<br>
Static ip 192.168.137.2/24 w/ route 192.168.137.1 is set up<br>
Enabled are SSH and VNC connections<br>
Best setup on PC is to enable WiFi sharing and set static ip 192.168.137.1 on ethernet network card<br>

***

## Wiring(module one):<br>
**E32-868T30D** -------- **Raspberry GPIO**<br>
M0 ----------------------- GPIO21<br>
M1 ----------------------- GPIO20<br>
RXD ----------\\/---------- TXD<br>
TXD ----------/\\---------- RXD<br>
AUX ---------------------- GPIO24<br>
VCC ---------------------- VCC<br>
GND ---------------------- GND<br>

***

## Wiring(module two):<br>
**E32-868T30D** ----------- **USB Uart**<br>
M0 ----------------------- GND<br>
M1 ----------------------- GND<br>
RXD ----------\\/---------- TXD<br>
TXD ----------/\\---------- RXD<br>
AUX ---------------------- GND<br>
VCC ---------------------- VCC<br>
GND ---------------------- GND<br>

***

## Test code:<br>
https://gist.github.com/Sehirone/7c8b49da8318f5d71dc8a38579bb7b7a<br>
Minimal test code used to send some data from module connected to Raspberry