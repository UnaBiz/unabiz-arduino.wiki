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

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/zadig-install-driver.png" width="500">

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/zadig-list-devices.png" width="500">

****************************************************************************
# Installing the Bean SDK

****************************************************************************
# Configuring the Bean+

****************************************************************************
# Compiling and uploading an Arduino SIGFOX sketch

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/arduino-ide-bean.png" width="500">

****************************************************************************
# Running and debugging the sketch

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-debug.jpg" width="500">

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/slack-device.png" width="500">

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

# Install Bean+ SDK for Windows

https://punchthrough.com/bean/docs/guides/getting-started/cli-loader/
https://punchthrough.com/bean/docs/guides/node-sdk/install-windows/
https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

Install WinUSB according to this guide:
https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

I have 3 Asus Bluetooth Dongles in my office, get from me if you need them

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

C:\Users\guppy>bean scan

Scanning for LightBlue devices for 30 seconds...

New Device discovered or updated!
DEVICE_TYPE_LIGHT_BLUE:
Name: Bean+
Address: 987bf3582ce7
Advertised Services:
a495ff10c5b14b44b5121370f02d74de


Command completed.

Quitting gracefully...
Done.

C:\Users\guppy>bean list_compiled_sketches

Bean Sketches:
None.

Bean+ Sketches:
0: getLed
1: setLed

C:\Users\guppy>bean program_sketch setLed

2016-12-02T20:39:19.455Z INFO Setting scan timeout: 15 seconds
2016-12-02T20:39:20.454Z INFO Starting to scan...
2016-12-02T20:39:34.456Z INFO Scan timeout!
2016-12-02T20:39:34.457Z INFO No longer scanning...

Command completed with error(s): No bean found!

Quitting gracefully...
2016-12-02T20:39:34.460Z INFO No longer scanning...
2016-12-02T20:39:34.461Z INFO All devices have disconnected
Done.

C:\Users\guppy>bean program_sketch setLed

2016-12-02T20:39:47.260Z INFO Setting scan timeout: 15 seconds
2016-12-02T20:40:02.261Z INFO Scan timeout!
2016-12-02T20:40:02.262Z INFO No longer scanning...

Command completed with error(s): No bean found!

Quitting gracefully...
2016-12-02T20:40:02.265Z INFO No longer scanning...
2016-12-02T20:40:02.267Z INFO All devices have disconnected
Done.

C:\Users\guppy>bean program_sketch setLed -a 987bf3582ce7

2016-12-02T20:40:34.799Z INFO Setting scan timeout: 15 seconds
2016-12-02T20:40:34.809Z INFO Starting to scan...

Found device with name/address: Bean+/987bf3582ce7
2016-12-02T20:40:35.297Z INFO No longer scanning...
2016-12-02T20:40:35.300Z INFO Connecting to device: Bean+
2016-12-02T20:40:37.408Z INFO Looking up services for device: Bean+
2016-12-02T20:40:38.516Z INFO Found service: OAD Service / f000ffc004514000b000000000000000
2016-12-02T20:40:38.517Z INFO Found service: Generic Access / 1800
2016-12-02T20:40:38.518Z INFO Found service: Generic Attribute / 1801
2016-12-02T20:40:38.518Z INFO Found service: Device Information / 180a
2016-12-02T20:40:38.519Z INFO Found service: Serial Transport Service / a495ff10c5b14b44b5121370f02d74de
2016-12-02T20:40:38.520Z INFO Found service: Unknown / a495ff20c5b14b44b5121370f02d74de
2016-12-02T20:40:38.520Z INFO Found service: Battery Service / 180f
2016-12-02T20:40:38.520Z INFO Found service: Scan Parameters / 1813
2016-12-02T20:40:38.520Z INFO Found service: Human Interface Device / 1812
2016-12-02T20:40:38.520Z INFO Found service: Unknown / 03b80e5aede84b33a7516ce34ec4c700
2016-12-02T20:40:38.529Z INFO Service setup successfully: Generic Access
2016-12-02T20:40:38.530Z INFO Service setup successfully: Generic Attribute
2016-12-02T20:40:38.530Z INFO Service setup successfully: Human Interface Device
2016-12-02T20:40:38.530Z INFO Service setup successfully: Scan Parameters
2016-12-02T20:40:38.531Z INFO Setting up IDENTIFY and BLOCK notifications
2016-12-02T20:40:38.532Z INFO Service setup successfully: Device Information
2016-12-02T20:40:38.533Z INFO Setting up SERIAL notifications
2016-12-02T20:40:38.533Z INFO Service setup successfully: Unknown
2016-12-02T20:40:38.533Z INFO Service setup successfully: Battery Service
2016-12-02T20:40:38.533Z INFO Service setup successfully: Unknown
2016-12-02T20:40:38.680Z INFO Service setup successfully: OAD Service
2016-12-02T20:40:38.711Z INFO Service setup successfully: Serial Transport Service
2016-12-02T20:40:38.711Z INFO All services have been setup!
Connected!

