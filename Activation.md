## Activating the UnaShield

To activate the UnaShield and get access to Sigfox Backend:

1. Go to https://backend.sigfox.com/activate/Unabiz and select your country

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/sigfox-activate1.png" width="500"></kbd>

   ***

1. Using a mobile phone, scan the **QR code** on your UnaShield to retrieve the **Sigfox Device ID** and **PAC (Porting Authorization Code)**

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/unashield-qrcode.png" height="500"></kbd>

   ***

1. Enter the **Sigfox Device ID and PAC** into the activation screen

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/sigfox-activate2.png" width="500"></kbd>

   ***

1. Enter your **personal particulars** to register for a Sigfox Backend account

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/sigfox-activate3.png" height="500"></kbd>

   ***

1. Check your email account for the **activation email**. Click the link inside.

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/email-verify.png" height="500"></kbd>

   ***

1. Type your password twice.  Please use a **secure password** with 8 or more characters, containing at least one
   uppercase letter, one lowercase letter, one digit and one symbol e.g. `!@#$^`

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/set-password.png" width="500"></kbd>

   ***

1. Once registered and activated, you may login to http://backend.sigfox.com, the Sigfox Backend Portal.

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/before-msg.png" width="500"></kbd>

   ***

1. When you have successfully sent a message from the UnaShield to the Sigfox basestation, the network indicator
   at the left of the screen should turn green.  To see the **UnaShield messages** received by Sigfox, click on your device
   ID shown in the centre of the screen.

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/after-msg.png" width="500"></kbd>

   ***

1. You will see a list of messages received by the Sigfox network from your UnaShield device.  Click a message
   to see the details.

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/sigfox-messages.png" width="500"></kbd>

   ***

1. You may also configure the **Server Callback** that Sigfox will call to pass any received messages.  This is
   configured under "Device Type". Click your device type and select "Callbacks".  This document explains more details
   about configuring the callback, including downlinks: https://github.com/UnaBiz/sigfox-gcloud/blob/master/README.md

   <kbd><img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/device-type.png" width="500"></kbd>

   ***

   