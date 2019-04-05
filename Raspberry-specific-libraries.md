## Serial Port:<br>
Used to write/read data to/from specified serial port<br>
http://wiringpi.com/reference/serial-library/<br>
usage:<br>
```C++
#include <wiringSerial.h>
```
```C++
// opening serial port, returns its file descriptor
if((serialDevice = serialOpen("/dev/ttyAMA0", 9600)) < 0) {
	printf("failed opening uart\n");
}
```
```C++
// sending data
serialPuts(serialDevice, "some c_string\n");
```
```C++
// closing serial device
serialClose(serialDevice);
```

***

## GPIO pins:<br>
Used to set/read states of GPIO pins<br>
http://wiringpi.com/reference/setup/<br>
http://wiringpi.com/reference/core-functions/<br>
usage:<br>
```C++
#include <wiringPi.h>
```	
```C++
// first thing to do is to setup GPIO
if(wiringPiSetupGpio() < 0) {
	printf("failed setting GPIO\n");
}
```
```C++
// setting output/input pins
pinMode(AX_PIN, INPUT);
pinMode(M0_PIN, OUTPUT);
pinMode(M1_PIN, OUTPUT);
```
```C++
// changing value -> mode of module
digitalWrite(M0_PIN, LOW);
digitalWrite(M1_PIN, LOW);
```

***

## Timing:<br>
Used to manage time, read time passed, set time to sleep<br>
**Some setup function from <i>wiringPi.h</i> must be called first<br>**
http://wiringpi.com/reference/timing/
```C++
// pauses execution for at least given miliseconds, can be more cause due to multi-tasking nature of linux
delay(miliseconds);
```