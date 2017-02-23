# Introduction

SAndroidE allows your app to easily interact with RedBear Nano device.


For any issue related with your Android code, you may access example sources used in this tutorial here: [MainActivityNano.java](https://github.com/SAndroidEOfficial/framework/blob/master/app/src/main/java/it/unibs/sandroide/test/MainActivityNano.java), [activity_nano.xml](https://github.com/SAndroidEOfficial/framework/blob/master/app/src/main/res/layout/activity_nano.xml), [AndroidManifest.xml](https://github.com/SAndroidEOfficial/framework/blob/master/app/src/main/AndroidManifest.xml)

---

## Requirements

1. A smartphone supporting Bluetooth 4.0-4.1 (aka Bluetooth Smart)
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/latest): download and extract the zip file
1. Basic [programming knowledge of Android applications](http://developer.android.com)
1. A [Nano device](http://redbearlab.com/blenano/) complete with its MK20 USB dongle

---
### Flashing the Nano

To flash the Nano you should:

1. connect the Nano to the provided MK20 USB dongle
1. connect the USB dongle to your PC using a female-male usb cable, like the one in the picture below
1. When a new drive named MBED appears in your Explorer, just save the [Sandroide compatible Nano firmware](https://raw.githubusercontent.com/SAndroidEOfficial/sandroide-redbear-nano/master/BLE_RedBearNano-SAndroidE.hex) into your new drive. 
1. After flashing the nano will automatically restart and will be ready for use from your smartphone

If you want to see or modify the source code of firmware attached above, import [these published sources](https://developer.mbed.org/users/giowild/code/BLE_RedBearNano-SAndroidE/) into your own mbed developer portal account, by clicking the *Import into compiler* button.

---

### Detecting Nano device

To use the Nano device in your application, you should first give it a name, by using the *Flasher app*. 

Just copy all xml files contained within the [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/latest) and the *Flasher* app into the root of your smartphone device. 

Then click on the flasher app, using the Smartphone File Explorer, to install it.

After installation, you can run the Flasher app and click con 


