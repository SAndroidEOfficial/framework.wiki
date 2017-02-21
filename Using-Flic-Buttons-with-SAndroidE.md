# Introduction

> NOTE: This tutorial should be tested and confirmed with [Beta 0.4 version here](https://github.com/SAndroidEOfficial/framework/releases/tag/v0.4-beta-gio). When tutorial will be fixed and Beta 0.4 confirmed to be ok, the changes from branch *gio* should be merged to *master* branch. Then a new release named *v0.4-beta* @ master branch should be created and the old tag *v0.4-beta-gio* may then be removed

SAndroidE allows your app to easily detect and react to Flic Buttons click.

Using a Flic button is as easy as:

* detecting and assigning it a name, using the dedicated *Grab Flic Button* in the Flasher app
* using it by following the [MainActivityFlic example application](https://github.com/SAndroidEOfficial/framework/blob/gio/app/src/main/java/it/unibs/sandroide/test/MainActivityFlic.java)

---

## Requirements

1. A smartphone supporting Bluetooth 4.0-4.1 (aka Bluetooth Smart)
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/download/v0.4-beta-gio/sandroide-bin-v0.4-beta.zip): download and exctract the zip file
> NOTE: This tutorial should be tested and confirmed with version 0.4 (Beta)!
1. Basic [programming knowledge of Android applications](http://developer.android.com)
1. [Flic buttons](https://flic.io/)

---

## Detecting flic

As written in the [Getting Started](https://github.com/SAndroidEOfficial/framework/wiki/01-Getting-Started#user-content-app-development), the first step of any SAndroidE-based project, is always to create a new project and include the SAndroidE library.
Then we need to assign each flic button a name. We can do it by starting the Flasher application. 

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

## Using Flic buttons within our SAndroidE app

Using a Flic button is exactly as using any other type of button in SAndroidE.


1.First we define them within our activity class

```
public class MainActivityFlic extends SandroideBaseActivity {
    private static final String TAG = "MainActivityFlic";

    BLEButton mButton1;
    BLEButton mButton2;
```

2.Then in the OnCreate's method, we bound the listener to the buttons objects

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

3.You will have to change in a proper way the activity_main.xml as well. You can do that by copying the following code:

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:orientation="vertical">

    <TextView
        android:id="@+id/textView"
        android:text="@string/hello_world"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

</LinearLayout>
```

As you can see using Flic Buttons is really easy. You can find the full source code within our [examples](https://github.com/SAndroidEOfficial/framework/blob/gio/app/src/main/java/it/unibs/sandroide/test/MainActivityFlic.java)
