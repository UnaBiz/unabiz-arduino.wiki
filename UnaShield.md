## About UnaShield

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/unashield.jpg" width="500">

UnaShield is an Arduino Shield with a SIGFOX transceiver module that is compatible with Arduino Uno and other Arduino-based boards. It uses the Radiocrafts module certified for RCZ4 (Singapore, Taiwan, Australia, New Zealand). 

The UnaBiz team has built an Arduino library for the UnaShield, the source code may be found here: https://github.com/UnaBiz/unabiz-arduino

Here's a sample program / sketch that sends data to the SIGFOX cloud using the Arduino library:
https://github.com/UnaBiz/unabiz-arduino/blob/master/examples/send-light-level/send-light-level.ino

We have used the UnaShield and the Arduino library in our own projects, such as our GPS tracker:
https://github.com/UnaBiz/sigfox-tracker

Developers would be able to see their device messages through a real time push message on Slack like below. This means they could view the messages through the Slack mobile app when they are testing devices out in the field. 

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/slack-device.png" height="500">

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

This Arduino sketch reads data values from a temperature/humidity sensor and sends them to the SIGFOX cloud.
The sketch assume that you are using the Grove DHT Sensor Pro.

0. Click **File** --> **Examples** --> **unabiz-arduino-master** --> **send-temperature**

0. Click **Sketch** --> **Upload**

0. Click **Tools** --> **Serial Monitor** to see the program output

## LightBlue Bean+ now supported

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/unatumbler.jpg" width="600">

The **[LightBlue Bean+ by Punch Through](https://punchthrough.com/bean)** is a tiny Arduino-compatible board with built-in:

0. **Lithium battery (600mAh)**

0. **Accelerometer**

0. **Temperature sensor**

0. **Two ports for Grove sensors**

0. **RGB LED**

0. And **Bluetooth 4.0,** supporting **iBeacon and Arduino flashing / log access over Bluetooth!**

By adding the UnaShield to the Bean+, you create a self-powered sensing device that can send sensor data to the SIGFOX cloud for ***many days on a single charge!***

Check out https://github.com/UnaBiz/unabiz-arduino/wiki/Bean

## Wisol SIGFOX module is now supported

To use the Wisol module, just declare the transceiver as follows:

```
static Wisol transceiver(country, useEmulator, device, echo);
```

All other functions are the same, except that `getTemperature` now returns a `float` instead of `int`.

## Got questions or ideas?

Chat with us on the UnaMakers Slack group:

http://bit.ly/unamakers

Or chat with us over coffee at UnaCafe:

http://bit.ly/unacafe 
