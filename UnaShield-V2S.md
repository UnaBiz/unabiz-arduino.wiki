### (Under Construction)

## Sample sketch for UnaShield V2S

Check this sample Arduino sketch for sending SIGFOX messages:

<span style="font-size: smaller">https://github.com/UnaBiz/unabiz-arduino/blob/master/examples/DemoTestUnaShieldV2S/DemoTestUnaShieldV2S.ino</span>

To declare a UnaShield V2S `transceiver` object for sending SIGFOX messages:

```
static UnaShieldV2S transceiver(country, useEmulator, device, echo);
```

## Sending a raw message

To send a raw message of up to 12 bytes:

```
transceiver.sendMessage("0102030405060708090a0b0c");
```

This sends a SIGFOX message containing the bytes `0x01 0x02 0x03 0x04 0x05 0x06 0x07 0x08 0x09 0x0a 0x0b 0x0c`.

Note that we may not send two messages within 10 seconds due to the SIGFOX rate limit.  Each SIGFOX device may send up to 140 messages within a 24-hour period.

## Sending a structured message


```
  Message msg(transceiver);          //  Will contain the structured sensor data.
  msg.addField("ctr", counter);      //  4 bytes for the counter.
  msg.addField("tmp", temperature);  //  4 bytes for the temperature.
  msg.addField("vlt", voltage);      //  4 bytes for the voltage.
                                     //  Total 12 bytes out of 12 bytes used.
  if (msg.send()) {                  //  Send the message.
    successCount++;                  //  If successful, count the message sent successfully.
  }
```

## Decoding a structured message

To decode a structured message, refer to the Node.js / JavaScript function `decodeMessage` here:

https://github.com/lupyuen/AWSIOT/blob/master/nodejs/ProcessSIGFOXMessage.js

## Changes from `UnaShieldV1` interface to `UnaShieldV2S`

Any Arduino program built for UnaShield V1 (Radiocrafts) can run on UnaShield V2S (Wisol) with virtually no changes.  The only change to the interface is for

```
bool Wisol::getTemperature(float &temperature)
```

Previously it was `int` now its `float`.  Everything else is the same.  The class `UnaShieldV2S` is an alias to the `Wisol` class.  

## Demo sketches for UnaShield V2S sensors

The following Arduino sketches show how we may access the other sensors on the UnaShield V2S.

* Temperature, humidity, pressure sensors:

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/temperature-sensor

* Accelerometer sensor:

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/accelerometer-sensor

* Button sensor:

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/button-sensor

* Grove sensor (Grove Light Sensor):

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/grove-sensor
