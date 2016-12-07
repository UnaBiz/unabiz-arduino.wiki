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

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-unashield.jpg" width="500">

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-unashield-fritzing.png" width="500">

Check the Fritzing file for details:
https://github.com/UnaBiz/media/blob/master/unabiz-arduino/bean-unashield.fzz

****************************************************************************
# Installing the Bluetooth Dongle

**Mac users may skip this step**

To program the Bean+ with your Windows computer, you need to use a supported Bluetooth 4.0 USB dongle (or built-in Bluetooth 4.0 adapter) that's listed here:

https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

I used a Bluetooth 4.0 dongle from Asus, the results were somewhat erratic.  Follow the dongle installation instructions here:

https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

You should see **Zadig** screens like the below, for loading the WinUSB driver for Bluetooth.  

**Why is this step needed?**  The Bean+ tools assume that all Bluetooth adapters on Windows are accessible through a common API, which is the **WinUSB API.** We use Zadig to disable the native driver for the Bluetooth adapter and install the WinUSB driver instead.  

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/zadig-list-devices.png" width="500">

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/zadig-install-driver.png" width="500">

****************************************************************************
# Installing the Bean SDK

Follow the instructions here to install the **Bean SDK,** which includes command-line tools for browsing and updating your Bean+ via Bluetooth:

Windows: https://punchthrough.com/bean/docs/guides/node-sdk/install-windows/
Mac: https://punchthrough.com/bean/docs/guides/node-sdk/install-osx/

Launch the Windows Command Prompt in Administrator Mode and run this command:
```
npm install --global --production windows-build-tools
npm install -g bean-sdk

Where is Arduino core installed? (ex. C:\Program Files(x86)\Arduino\)
Path:c:\Program Files (x86)\Arduino\
Please re-open the Arduino app manually!
Bean Arduino core installed.

Command completed.
```
If you see a message like:
```
Error: No compatible USB Bluetooth 4.0 device found!
TypeError: Cannot read property 'controlTransfer' of undefined
```
Check that WinUSB has been installed according to 

https://punchthrough.com/bean/docs/guides/node-sdk/ble-dongle-setup/

****************************************************************************
# Configuring the Bean+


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
# Updating the Bean+ firmware

