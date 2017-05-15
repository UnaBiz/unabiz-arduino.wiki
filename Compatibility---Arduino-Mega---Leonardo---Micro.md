## Compatibility with Arduino Mega / Leonardo / Micro

UnaShield V1 and V2S use Arduino Pins D4 and D5 for serial / UART communications.  However on the Arduino Mega, Leonardo and Mega, D4 and D5 are not supported by the SoftSerial Library used by the UnaShield unabiz-arduino library.

From https://www.arduino.cc/en/Reference/SoftwareSerial:

> Not all pins on the Mega and Mega 2560 support change interrupts, so only the following can be used for RX: 10, 11, 12, 13, 14, 15, 50, 51, 52, 53, A8 (62), A9 (63), A10 (64), A11 (65), A12 (66), A13 (67), A14 (68), A15 (69).

According to a UnaShield user, he was able to use this workaround with Arduino Mega: 

- Disconnect UnaShield Pins D4 and D5 from the Arduino Mega
- Connect UnaShield Pins D4 and D5 to D10 and D11 on the Arduino Mega
- For UnaShield V1: Edit `unabiz-arduino/Radiocrafts.h`, change:
  ```
  const uint8_t RADIOCRAFTS_TX = 4;  //  Transmit port for For UnaBiz / Radiocrafts Dev Kit
  const uint8_t RADIOCRAFTS_RX = 5;  //  Receive port for UnaBiz / Radiocrafts Dev Kit
  ```
  to
  ```
  const uint8_t RADIOCRAFTS_TX = 10;  //  Transmit port for For UnaBiz / Radiocrafts Dev Kit
  const uint8_t RADIOCRAFTS_RX = 11;  //  Receive port for UnaBiz / Radiocrafts Dev Kit
  ```
- For UnaShield V1: Edit `unabiz-arduino/Wisol.h`, change:
  ```
  const uint8_t WISOL_TX = 4;  //  Transmit port for For UnaBiz / Wisol Dev Kit
  const uint8_t WISOL_RX = 5;  //  Receive port for UnaBiz / Wisol Dev Kit
  ```
  to
  ```
  const uint8_t WISOL_TX = 10;  //  Transmit port for For UnaBiz / Wisol Dev Kit
  const uint8_t WISOL_RX = 11;  //  Receive port for UnaBiz / Wisol Dev Kit
  ```

(Many thanks to Thomas Voss!)
