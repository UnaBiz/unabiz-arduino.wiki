## Usable pins for UnaShield V2S

The following pins on the UnaShield V2S are reserved and may not be connected to other devices:

**D4, D5:** Connected to WISOL module UART (serial interface). May not be connected to other devices.

**D6:** Connected to the UnaShield's onboard push button.  This pin may be connected to other devices if you don't plan to use the onboard push button concurrently.

**D7:** Connected to WISOL module's wake-up pin, meant to wake up the WISOL module from deep sleep.  May not be connected to other devices.

D8 & D9: Remove J203 will totally disable the LED function, so that you can reuse pins D8 and D9

I2C: I2C interface/standard is capable of dealing with multiple devices with each unique ID of the device; UART can't' do the same time. That's why we use I2C to both sensors & one Grove.