```
C:\Users\guppy>bean -n lupyuen2 program_firmware

2016-12-06T06:17:55.036Z INFO Setting scan timeout: 15 seconds
noble warning: unknown handle 64 disconnected!
2016-12-06T06:17:56.046Z INFO Starting to scan...

Found device with name/address: lupyuen2/987bf3592ae0
2016-12-06T06:17:56.203Z INFO No longer scanning...
2016-12-06T06:17:56.207Z INFO Connecting to device: lupyuen2
2016-12-06T06:17:56.629Z INFO Looking up services for device: lupyuen2
2016-12-06T06:17:57.717Z INFO Found service: OAD Service / f000ffc004514000b000000000000000
2016-12-06T06:17:57.717Z INFO Found service: Generic Access / 1800
2016-12-06T06:17:57.719Z INFO Found service: Generic Attribute / 1801
2016-12-06T06:17:57.721Z INFO Found service: Device Information / 180a
2016-12-06T06:17:57.723Z INFO Found service: Serial Transport Service / a495ff10c5b14b44b5121370f02d74de
2016-12-06T06:17:57.724Z INFO Found service: Unknown / a495ff20c5b14b44b5121370f02d74de
2016-12-06T06:17:57.725Z INFO Found service: Battery Service / 180f
2016-12-06T06:17:57.725Z INFO Found service: Scan Parameters / 1813
2016-12-06T06:17:57.726Z INFO Found service: Human Interface Device / 1812
2016-12-06T06:17:57.727Z INFO Found service: Unknown / 03b80e5aede84b33a7516ce34ec4c700
2016-12-06T06:17:57.732Z INFO Service setup successfully: Generic Access
2016-12-06T06:17:57.732Z INFO Service setup successfully: Generic Attribute
2016-12-06T06:17:57.733Z INFO Service setup successfully: Human Interface Device
2016-12-06T06:17:57.733Z INFO Service setup successfully: Scan Parameters
2016-12-06T06:17:57.734Z INFO Setting up IDENTIFY and BLOCK notifications
2016-12-06T06:17:57.736Z INFO Service setup successfully: Device Information
2016-12-06T06:17:57.737Z INFO Setting up SERIAL notifications
2016-12-06T06:17:57.737Z INFO Service setup successfully: Unknown
2016-12-06T06:17:57.740Z INFO Service setup successfully: Battery Service
2016-12-06T06:17:57.743Z INFO Service setup successfully: Unknown
2016-12-06T06:17:57.896Z INFO Service setup successfully: OAD Service
2016-12-06T06:17:57.926Z INFO Service setup successfully: Serial Transport Service
2016-12-06T06:17:57.926Z INFO All services have been setup!
Connected!

2016-12-06T06:17:57.957Z INFO Char read success(2a27): 2A
Programming device firmware: 987bf3592ae0
2016-12-06T06:17:58.000Z INFO Begin update called
2016-12-06T06:17:58.031Z INFO Char read success(2a26): 201607260001 Img-B
2016-12-06T06:17:58.031Z INFO Comparing firmware versions: Bundle version (201611070000), Bean version (201607260001)
2016-12-06T06:17:58.033Z INFO Starting FW update for device lupyuen2(987bf3592ae0)
2016-12-06T06:17:58.034Z INFO Begin FW @ 1481005078
2016-12-06T06:17:58.037Z INFO Triggered a notification on Identify char
2016-12-06T06:17:58.128Z INFO Offering image: 201611070000_b_BeanPlus_imgB_large
2016-12-06T06:17:58.151Z INFO REJECTED IMAGE: 201611070000_b_BeanPlus_imgB_large
2016-12-06T06:17:58.214Z INFO Offering image: 201611070000_c_BeanPlusSmallImgA
2016-12-06T06:17:58.241Z INFO ACCEPTED IMAGE: 201611070000_c_BeanPlusSmallImgA
2016-12-06T06:17:58.241Z INFO Got request for the first BLOCK of FW
2016-12-06T06:17:58.243Z INFO Total blocks: 5759
2016-12-06T06:17:58.244Z INFO FW file size: 92160
2016-12-06T06:17:58.247Z INFO Starting step #1!
2016-12-06T06:17:58.247Z INFO No longer scanning...
2016-12-06T06:17:58.249Z INFO Got request for FW block 0
2016-12-06T06:18:00.836Z INFO Got request for FW block 512
2016-12-06T06:18:03.507Z INFO Got request for FW block 1024
2016-12-06T06:18:06.087Z INFO Got request for FW block 1536
2016-12-06T06:18:08.696Z INFO Got request for FW block 2048
2016-12-06T06:18:11.277Z INFO Got request for FW block 2560
2016-12-06T06:18:13.886Z INFO Got request for FW block 3072
2016-12-06T06:18:16.468Z INFO Got request for FW block 3584
2016-12-06T06:18:19.047Z INFO Got request for FW block 4096
2016-12-06T06:18:21.628Z INFO Got request for FW block 4608
2016-12-06T06:18:24.207Z INFO Got request for FW block 5120
2016-12-06T06:18:26.817Z INFO Got request for FW block 5632
2016-12-06T06:18:27.417Z INFO Last block Sent
2016-12-06T06:18:27.417Z INFO Sent 5759 in 29 seconds
2016-12-06T06:18:27.420Z INFO Starting to scan...
2016-12-06T06:18:27.423Z INFO Setting scan timeout: 30 seconds
2016-12-06T06:18:27.423Z INFO Waiting for device to reset: lupyuen2(987bf3592ae0)
2016-12-06T06:18:29.246Z INFO Checking if device is in progress...
2016-12-06T06:18:29.246Z INFO Current device in progress: Bean+(987bf3592ae0)
2016-12-06T06:18:29.249Z INFO Questionable device: Bean+(987bf3592ae0)
2016-12-06T06:18:29.273Z INFO Checking if device is in progress...
2016-12-06T06:18:29.274Z INFO Current device in progress: Bean+(987bf3592ae0)
2016-12-06T06:18:29.276Z INFO Questionable device: Bean+(987bf3592ae0)
2016-12-06T06:18:29.299Z INFO Checking if device is in progress...
2016-12-06T06:18:29.299Z INFO Current device in progress: Bean+(987bf3592ae0)
2016-12-06T06:18:29.302Z INFO Questionable device: Bean+(987bf3592ae0)
2016-12-06T06:18:29.320Z INFO Checking if device is in progress...
2016-12-06T06:18:29.321Z INFO Current device in progress: Bean+(987bf3592ae0)
2016-12-06T06:18:29.322Z INFO Questionable device: Bean+(987bf3592ae0)
2016-12-06T06:18:29.341Z INFO Checking if device is in progress...
2016-12-06T06:18:29.342Z INFO Current device in progress: Bean+(987bf3592ae0)
2016-12-06T06:18:29.343Z INFO Questionable device: Bean+(987bf3592ae0)
2016-12-06T06:18:29.468Z INFO Checking if device is in progress...
2016-12-06T06:18:29.468Z INFO Current device in progress: Bean+(987bf3592ae0)
2016-12-06T06:18:29.470Z INFO Questionable device: Bean+(987bf3592ae0)
2016-12-06T06:18:29.471Z INFO Connecting to device: Bean+
2016-12-06T06:18:29.495Z INFO Looking up services for device: Bean+
2016-12-06T06:18:29.906Z INFO Found service: OAD Service / f000ffc004514000b000000000000000
2016-12-06T06:18:29.907Z INFO Found service: Generic Access / 1800
2016-12-06T06:18:29.910Z INFO Found service: Generic Attribute / 1801
2016-12-06T06:18:29.911Z INFO Found service: Device Information / 180a
2016-12-06T06:18:29.912Z INFO Service setup successfully: Generic Access
2016-12-06T06:18:29.913Z INFO Service setup successfully: Generic Attribute
2016-12-06T06:18:29.914Z INFO Setting up IDENTIFY and BLOCK notifications
2016-12-06T06:18:29.915Z INFO Service setup successfully: Device Information
2016-12-06T06:18:30.026Z INFO Service setup successfully: OAD Service
2016-12-06T06:18:30.027Z INFO All services have been setup!
2016-12-06T06:18:30.030Z INFO Continue update called
2016-12-06T06:18:30.056Z INFO Char read success(2a26): 20161107 OAD Img A
2016-12-06T06:18:30.057Z INFO Comparing firmware versions: Bundle version (201611070000), Bean version (20161107)
2016-12-06T06:18:30.062Z INFO Continuing FW update for device Bean+(987bf3592ae0)
2016-12-06T06:18:30.063Z INFO Triggered a notification on Identify char
2016-12-06T06:18:30.087Z INFO Offering image: 201611070000_b_BeanPlus_imgB_large
2016-12-06T06:18:30.116Z INFO ACCEPTED IMAGE: 201611070000_b_BeanPlus_imgB_large
2016-12-06T06:18:30.117Z INFO Got request for the first BLOCK of FW
2016-12-06T06:18:30.120Z INFO Total blocks: 10111
2016-12-06T06:18:30.122Z INFO FW file size: 161792
2016-12-06T06:18:30.123Z INFO Starting step #2!
2016-12-06T06:18:30.124Z INFO No longer scanning...
2016-12-06T06:18:30.125Z INFO Got request for FW block 0
2016-12-06T06:18:32.262Z INFO Got request for FW block 512
2016-12-06T06:18:34.408Z INFO Got request for FW block 1024
2016-12-06T06:18:36.566Z INFO Got request for FW block 1536
2016-12-06T06:18:38.683Z INFO Got request for FW block 2048
2016-12-06T06:18:40.797Z INFO Got request for FW block 2560
2016-12-06T06:18:42.926Z INFO Got request for FW block 3072
2016-12-06T06:18:45.043Z INFO Got request for FW block 3584
2016-12-06T06:18:47.172Z INFO Got request for FW block 4096
2016-12-06T06:18:49.316Z INFO Got request for FW block 4608
2016-12-06T06:18:51.448Z INFO Got request for FW block 5120
2016-12-06T06:18:53.577Z INFO Got request for FW block 5632
2016-12-06T06:18:55.723Z INFO Got request for FW block 6144
2016-12-06T06:18:57.825Z INFO Got request for FW block 6656
2016-12-06T06:18:59.983Z INFO Got request for FW block 7168
2016-12-06T06:19:02.143Z INFO Got request for FW block 7680
2016-12-06T06:19:04.303Z INFO Got request for FW block 8192
2016-12-06T06:19:06.448Z INFO Got request for FW block 8704
2016-12-06T06:19:08.563Z INFO Got request for FW block 9216
2016-12-06T06:19:10.663Z INFO Got request for FW block 9728
2016-12-06T06:19:12.208Z INFO Last block Sent
2016-12-06T06:19:12.209Z INFO Sent 10111 in 42 seconds
2016-12-06T06:19:12.210Z INFO Starting to scan...
2016-12-06T06:19:12.213Z INFO Setting scan timeout: 30 seconds
2016-12-06T06:19:12.214Z INFO Waiting for device to reset: Bean+(987bf3592ae0)
2016-12-06T06:19:13.574Z INFO Checking if device is in progress...
2016-12-06T06:19:13.575Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.577Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.596Z INFO Checking if device is in progress...
2016-12-06T06:19:13.597Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.604Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.617Z INFO Checking if device is in progress...
2016-12-06T06:19:13.618Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.619Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.640Z INFO Checking if device is in progress...
2016-12-06T06:19:13.641Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.641Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.661Z INFO Checking if device is in progress...
2016-12-06T06:19:13.662Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.663Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.692Z INFO Checking if device is in progress...
2016-12-06T06:19:13.692Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.694Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.722Z INFO Checking if device is in progress...
2016-12-06T06:19:13.722Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.724Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.749Z INFO Checking if device is in progress...
2016-12-06T06:19:13.749Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.751Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.774Z INFO Checking if device is in progress...
2016-12-06T06:19:13.774Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.776Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.822Z INFO Checking if device is in progress...
2016-12-06T06:19:13.822Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.824Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.850Z INFO Checking if device is in progress...
2016-12-06T06:19:13.850Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.853Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.872Z INFO Checking if device is in progress...
2016-12-06T06:19:13.872Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.874Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.915Z INFO Checking if device is in progress...
2016-12-06T06:19:13.915Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.917Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.964Z INFO Checking if device is in progress...
2016-12-06T06:19:13.964Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:13.966Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.009Z INFO Checking if device is in progress...
2016-12-06T06:19:14.009Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.011Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.029Z INFO Checking if device is in progress...
2016-12-06T06:19:14.029Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.030Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.080Z INFO Checking if device is in progress...
2016-12-06T06:19:14.080Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.082Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.150Z INFO Checking if device is in progress...
2016-12-06T06:19:14.150Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.152Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.180Z INFO Checking if device is in progress...
2016-12-06T06:19:14.180Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.182Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.201Z INFO Checking if device is in progress...
2016-12-06T06:19:14.201Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.203Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.261Z INFO Checking if device is in progress...
2016-12-06T06:19:14.261Z INFO Current device in progress: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.263Z INFO Questionable device: lupyuen2(987bf3592ae0)
2016-12-06T06:19:14.263Z INFO Connecting to device: lupyuen2
2016-12-06T06:19:14.284Z INFO Looking up services for device: lupyuen2
2016-12-06T06:19:15.373Z INFO Found service: OAD Service / f000ffc004514000b000000000000000
2016-12-06T06:19:15.373Z INFO Found service: Generic Access / 1800
2016-12-06T06:19:15.375Z INFO Found service: Generic Attribute / 1801
2016-12-06T06:19:15.376Z INFO Found service: Device Information / 180a
2016-12-06T06:19:15.378Z INFO Found service: Serial Transport Service / a495ff10c5b14b44b5121370f02d74de
2016-12-06T06:19:15.379Z INFO Found service: Unknown / a495ff20c5b14b44b5121370f02d74de
2016-12-06T06:19:15.379Z INFO Found service: Battery Service / 180f
2016-12-06T06:19:15.380Z INFO Found service: Scan Parameters / 1813
2016-12-06T06:19:15.381Z INFO Found service: Human Interface Device / 1812
2016-12-06T06:19:15.384Z INFO Found service: Unknown / 03b80e5aede84b33a7516ce34ec4c700
2016-12-06T06:19:15.387Z INFO Service setup successfully: Generic Access
2016-12-06T06:19:15.387Z INFO Service setup successfully: Generic Attribute
2016-12-06T06:19:15.389Z INFO Service setup successfully: Human Interface Device
2016-12-06T06:19:15.390Z INFO Service setup successfully: Scan Parameters
2016-12-06T06:19:15.390Z INFO Setting up IDENTIFY and BLOCK notifications
2016-12-06T06:19:15.391Z INFO Service setup successfully: Device Information
2016-12-06T06:19:15.391Z INFO Setting up SERIAL notifications
2016-12-06T06:19:15.392Z INFO Service setup successfully: Unknown
2016-12-06T06:19:15.392Z INFO Service setup successfully: Battery Service
2016-12-06T06:19:15.393Z INFO Service setup successfully: Unknown
2016-12-06T06:19:15.538Z INFO Service setup successfully: OAD Service
2016-12-06T06:19:15.568Z INFO Service setup successfully: Serial Transport Service
2016-12-06T06:19:15.568Z INFO All services have been setup!
2016-12-06T06:19:15.570Z INFO Continue update called
2016-12-06T06:19:15.598Z INFO Char read success(2a26): 201611070000 Img-B
2016-12-06T06:19:15.598Z INFO Comparing firmware versions: Bundle version (201611070000), Bean version (201611070000)
2016-12-06T06:19:15.600Z INFO Versions are the same, no update needed
2016-12-06T06:19:15.601Z INFO FW update COMPLETED for lupyuen2(987bf3592ae0)
2016-12-06T06:19:15.603Z INFO FW update process took 78 seconds

Command completed.

Quitting gracefully...
2016-12-06T06:19:15.606Z INFO No longer scanning...
2016-12-06T06:19:15.608Z INFO OAD State Machine reset!
2016-12-06T06:19:15.613Z INFO Device disconnect success (lupyuen2(987bf3592ae0))
2016-12-06T06:19:15.613Z INFO All devices have disconnected
Done.
```


****************************************************************************
# Compiling and uploading an Arduino SIGFOX sketch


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

send-light-level.ino

C:\Program Files (x86)\Arduino\hardware\LightBlue-Bean\avr\libraries\SoftwareSerial

<img src="https://github.com/UnaBiz/media/blob/master/unabiz-arduino/arduino-ide-bean.png" width="500">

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
# Serial receive issue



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


