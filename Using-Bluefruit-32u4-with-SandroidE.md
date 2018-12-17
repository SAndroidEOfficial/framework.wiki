> NOTE: Code in this page applies to Sandroide v0.8 and later.
> NOTE: You may find the full source of this application [here](https://github.com/SAndroidEOfficial/sandroide-adafruit-bluefruit)

# Introduction

SAndroidE allows your app to interact with Adafruit Bluefruit device from Android.

In this tutorial we will see how to manage a button, a led and a trimmer connected to Bluefruit pins.
The logic is very simple: the analog value of the trimmer must be displayed on the application's UI, while the led must light on when the button is clicked.

![Adafruit tutorial](images/TutorialAdafruit/intro.jpg)


For any issue related with your Android code, you may access the [example app sources](https://github.com/SAndroidEOfficial/sandroide-adafruit-bluefruit/tree/master/example-app)

---

## Requirements

1. A smartphone supporting Bluetooth 4.0-4.1 (aka Bluetooth Smart)
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html) to develop Android application
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/latest): download and extract the zip file
1. Basic [programming knowledge of Android applications](http://developer.android.com)
1. An [Adafruit Bluefruit 32u4](https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/overview)
1. A Male-Female USB cable to flash the Nano and powering it on
1. Arduino IDE to program the Adafruit

---

### Mount the circuit

First of all, you should mount the circuit as illustrated in previous section. Please connect:

* Led anode to pin 3 (will be used as digital input)
* Wire or Push button with resistor to pin 12 (will be used as digital output)
* Trimmer to pin 9 (will be used as analog input)

For convenience the Adafruit pinout is reported here:

![Adafruit Bluefruit pinout 32u4](https://cdn-learn.adafruit.com/assets/assets/000/046/242/original/adafruit_products_Feather_32u4_Bluefruit_v2.3-1.png)

---

## Prepare your app for SAndroidE

Some steps are common to all SAndroidE based projects. Please follow our [Prepare your app for SAndroidE guide](https://github.com/SAndroidEOfficial/framework/wiki/Preparing-your-app-for-SAndroidE) before proceeding with next steps.

---
## Flashing the Adafruit

To flash the Adafruit you should:

1. Connect the Adafruit to your PC using the micro USB cable
1. Install Arduino and the necessary *Adafruit AVR Boards* package as illustrated [here](https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/setup)
1. Start Arduino and use the empty Sandroide example sketch available at [https://github.com/SAndroidEOfficial/sandroide-adafruit-bluefruit/tree/master/sketch-adafruit](https://github.com/SAndroidEOfficial/sandroide-adafruit-bluefruit/tree/master/sketch-adafruit). As you can see the sketch comes with *BluefruitConfig.h* and *Sandroide.h*
1. In the main ".ino file" the *Sandroide.h* library must be included and instructions *setupSandroide* and *loopSandroide* must be added to Arduino functions *setup* and *loop* respectively, as written below
1. Add your own extra code in the *setup* and *loop* functions as usual
1. Run the sketch

```
#include "Sandroide.h"
void setup() {
  // your code here ..
  setupSandroide(false);  // true to enable debug/logging on serial port
  // .. or here
}

void loop() {
  // your code here ..
  loopSandroide();
  // .. or here
}
```

> WARNING: Please note that you should note use *delay* functions when using Sandroide, because you will interfere with Sandroide normal execution. You can instead use interrupts and regular *millis* or *micros* functions for timing purposes.

---

## Detecting Adafruit device

To use the Adafruit device in your application, you should first give it a name, by using the *Flasher app*. 

Just copy all xml files contained within the [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/latest) and the *Flasher* app into the root of your smartphone device. 

Then click on the flasher app, using the Smartphone File Explorer, to install it.

After installation, you can run the Flasher app and search for bluetooth devices nearby by clicking the *Scan for Discoverable devices* button. A device of type *Adafruit Bluefruit LE* should appear in the list. 

![device list](images/TutorialAdafruit/detection1.jpg)

Then we wait for the Bluetooth characteristic named *Nordic UART Service* to show up and then click on the *Store attribute button*.

![adafruit device selected](images/TutorialAdafruit/detection2.jpg)

We assign our device the name *blue*.

![device naming](images/TutorialAdafruit/detection3.jpg)

After that, on the main menu we click on the *Show Stored Resources*, to see the exact resource identifiers given by SAndroidE to each pin. 

![stored resources](images/TutorialAdafruit/detection4.jpg)

**These identifiers will be required when writing our application.**

## Writing the Android Application

### The Layout file

The layout file, that is the file containing the application User Interface, is very simple. It contains only some *TextView* to show the analog value of the Trimmer and the states of Button and Led.

You can find the source code [here](https://github.com/SAndroidEOfficial/sandroide-adafruit-bluefruit/blob/master/example-app/app/src/main/res/layout/activity_main.xml)


### The Activity file

As you can see from the [example activity](https://github.com/SAndroidEOfficial/sandroide-adafruit-bluefruit/blob/master/example-app/app/src/main/java/it/unibs/adafruitbluefruit/MainActivity.java), it must inherit from *SandroideBaseActivity* in order to let SAndroidE execute some tasks like initialization and checking that Android permissions have been correctly granted from the user.

Some class variables related to *SAndroidE* must be defined:

```
    SandroideDevice bluefruitDev;
    SandroidePin pinTrimmer, pinInput, pinOutput;
```

Then we connect the Bluefruit using the resource identifier given by the flasher application. 


```
        bluefruitDev = ((SandroideDevice) BLEContext.findViewById("blue_sandroide_device"));

        if (bluefruitDev !=null) {

            bluefruitDev.setOnDeviceConnected(new SandroideDevice.OnDeviceConnectedListener() {
                @Override
                public void onEvent(SandroideDevice device) {
                    Log.i(TAG,"OK, Bluefruit connected");
                }
            });
```

To finish, we implement the logic for each pin. 

```
pinInput = new SandroidePin().setDevice(bluefruitDev, 12)
  .setMode(SandroidePin.PIN_MODE_DIGITAL_INPUT)
  .setOnValueReceived(new SandroidePin.OnValueReceivedListener() {
      @Override
      public void onEvent(final Object newValue, Object oldValue) {
          // new value contains a boolean because the pin is defined as digital
          pinOutput.setValue(newValue);
          Log.d(TAG, "button-state-changed: " + newValue);
          runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                tvButton.setText(newValue.toString());
                            }
                        }
          );
      }
  });

pinOutput = new SandroidePin().setDevice(bluefruitDev, 3)
  .setMode(SandroidePin.PIN_MODE_DIGITAL_OUTPUT)
  .setOnValueReceived(new SandroidePin.OnValueReceivedListener() {
      @Override
      public void onEvent(final Object newValue, Object oldValue) {
          // new value contains a float ranging from 0 to 1
          // which is the percentage of the analog pin value
          Log.d(TAG, "led-state-changed: " + newValue);
          runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                tvLed.setText(newValue.toString());
                            }
                        }
          );
      }
  });

pinTrimmer = new SandroidePin().setDevice(bluefruitDev, 9)
  .setMode(SandroidePin.PIN_MODE_ANALOG_INPUT)
  .setDeltaThreshold(10)
  .setSamplingInterval(100)
  .setOnValueReceived(new SandroidePin.OnValueReceivedListener() {
      @Override
      public void onEvent(final Object newValue, Object oldValue) {
          // new value contains a number from 0 to 1023

          Log.d(TAG, "trimmer-value-changed: " + newValue);
          runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                tvTrimmer.setText(newValue.toString());
                            }
                        }
          );
      }
  });
```
At last, we use the *setCustomOnMessageReceived* to define a custom message receiver for the *bluefruitDev* object. This enables the receiving of custom strings, messages, values calculated from custom logic in firwmare. You can define it in this way:
```
 bluefruitDev.setOnDeviceConnected(new SandroideDevice.OnDeviceConnectedListener() {
                @Override
                public void onEvent(SandroideDevice device) {
                    Log.i(TAG, "OK, Bluefruit connected");
                }
            }).setCustomOnMessageReceived(new SandroideDevice.OnMessageReceivedListener() {
                @Override
                public boolean onEvent(byte[] msg) {
                    if (msg.length>0) {
                        byte cmd = msg[0]; // first byte identifies type of command
                        switch(cmd) {
                            case 'W':
                                try {
                                    final String str = new String(msg);
                                    runOnUiThread(new Runnable() {
                                                      @Override
                                                      public void run() {
                                                          tvCustomMessage.setText(str.substring(1));
                                                      }
                                                  }
                                    );
                                    Log.d(TAG,"Extra parameter: "+str.substring(1));
                                }catch(Exception ex){
                                }
                                return false; // if command is custom one, don't go further with default handling
                            default:
                                break;
                        }
                    }

                    return true; // default processing
                }
            });;
```
Custom messages are transmitted by firmware using the *sendCustomMessage* message function. The sent string must begin with a *W* character. Any other bluetooth messages, not begininning with a *W*, such as those to notify pin values, are parsed by Sandroide usual parsing and processing functions, by returning *true* as return value of the custom listener function.

The firmware on the Adafruit side must be enriched as follows to send a custom message:
```
long lastsent=0;
void loop() {
  // your code here ..
  loopSandroide();
  // .. or here

  // example of custom message: send message every five seconds, contaning elapsed time in seconds
  if ((millis()-lastsent)>5000) {
    lastsent = millis();
    uint8_t buf[20];
    int len = sprintf((char *)buf,"W%d",lastsent/1000);
    sendCustomMessage(buf, len);
  }
}
```
The above code, as example, sends every 5 seconds the time to the smartphone.


> NOTE: You may find full source of this activity [here](https://github.com/SAndroidEOfficial/sandroide-adafruit-bluefruit/blob/master/example-app/app/src/main/java/it/unibs/adafruitbluefruit/MainActivity.java)

---

## Running the application

Down below the result of running the application, which behaves as expected.

![sandroide-adafruit-bluefruit](images/TutorialAdafruit/final.jpg)


