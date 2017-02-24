> NOTE: You may find the full source of this application [here](https://github.com/SAndroidEOfficial/sandroide-flic)

# Introduction

SAndroidE allows your app to easily detect and react to Flic Buttons click.

Using a Flic button is as easy as:

* detecting and assigning it a name, using the dedicated *Grab Flic Button* in the Flasher app
* using it by following the [Flic example application](https://github.com/SAndroidEOfficial/sandroide-flic)

---

## Requirements

1. A smartphone supporting Bluetooth 4.0-4.1 (aka Bluetooth Smart)
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/latest): download and extract the zip file
1. Basic [programming knowledge of Android applications](http://developer.android.com)
1. [Flic buttons](https://flic.io/)

---

## Prepare your app for SAndroidE

Some steps are common to all SAndroidE based projects. Please follow our [Prepare your app for SAndroidE guide](https://github.com/SAndroidEOfficial/framework/wiki/Preparing-your-app-for-SAndroidE) before proceeding with next steps.

---

## Detecting flic buttons

To use flic buttons we need first to assign them a name. We can do it by starting the Flasher application. 

![Starting the flasher app](images/TutorialFlic/flic-begin.jpg)

If the message *Flic app is not installed* appears, then we need to download the [Flic app](https://play.google.com/store/apps/details?id=io.flic.app) from Shortcut Labs from the Google Play Store. When installed, just restart the app again and the message should have been disapperead.
If this is the case, then just click on the *Grab Flic* and select the desired Flic to connect. It is important to add the Flics by using this App before being able of successfully use them in the SAndroidE App.

![Grabbing flic](images/TutorialFlic/flic-grab.jpg)

After selection, we give our Flic a name and confirm. We repeat the process for two flic buttons and name them *white* and *cyan*. 

![Assign the name](images/TutorialFlic/flic-name.jpg)

To be sure everything is ok, we check the stored resources.

![Show stored resources](images/TutorialFlic/flic-resources.jpg)

As you can see 2 resources of type ble_button are created, named  *white_flicbutton* and *cyan_flicbutton*. The suffix *_flicbutton* is automatically added by SAndroidE to our input.

---


## Writing the Android Application

After creating a new Android project, and selecting the API 19 as minimum supported SDK (this must be the same as the minimum-sdk supported by the SAndroidE library), we need to:

1. copy the *SAndroidE.aar* file from the *Sandroide zip binary package* into the *libs* folder of the application
1. modify the [build.gradle](https://github.com/SAndroidEOfficial/sandroide-flic/blob/master/example-app/app/build.gradle) file by adding lines to include the SAndroidE library when compiling
1. modify the [AndroidManifest.xml](https://github.com/SAndroidEOfficial/sandroide-flic/blob/master/example-app/app/src/main/AndroidManifest.xml) by adding the attribute *android:name="it.unibs.sandroide.lib.activities.SandroideApplication"* to the application tag.
1. create a [layout file](https://github.com/SAndroidEOfficial/sandroide-flic/blob/master/example-app/app/src/main/res/layout/activity_main.xml) which includes the User interface for our application
1. create the [activity](https://github.com/SAndroidEOfficial/sandroide-flic/blob/master/example-app/app/src/main/java/com/example/giova/flic/MainActivity.java) containing the logic of our app.


### The Activity file

As you can see from the [example activity](https://github.com/SAndroidEOfficial/sandroide-flic/blob/master/example-app/app/src/main/java/com/example/giova/flic/MainActivity.java), it must inherit from *SandroideBaseActivity* in order to let SAndroidE execute some tasks like initialization and checking that Android permissions have been correctly granted from the user.

1.First, we define some class variables to handle Sandroide Buttons:

```
public class MainActivityFlic extends SandroideBaseActivity {
    private static final String TAG = "MainActivityFlic";

    BLEButton mButton1;
    BLEButton mButton2;
```

2.Then in the OnCreate's method, we connect SAndroidE buttons using the identifiers given with the *Flasher* application and create a listener implementing its logic

```
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_flic);

        mButton2 = (BLEButton) BLEContext.findViewById("cyan_flicbutton");
        if (mButton2 != null) {
            mButton2.setOnClickListener(new BLEOnClickListener() {
                @Override
                public void onClick(BLEItem bleItem) {
                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            TextView tv = (TextView) findViewById(R.id.textView);
                            tv.setText("clickedddddd cyan");
                        }
                    });
                }
            });
        }

        mButton1 = (BLEButton) BLEContext.findViewById("white_flicbutton");
        if (mButton1 != null) {
            mButton1.setOnClickListener(new BLEOnClickListener() {
                @Override
                public void onClick(BLEItem bleItem) {
                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            TextView tv = (TextView) findViewById(R.id.textView);
                            tv.setText("clickedddddd white");
                        }
                    });
                }
            });
        }
    }
}
```

As you can see using Flic Buttons is really easy. You can find the full source code within our [example application](https://github.com/SAndroidEOfficial/sandroide-flic/)
