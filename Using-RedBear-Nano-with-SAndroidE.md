# Introduction

SAndroidE allows your app to easily interact with RedBear Nano device.

In this tutorial we will see how to manage a button, a led and a trimmer connected to Nano pins.
The logic is very simple: the analog value of the trimmer must be displayed on the application's UI, while the led must light on when the button is clicked.

![sandroide-nano-circuit](images/TutorialNano/intro.jpg)


For any issue related with your Android code, you may access the [example app sources](https://github.com/SAndroidEOfficial/sandroide-redbear-nano/tree/master/example-app)

---

## Requirements

1. A smartphone supporting Bluetooth 4.0-4.1 (aka Bluetooth Smart)
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/latest): download and extract the zip file
1. Basic [programming knowledge of Android applications](http://developer.android.com)
1. A [Nano device](http://redbearlab.com/blenano/) complete with its MK20 USB dongle
1. A Male-Female USB cable to flash the Nano and powering it on

---
## Flashing the Nano

To flash the Nano you should:

1. connect the Nano to the provided MK20 USB dongle
1. connect the USB dongle to your PC using a female-male usb cable, like the one in the picture below
1. When a new drive named MBED appears in your Explorer, just save the [Sandroide compatible Nano firmware](https://raw.githubusercontent.com/SAndroidEOfficial/sandroide-redbear-nano/master/BLE_RedBearNano-SAndroidE.hex) into your new drive. 
1. After flashing, the nano will automatically restart and will be ready for use from your smartphone

![Flashing Nano](images/TutorialNano/flashing-nano.jpg)


If you want to see or modify the source code of firmware attached above, import [these published sources](https://developer.mbed.org/users/giowild/code/BLE_RedBearNano-SAndroidE/) into your own mbed developer portal account, by clicking the *Import into compiler* button.

---

## Detecting Nano device

To use the Nano device in your application, you should first give it a name, by using the *Flasher app*. 

Just copy all xml files contained within the [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/latest) and the *Flasher* app into the root of your smartphone device. 

Then click on the flasher app, using the Smartphone File Explorer, to install it.

After installation, you can run the Flasher app and search for bluetooth devices nearby by clicking the *Scan for Discoverable devices* button.

![device list](images/TutorialNano/detection1.jpg)

A device of type *MyNano* should appear in the list. 

![nano device selected](images/TutorialNano/detection2.jpg)

We select it and give it simply the name *nano*.

![device naming](images/TutorialNano/detection3.jpg)

By clicking on the *Show Stored Resources* we can see the exact resource identifiers given by SAndroidE to each pin. 

![stored resources](images/TutorialNano/detection4.jpg)

Identifiers of stored resources will be required when writing our application.



## Writing the Android Application

After creating a new Android project, and selecting the API 19 as minimum supported SDK (this must be the same as the minimum-sdk supported by the SAndroidE library), we need to:

1. copy the *SAndroidE.aar* file from the *Sandroide zip binary package* into the *libs* folder of the application
1. modify the [build.gradle](https://github.com/SAndroidEOfficial/sandroide-redbear-nano/blob/master/example-app/app/build.gradle) file by adding lines to include the SAndroidE library when compiling
1. create a [layout file](https://github.com/SAndroidEOfficial/sandroide-redbear-nano/blob/master/example-app/app/src/main/res/layout/activity_main.xml) which includes the User interface for our application
1. modify the [AndroidManifest.xml](https://github.com/SAndroidEOfficial/sandroide-redbear-nano/blob/master/example-app/app/src/main/AndroidManifest.xml) by adding the attribute *android:name="it.unibs.sandroide.lib.activities.SandroideApplication"* to the application tag.
1. create the [activity](https://github.com/SAndroidEOfficial/sandroide-redbear-nano/blob/master/example-app/app/src/main/java/com/example/giova/nano/MainActivity.java) containing the logic of our app.

### The User Interface

For this application we defined some labels to show trimmer value as percentage, as well as the digital state of the button and the led. Our code is defined within the [res/layout/activity_main.xml](https://github.com/SAndroidEOfficial/sandroide-redbear-nano/blob/master/example-app/app/src/main/res/layout/activity_main.xml) file

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:orientation="vertical"
    android:theme="@android:style/Theme.Holo">
    <LinearLayout
        android:orientation="vertical"
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        <LinearLayout
            android:orientation="horizontal"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1">
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:textAppearance="?android:attr/textAppearanceLarge"
                android:text="-1"
                android:textColor="@android:color/black"
                android:id="@+id/tvAnalogValue"
                android:textSize="60sp" />
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:textAppearance="?android:attr/textAppearanceLarge"
                android:text="%FS"
                android:textColor="@android:color/black"
                android:id="@+id/textView"
                android:textSize="60sp" />
        </LinearLayout>
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/tvButtonState"
            android:text="Button not pressed"
            android:textColor="@android:color/black"
            android:textSize="36sp"
            android:layout_weight="1"
            android:textIsSelectable="true" />
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textAppearance="?android:attr/textAppearanceLarge"
            android:text="Led OFF"
            android:id="@+id/tvLedState"
            android:textColor="@android:color/black"
            android:textSize="36sp"
            android:textIsSelectable="true"
            android:layout_weight="1" />
    </LinearLayout>
</LinearLayout>
```

### The Activity file

As you can see from the [example activity](https://github.com/SAndroidEOfficial/sandroide-redbear-nano/blob/master/example-app/app/src/main/java/com/example/giova/nano/MainActivity.java), it must inherit from *SandroideBaseActivity* in order to let SAndroidE execute some tasks like initialization and checking that Android permissions have been correctly granted from the user.

Some class variables related to *SAndroidE* must be defined:

```
    BLEGeneralIO nanoButton;
    BLEGeneralIO nanoLed;
    BLEGeneralIO nanoTrimmer;
```

Then in the *OnCreate* method these variables must be connected to nano pins using the pin identifiers given by the flasher application. 


```
    nanoLed = (BLEGeneralIO) BLEContext.findViewById("nano_rbs_general_io_28");
    nanoButton = (BLEGeneralIO) BLEContext.findViewById("nano_rbs_general_io_15");
    nanoTrimmer = (BLEGeneralIO) BLEContext.findViewById("nano_rbs_general_io_4");
```

To finish, we implement the logic for each pin always within the *OnCreate* method:

```

        if (nanoTrimmer!=null) {
            nanoTrimmer.setOnGeneralIOEventListener(new BLEOnGeneralIOEventListener() {
                @Override
                public void onBoardInitEnded() {
                    nanoTrimmer.setStatus(BLEGeneralIO.GENERAL_IO_AI);
                }

                @Override
                public void onDigitalInputValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onAnalogValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {
                    Log.d(TAG, "analog value changing: " + bleGeneralIOEvent.values[1]);
                    final float val = bleGeneralIOEvent.values[1];
                    runOnUiThread(new Runnable() {
                          @Override
                          public void run() {
                              tvTrimmer.setText("" + Math.round(val * 100) / (float) 100);
                          }
                      }
                    );
                }

                @Override
                public void onDigitalOutputValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onServoValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onPWMValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onGeneralIOStatusChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onSetGeneralIOParameter(BLEGeneralIOEvent bleGeneralIOEvent) {

                }
            });
        }


        if (nanoLed!=null) {
            nanoLed.setOnGeneralIOEventListener(new BLEOnGeneralIOEventListener() {
                @Override
                public void onBoardInitEnded() {
                    nanoLed.setStatus(BLEGeneralIO.GENERAL_IO_DO);
                }

                @Override
                public void onDigitalInputValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {
                }

                @Override
                public void onAnalogValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {
                }

                @Override
                public void onDigitalOutputValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {
                    final float val = bleGeneralIOEvent.values[1];
                    runOnUiThread(new Runnable() {
                          @Override
                          public void run() {
                              tvLed.setText(val == 1 ? "Led ON" : "Led OFF");
                              tvLed.setTextColor(val == 1 ? Color.BLUE : Color.BLACK);
                          }
                      }
                    );
                }

                @Override
                public void onServoValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onPWMValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onGeneralIOStatusChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onSetGeneralIOParameter(BLEGeneralIOEvent bleGeneralIOEvent) {

                }
            });
        }

        if (nanoButton!=null) {
            nanoButton.setOnGeneralIOEventListener(new BLEOnGeneralIOEventListener() {
                @Override
                public void onBoardInitEnded() {
                    nanoButton.setStatus(BLEGeneralIO.GENERAL_IO_DI);
                }

                @Override
                public void onDigitalInputValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {
                    Log.d(TAG, "button pressing: " + bleGeneralIOEvent.values[1]);
                    if (bleGeneralIOEvent.values[1] == 1) {
                        Log.d(TAG, "led: setting HIGH");
                        nanoLed.setDigitalValueHigh(true);
                        runOnUiThread(new Runnable() {
                              @Override
                              public void run() {
                                  tvButton.setText("Button PRESSED");
                                  tvButton.setTextColor(Color.BLUE);
                              }
                          }
                        );
                    } else {
                        Log.d(TAG, "led: setting LOW");
                        nanoLed.setDigitalValueHigh(false);
                        runOnUiThread(new Runnable() {
                              @Override
                              public void run() {
                                  tvButton.setText("Button not pressed");
                                  tvButton.setTextColor(Color.BLACK);
                              }
                          }
                        );
                    }
                }

                @Override
                public void onAnalogValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onDigitalOutputValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onServoValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onPWMValueChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onGeneralIOStatusChanged(BLEGeneralIOEvent bleGeneralIOEvent) {

                }

                @Override
                public void onSetGeneralIOParameter(BLEGeneralIOEvent bleGeneralIOEvent) {

                }
            });
        }
```


---

## Running the application

Down below the result of running the application, which behaves as expected.

![sandroide-nano-circuit](images/TutorialNano/final.jpg)


