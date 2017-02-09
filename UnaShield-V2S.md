### (Under Construction)

### Demo sketch for UnaShield V2S

Check this Arduino sketch for sending SIGFOX messages:

https://github.com/UnaBiz/unabiz-arduino/blob/master/examples/DemoTestUnaShieldV2S/DemoTestUnaShieldV2S.ino

To declare a UnaShield V2S transceiver for sending SIGFOX messages:

```
static UnaShieldV2S transceiver(country, useEmulator, device, echo);
```

### Sending a raw message

That's how we send a message:
```
transceiver.sendMessage("0102030405060708090a0b0c");
```
### Sending a structured message

`UnaShieldV2S` is actually an alias to the `Wisol` class.  

### Decoding a structured message



### Changes from `UnaShieldV1` interface to `UnaShieldV2S`

Any Arduino program built for UnaShield V1 (Radiocrafts) can run on UnaShield V2S (Wisol) with virtually no changes.  
The only changes to the interface is for

```
bool Wisol::getTemperature(float &temperature)
```

Previously it was `int` now its `float`.  Everything else is the same.

### Demo programs for UnaShield V2S sensors

* Temperature, humidity, pressure sensors:

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/temperature-sensor

* Accelerometer sensor:

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/accelerometer-sensor

* Button sensor:

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/button-sensor

* Grove sensor (Grove Light Sensor):

  https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/grove-sensor
