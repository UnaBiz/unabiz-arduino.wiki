# Using LightBlue Bean+ with the UnaShield

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/unatumbler.jpg" width="600">

The **[LightBlue Bean+ by Punch Through](https://punchthrough.com/bean)** is a tiny Arduino-compatible board with built-in:

0. **Lithium battery (600mAh)**

0. **Accelerometer**

0. **Temperature sensor**

0. **Two ports for Grove sensors**

0. **RGB LED**

0. And **Bluetooth 4.0,** supporting **iBeacon and Arduino flashing / log access over Bluetooth!**

By adding the UnaShield to the Bean+, you create a self-powered sensing device that can send sensor data to the SIGFOX cloud for ***many days on a single charge!***

You may order the Bean+ online from SeeedStudio.  They ship from Hong Kong and will arrive in Singapore within a week.

https://www.seeedstudio.com/LightBlue-Bean%2B-p-2740.html

Here are the instructions for installing the Bean+ to be programmed from your Windows PC or Mac, and for connecting the UnaShield to your Bean+.  Although the instructions provided below were meant for the Windows platform, the steps for the Mac are similar and simpler.  In fact, I feel that the Bean+ works better with a Mac.

****************************************************************************
# Connecting the Bean+ to the UnaShield

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-unashield-fritzing.png" width="500">

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-unashield.jpg" width="500">

https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-unashield.fzz

****************************************************************************
# Installing the Bluetooth Dongle

**Mac users may skip this step**

Install WinUSB according to this guide:
https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/zadig-install-driver.png" width="500">

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/zadig-list-devices.png" width="500">

****************************************************************************
# Installing the Bean SDK

https://punchthrough.com/bean/docs/guides/getting-started/cli-loader/
https://punchthrough.com/bean/docs/guides/node-sdk/install-windows/

Launch the Windows Command Prompt in Administrator Mode and run this command:
```
npm install --global --production windows-build-tools
npm install -g bean-sdk
bean install_bean_arduino_core

Where is Arduino core installed? (ex. C:\Program Files(x86)\Arduino\)
Path:c:\Program Files (x86)\Arduino\
Please re-open the Arduino app manually!
Bean Arduino core installed.

Command completed.
```
If you see this message:
```
Error: No compatible USB Bluetooth 4.0 device found!
TypeError: Cannot read property 'controlTransfer' of undefined
```
Install WinUSB according to https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

****************************************************************************
# Configuring the Bean+

```
C:\Users\guppy>bean install_bean_arduino_core

Where is Arduino core installed? (ex. C:\Program Files(x86)\Arduino\)
Path:c:\Program Files (x86)\Arduino\
Please re-open the Arduino app manually!
readline.js:953
throw err;
^

Error: EPERM: operation not permitted, mkdir 'c:\Program Files (x86)\Arduino\hardware\LightBlue-Bean'
at Error (native)
at Object.fs.mkdirSync (fs.js:922:18)
at Object.mkdirsSync (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\fs-extra\lib\mkdirs\mkdirs-sync.js:29:9)
at C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\build\cli\commands\install.js:133:10
at openArduinoApp (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\build\cli\commands\install.js:63:5)
at C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\build\cli\commands\install.js:124:5
at Interface._onLine (readline.js:230:5)
at Interface._line (readline.js:574:8)
at Interface._ttyWrite (readline.js:851:14)
at ReadStream.onkeypress (readline.js:119:10)
```

```
C:\Users\guppy>bean scan

Scanning for LightBlue devices for 30 seconds...

New Device discovered or updated!
DEVICE_TYPE_LIGHT_BLUE:
Name: Bean+
Address: 987bf3582ce7
Advertised Services: a495ff10c5b14b44b5121370f02d74de
Command completed.
Quitting gracefully...
Done.
```


```
C:\Users\guppy>bean scan

ERROR: No compatible USB Bluetooth 4.0 device found!
C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\bluetooth-hci-socket\lib\usb.js:120
this._usbDevice.controlTransfer(usb.LIBUSB_REQUEST_TYPE_CLASS | usb.LIBUSB_RECIPIENT_INTERFACE, 0, 0, 0, data.slice(1));
^

TypeError: Cannot read property 'controlTransfer' of undefined
at BluetoothHciSocket.write (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\bluetooth-hci-socket\lib\usb.js:120:22)
at Hci.setScanEnabled (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\noble\lib\hci-socket\hci.js:289:16)
at Gap.stopScanning (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\noble\lib\hci-socket\gap.js:33:13)
at NobleBindings.stopScanning (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\noble\lib\hci-socket\bindings.js:40:13)
at NobleBindings.onExit (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\noble\lib\hci-socket\bindings.js:97:8)
at emitOne (events.js:96:13)
at process.emit (events.js:188:7)
at processEmit [as emit] (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\node_modules\usb\node_modules\node-pre-gyp\node_modules\npmlog\node_modules\gauge\node_modules\signal-exit\index.js:140:35)
at process.exit (internal/process.js:146:15)
at sdk (C:\Users\guppy\AppData\Roaming\npm\node_modules\bean-sdk\build\cli\entry.js:35:13)

C:\Users\guppy>

https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

don't press ctrl c!
wait 30 secs


C:\Users\guppy>bean scan

Scanning for LightBlue devices for 30 seconds...

New Device discovered or updated!
DEVICE_TYPE_LIGHT_BLUE:
Name: lupyuen1
Address: 987bf3582ce7
Advertised Services:
a495ff10c5b14b44b5121370f02d74de


Command completed.

Quitting gracefully...
Done.


C:\Users\guppy>bean rename lupyuen2 -a 987bf3582ce7

Found device with name/address: lupyuen1/987bf3582ce7
Connected!

Renaming Bean to: lupyuen2

Command completed.

Quitting gracefully...
Done.
```

****************************************************************************
# Compiling and uploading an Arduino SIGFOX sketch

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/arduino-ide-bean.png" width="500">

send-light-level.ino

```
bean program_sketch -n lupyuen1 send-light-level
```
****************************************************************************
# Running and debugging the sketch

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-debug.jpg" width="500">

```
bean log_serial -n lupyuen1
```
<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/slack-device.png" width="400">

****************************************************************************
# Out of memory?

```
→ ~/Library/Arduino15/packages/arduino/tools/avr-gcc/4.9.2-atmel3.5.3-arduino2/avr/bin/readelf -a -z -W -g -I -t /var/folders/gp/jb0b68fn3b187mgyyrjml3km0000gn/T/build7cf9eadc19be45730de287bcbfcb7ca8.tmp/send-light-level-161203a.ino.elf
→ ~/Library/Arduino15/packages/arduino/tools/avr-gcc/4.9.2-atmel3.5.3-arduino2/avr/bin/readelf -w /var/folders/gp/jb0b68fn3b187mgyyrjml3km0000gn/T/build7cf9eadc19be45730de287bcbfcb7ca8.tmp/send-light-level-161203a.ino.elf
```

****************************************************************************
# Resources

* **[unashield.fzpz](https://github.com/UnaBiz/media/blob/master/unabiz-arduino/unashield.fzpz):**
  Fritzing component / part for UnaShield

* **[beanplus.fzpz](https://github.com/UnaBiz/media/blob/master/unabiz-arduino/beanplus.fzpz):**
  Fritzing component / part for Bean+

* **[unashield.svg](https://github.com/UnaBiz/media/blob/master/unabiz-arduino/unashield.svg):**
  SVG vector graphic used to create Fritzing part for UnaShield

* **[beanplus.svg](https://github.com/UnaBiz/media/blob/master/unabiz-arduino/beanplus.svg):**
  SVG vector graphic used to create Fritzing part for Bean+

* **[unashield.ai](https://github.com/UnaBiz/media/blob/master/unabiz-arduino/unashield.ai):**
  Adobe Illustrator source for SVG graphic of UnaShield

* **[beanplus.ai](https://github.com/UnaBiz/media/blob/master/unabiz-arduino/beanplus.ai):**
  Adobe Illustrator source for SVG graphic of Bean+

****************************************************************************
# Got questions or ideas?

Chat with us on the UnaMakers Slack group:

http://bit.ly/unamakers

Or chat with us over coffee at UnaCafe:

http://bit.ly/unacafe

****************************************************************************