2016-12-02T20:40:38.742Z INFO Char read success(2a27): 2A
Found sketch setLed for board Bean+
2016-12-02T20:40:38.760Z INFO No longer scanning...
2016-12-02T20:40:38.762Z INFO State transition: null -> STATE_INACTIVE
2016-12-02T20:40:38.763Z INFO Beginning sketch upload of sketch: setLed
2016-12-02T20:40:38.763Z INFO State transition: STATE_INACTIVE -> STATE_AWAIT_READY
2016-12-02T20:40:38.765Z INFO Sketch upload started!
2016-12-02T20:40:39.942Z INFO State transition: STATE_AWAIT_READY -> STATE_BLOCK_TRANSFER
2016-12-02T20:40:40.143Z INFO Sending Bean sketch block: 0/94
2016-12-02T20:40:40.347Z INFO Sending Bean sketch block: 1/94
2016-12-02T20:40:40.551Z INFO Sending Bean sketch block: 2/94
2016-12-02T20:40:40.755Z INFO Sending Bean sketch block: 3/94
2016-12-02T20:40:40.957Z INFO Sending Bean sketch block: 4/94
2016-12-02T20:40:41.161Z INFO Sending Bean sketch block: 5/94
2016-12-02T20:40:41.364Z INFO Sending Bean sketch block: 6/94
2016-12-02T20:40:41.568Z INFO Sending Bean sketch block: 7/94
2016-12-02T20:40:41.772Z INFO Sending Bean sketch block: 8/94
2016-12-02T20:40:41.977Z INFO Sending Bean sketch block: 9/94
2016-12-02T20:40:42.181Z INFO Sending Bean sketch block: 10/94
2016-12-02T20:40:42.384Z INFO Sending Bean sketch block: 11/94
2016-12-02T20:40:42.588Z INFO Sending Bean sketch block: 12/94
2016-12-02T20:40:42.792Z INFO Sending Bean sketch block: 13/94
2016-12-02T20:40:42.998Z INFO Sending Bean sketch block: 14/94
2016-12-02T20:40:43.202Z INFO Sending Bean sketch block: 15/94
2016-12-02T20:40:43.403Z INFO Sending Bean sketch block: 16/94
2016-12-02T20:40:43.606Z INFO Sending Bean sketch block: 17/94
2016-12-02T20:40:43.807Z INFO Sending Bean sketch block: 18/94
2016-12-02T20:40:44.010Z INFO Sending Bean sketch block: 19/94
2016-12-02T20:40:44.216Z INFO Sending Bean sketch block: 20/94
2016-12-02T20:40:44.418Z INFO Sending Bean sketch block: 21/94
2016-12-02T20:40:44.638Z INFO Sending Bean sketch block: 22/94
2016-12-02T20:40:44.843Z INFO Sending Bean sketch block: 23/94
2016-12-02T20:40:45.046Z INFO Sending Bean sketch block: 24/94
2016-12-02T20:40:45.249Z INFO Sending Bean sketch block: 25/94
2016-12-02T20:40:45.453Z INFO Sending Bean sketch block: 26/94
2016-12-02T20:40:45.657Z INFO Sending Bean sketch block: 27/94
2016-12-02T20:40:45.863Z INFO Sending Bean sketch block: 28/94
2016-12-02T20:40:46.071Z INFO Sending Bean sketch block: 29/94
2016-12-02T20:40:46.275Z INFO Sending Bean sketch block: 30/94
2016-12-02T20:40:46.478Z INFO Sending Bean sketch block: 31/94
2016-12-02T20:40:46.680Z INFO Sending Bean sketch block: 32/94
2016-12-02T20:40:46.884Z INFO Sending Bean sketch block: 33/94
2016-12-02T20:40:47.086Z INFO Sending Bean sketch block: 34/94
2016-12-02T20:40:47.290Z INFO Sending Bean sketch block: 35/94
2016-12-02T20:40:47.494Z INFO Sending Bean sketch block: 36/94
2016-12-02T20:40:47.698Z INFO Sending Bean sketch block: 37/94
2016-12-02T20:40:47.902Z INFO Sending Bean sketch block: 38/94
2016-12-02T20:40:48.107Z INFO Sending Bean sketch block: 39/94
2016-12-02T20:40:48.311Z INFO Sending Bean sketch block: 40/94
2016-12-02T20:40:48.515Z INFO Sending Bean sketch block: 41/94
2016-12-02T20:40:48.719Z INFO Sending Bean sketch block: 42/94
2016-12-02T20:40:48.924Z INFO Sending Bean sketch block: 43/94
2016-12-02T20:40:49.126Z INFO Sending Bean sketch block: 44/94
2016-12-02T20:40:49.330Z INFO Sending Bean sketch block: 45/94
2016-12-02T20:40:49.534Z INFO Sending Bean sketch block: 46/94
2016-12-02T20:40:49.738Z INFO Sending Bean sketch block: 47/94
2016-12-02T20:40:49.943Z INFO Sending Bean sketch block: 48/94
2016-12-02T20:40:50.145Z INFO Sending Bean sketch block: 49/94
2016-12-02T20:40:50.347Z INFO Sending Bean sketch block: 50/94
2016-12-02T20:40:50.551Z INFO Sending Bean sketch block: 51/94
2016-12-02T20:40:50.755Z INFO Sending Bean sketch block: 52/94
2016-12-02T20:40:50.959Z INFO Sending Bean sketch block: 53/94
2016-12-02T20:40:51.165Z INFO Sending Bean sketch block: 54/94
2016-12-02T20:40:51.369Z INFO Sending Bean sketch block: 55/94
2016-12-02T20:40:51.572Z INFO Sending Bean sketch block: 56/94
2016-12-02T20:40:51.776Z INFO Sending Bean sketch block: 57/94
2016-12-02T20:40:51.979Z INFO Sending Bean sketch block: 58/94
2016-12-02T20:40:52.185Z INFO Sending Bean sketch block: 59/94
2016-12-02T20:40:52.387Z INFO Sending Bean sketch block: 60/94
2016-12-02T20:40:52.589Z INFO Sending Bean sketch block: 61/94
2016-12-02T20:40:52.793Z INFO Sending Bean sketch block: 62/94
2016-12-02T20:40:52.995Z INFO Sending Bean sketch block: 63/94
2016-12-02T20:40:53.199Z INFO Sending Bean sketch block: 64/94
2016-12-02T20:40:53.401Z INFO Sending Bean sketch block: 65/94
2016-12-02T20:40:53.605Z INFO Sending Bean sketch block: 66/94
2016-12-02T20:40:53.808Z INFO Sending Bean sketch block: 67/94
2016-12-02T20:40:54.010Z INFO Sending Bean sketch block: 68/94
2016-12-02T20:40:54.213Z INFO Sending Bean sketch block: 69/94
2016-12-02T20:40:54.416Z INFO Sending Bean sketch block: 70/94
2016-12-02T20:40:54.620Z INFO Sending Bean sketch block: 71/94
2016-12-02T20:40:54.824Z INFO Sending Bean sketch block: 72/94
2016-12-02T20:40:55.028Z INFO Sending Bean sketch block: 73/94
2016-12-02T20:40:55.231Z INFO Sending Bean sketch block: 74/94
2016-12-02T20:40:55.436Z INFO Sending Bean sketch block: 75/94
2016-12-02T20:40:55.641Z INFO Sending Bean sketch block: 76/94
2016-12-02T20:40:55.845Z INFO Sending Bean sketch block: 77/94
2016-12-02T20:40:56.049Z INFO Sending Bean sketch block: 78/94
2016-12-02T20:40:56.253Z INFO Sending Bean sketch block: 79/94
2016-12-02T20:40:56.457Z INFO Sending Bean sketch block: 80/94
2016-12-02T20:40:56.660Z INFO Sending Bean sketch block: 81/94
2016-12-02T20:40:56.864Z INFO Sending Bean sketch block: 82/94
2016-12-02T20:40:57.069Z INFO Sending Bean sketch block: 83/94
2016-12-02T20:40:57.273Z INFO Sending Bean sketch block: 84/94
2016-12-02T20:40:57.477Z INFO Sending Bean sketch block: 85/94
2016-12-02T20:40:57.680Z INFO Sending Bean sketch block: 86/94
2016-12-02T20:40:57.886Z INFO Sending Bean sketch block: 87/94
2016-12-02T20:40:58.090Z INFO Sending Bean sketch block: 88/94
2016-12-02T20:40:58.294Z INFO Sending Bean sketch block: 89/94
2016-12-02T20:40:58.500Z INFO Sending Bean sketch block: 90/94
2016-12-02T20:40:58.757Z INFO Sending Bean sketch block: 91/94
2016-12-02T20:40:58.961Z INFO Sending Bean sketch block: 92/94
2016-12-02T20:40:59.172Z INFO Sending Bean sketch block: 93/94
2016-12-02T20:40:59.374Z INFO Sending Bean sketch block: 94/94
2016-12-02T20:40:59.546Z INFO State transition: STATE_BLOCK_TRANSFER -> STATE_COMPLETED
2016-12-02T20:40:59.547Z INFO Sketch upload complete!
2016-12-02T20:40:59.548Z INFO State transition: STATE_COMPLETED -> STATE_INACTIVE
2016-12-02T20:40:59.548Z INFO Sketch completed successfully!

Command completed.

Quitting gracefully...
2016-12-02T20:40:59.549Z INFO No longer scanning...
2016-12-02T20:40:59.562Z INFO Device disconnect success (Bean+(987bf3582ce7))
2016-12-02T20:40:59.562Z INFO All devices have disconnected
Done.

C:\Users\guppy>

→ bean log_serial --name lupyuen1
→ bean program_sketch -n lupyuen1 send-light-level-161203a ; bean log_serial -n lupyuen1

reinsert dongle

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

→ ~/Library/Arduino15/packages/arduino/tools/avr-gcc/4.9.2-atmel3.5.3-arduino2/avr/bin/readelf -a -z -W -g -I -t /var/folders/gp/jb0b68fn3b187mgyyrjml3km0000gn/T/build7cf9eadc19be45730de287bcbfcb7ca8.tmp/send-light-level-161203a.ino.elf
→ ~/Library/Arduino15/packages/arduino/tools/avr-gcc/4.9.2-atmel3.5.3-arduino2/avr/bin/readelf -w /var/folders/gp/jb0b68fn3b187mgyyrjml3km0000gn/T/build7cf9eadc19be45730de287bcbfcb7ca8.tmp/send-light-level-161203a.ino.elf
```

