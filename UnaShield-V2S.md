any Arduino program built for UnaShield V1 (Radiocrafts) can run on UnaShield V2S (Wisol) with virtually no changes.  here's a demo program for UnaShield V2S:
https://github.com/UnaBiz/unabiz-arduino/blob/master/examples/DemoTestUnaShieldV2S/DemoTestUnaShieldV2S.ino

```
static UnaShieldV2S transceiver(country, useEmulator, device, echo);  //  Uncomment this for UnaBiz UnaShield V2S Dev Kit
```
This is how we declare that we are using UnaShield V1 or V2S

```
transceiver.sendMessage("0102030405060708090a0b0c");
```
and thats how we send a message

you'll notice that `UnaShieldV2S` is actually an alias to the `Wisol` class.  the only changes to the interface is for
```
bool Wisol::getTemperature(float &temperature) {
```

previously it was `int` now its `float`.  everything else is the same

Demo programs for the sensors:

https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/temperature-sensor

https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/accelerometer-sensor

https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/button-sensor

https://github.com/UnaBiz/unabiz-arduino/tree/master/examples/grove-sensor
