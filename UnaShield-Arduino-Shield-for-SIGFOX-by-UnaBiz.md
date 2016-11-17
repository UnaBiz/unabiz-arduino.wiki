## About UnaShield

<img src="https://github.com/UnaBiz/unabiz-arduino/blob/master/images/unashield.jpg" width="500">

UnaShield is an Arduino Shield with a SIGFOX transceiver module that is compatible with Arduino Uno and other Arduino-based boards. It uses the Radiocrafts module certified for RCZ4 (Singapore, Taiwan, Australia, New Zealand). 

The UnaBiz team has built an Arduino library for the UnaShield, the source code may be found here: https://github.com/UnaBiz/unabiz-arduino

Here's a sample program / sketch that sends data to the SIGFOX cloud using the Arduino library:
https://github.com/UnaBiz/unabiz-arduino/blob/master/examples/DemoTest/DemoTest.ino

We have used the UnaShield and the Arduino library in our own projects, such as our GPS tracker:
https://github.com/UnaBiz/sigfox-tracker

Developers would be able to see their device messages through a real time push message on Slack like below. This means they could view the messages through the Slack mobile app when they are testing devices out in the field. 

<img src="https://github.com/UnaBiz/unabiz-arduino/blob/master/images/slack-device.png" height="500">

## Installing Arduino IDE

Download and install the Arduino IDE from
https://www.arduino.cc/en/Main/Software

For Windows, choose "Windows Installer".

## Installing UnaBiz-Arduino Library

0. Browse to the **unabiz-arduino** library at https://github.com/UnaBiz/unabiz-arduino

0. Click **"Clone Or Download",** then **Download ZIP.**  The downloaded file should be named `unabiz-arduino-master.zip`.

0. In the Arduino IDE, click **Sketch** --> **Include Library** --> **Add .ZIP Library.** Select `unabiz-arduino-master.zip`

## Running a sample Arduino sketch / program

This demo Arduino sketch sends the temperature and voltage of the SIGFOX module to the SIGFOX cloud.

0. Click **File** --> **Examples** --> **unabiz-arduino-master** --> **DemoTest**

0. Click **Sketch** --> **Upload**

0. Click **Tools** --> **Serial Monitor** to see the program output

## Sending sensor data to SIGFOX cloud

<img src="https://github.com/UnaBiz/unabiz-arduino/blob/master/images/grove-dht.jpg" height="500">

This Arduino sketch reads data values from a temperature/humidity sensor and sends them to the SIGFOX cloud.
The sketch assume that you are using the Grove DHT Sensor Pro.

0. Click **File** --> **Examples** --> **unabiz-arduino-master** --> **send-temperature**

0. Click **Sketch** --> **Upload**

0. Click **Tools** --> **Serial Monitor** to see the program output

## Got questions or ideas?

Chat with us on the UnaMakers Slack group:

http://bit.ly/unamakers
