# Introduction

Here we would like to build an home automation app, using SAndroidE framework to interact with devices external to the smartphone running the app.

We will use the following Sandroide compatible devices:

* *[CC2541 Mini Development Kit](http://www.ti.com/tool/cc2541dk-mini)* from Texas Instruments
* *[STEVAL-IDB002V1 BLUENRG-DK](http://www.st.com/web/en/catalog/tools/PF259562)* from STMicroElectronics

The goal of the application will be the development of a **temperature control system**. The system will read the environmental temperature provided by the sensor mounted on the ST device, to control an alarm installed on the Texas device. This alarm should play for 9 seconds, unless the user stops it pressing a button mounted on the same Texas device.

![SAndroidEappExample.001.png](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/395433760-SAndroidEappExample.001.png)


## Requirements

1. [CC2541](http://www.ti.com/tool/cc2541dk-mini)and [STEVAL-IDB002V1](http://www.st.com/web/en/catalog/tools/PF259562) devices
1. a smartphone supporting Bluetooth 4.0-4.1 (aka Bluetooth Smart)
1. a micro USB cable to deploy application to your smartphone, or alternatively ADB wifi Android app to deploy over wireless connection
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE framework](https://github.com/SAndroidE/SAndroidE): download the zip file from Github and extract to a directory

# Usage

Implementation consists of three steps:

1. devices firmware flashing (if needed)
1. addressing the external devices we want to interact with, by giving them a unique id
1. implement the desired application logic by developing an Android app which makes use of ids generated before

## Firmware flashing

First step is to flash a [Sandroide compatible firmware](Supported Devices) to each device we would like to use. In this case we flash the firmware provided within respective development kits, given we previously made them [compatible for SAndroidE](Support a new device).

This step may be not needed if you know the firmware provided by the manufacturer is a [supported one](Supported Devices)


Using Android Studio, locate the SAndroidE project folder and open it. Run the *flasher* project on the smartphone used for development.

![Screenshot_2016-10-10-16-48-05.png](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/3349535567-Screenshot_2016-10-10-16-48-05.png)


## Addressing devices

After flashing

Using Android Studio, locate the SAndroidE project folder and open it. Run the *flasher* project on your smartphone used for development.

[immagine flasher]





## App development


Referential information



Sviluppo di un app di esempio dall'inizio alla fine:


1. Riferimento veloce per installare android studio
1. installazione sandroide,
1. uso del flasher per indirizzare i device
1. sviluppo app che usa i device

tale procedura deve essere testata su N-mila pc per evitare bug!!!
