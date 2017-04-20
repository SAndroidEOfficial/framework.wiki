> NOTE: You may find the full source code of this application [here](https://github.com/SAndroidEOfficial/sandroide-service)

# Introduction

This tutorial explains how to use Sandroide from an Android Service, to perform background work. 

---

## Requirements

1. An Android smartphone
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/download/v0.6-beta/sandroide-bin-v0.6-beta.zip): download and extract the zip file
1. Basic [programming knowledge of Android applications](http://developer.android.com)

---

## Prepare your app for SAndroidE

Some steps are common to all SAndroidE based projects. Please follow our [Prepare your app for SAndroidE guide](https://github.com/SAndroidEOfficial/framework/wiki/Preparing-your-app-for-SAndroidE) before proceeding with next steps.

---

## Sandroide from a Service

Using Sandroide from a Service is as easy as:

1.creating our Service class inheriting from IntentService

```
public class SandroideExampleService extends IntentService implements BeaconConsumer {
```
Here we also implement BeaconConsumer interface because we want our service to deal with beacons too, but this is not mandatory if you don't want to use them.

2.define Sandroide objects, like BLEButton or BLEGeneralIO as class variables

```
    BLEGeneralIO nanoButton;
    BLEGeneralIO nanoLed;
    BLEGeneralIO nanoTrimmer;
    BLEButton mButton1;
    BLEButton mButton2;
    BLEGeneralIO arduinoButton, arduinoLed, raspALed, raspAButton, raspBLed, raspBButton;
```
3.define altbeacons objects, which we will use to listen for nearby beacons

```
    private BeaconManager beaconManager;
    private BackgroundPowerSaver backgroundPowerSaver;
```

4.Override the *OnHandleIntent* method and call the initBLE method to initialize Sandroide:

```
    @Override
    protected void onHandleIntent(Intent i)
    {
        // remember that services need explicit call to *initBle*
        BLEContext.initBLE(this.getApplicationContext());
        
        // and then use sandroide as usual
        nanoLed = (BLEGeneralIO) BLEContext.findViewById("nano_rbs_general_io_28");
        if (nanoLed!=null) {
            nanoLed.setOnGeneralIOEventListener(new BLEOnGeneralIOEventListener() {
        ...
        ...


```
> NOTE: *initBle* function call is mandatory to enable Sandroide from services. When using Sandroide from activities instead, this is not needed, because the *initBle* method is automatically invoked when inheriting from SandroideBaseActivity.

5.To initialize beacons, install of calling *BeaconManager.getInstanceForApplication(this)* directly, we need to use the *beaconmanager* from the SandroideApplication class, in order to create one beaconmanager per application:

```
        beaconManager = SandroideApplication.beaconManager;
        try {
            // load tagged beacons from shared preferences
            BeaconTags.getInstance().load(this);
        } catch (JSONException e) {
            e.printStackTrace();
        }

        BeaconTags.getInstance().initLayouts(beaconManager,"near");
        BeaconTags.getInstance().initLayouts(beaconManager,"cyan");
        BeaconTags.getInstance().initLayouts(beaconManager,"ice");
        backgroundPowerSaver = new BackgroundPowerSaver(this);

        beaconManager.setBackgroundBetweenScanPeriod(30000l);
        beaconManager.setForegroundBetweenScanPeriod(2000l);
        beaconManager.bind(this);
```
6.and define our service *while* loop

```
        while(true)
        {
            Log.i("PROVA SERVICE", "Evento n."+n++);
            try {
                Thread.sleep(10000);
            }
            catch (InterruptedException e)
            { }
        }
```
6.If you are using beacons, don't forget to implement the *onBeaconServiceConnect* method:

```
    @Override
    public void onBeaconServiceConnect() {

        BeaconTags.getInstance().clearNotifiers(beaconManager);

        BeaconTags.getInstance().addRangeNotifierForTag(beaconManager, "near", new TagRangeNotifier() {
            @Override
            public void onTaggedBeaconReceived(BeaconMsgBase b) {
                Log.i(TAG, String.format("NEAR Beacon in range for tag:%s, key:%s, ids:%s","near", b.getParserSimpleClassname(), b.getIdentifiers().toString()));

                BeaconMsgBase beac = new BeaconMsgNearable(b).parse();
                if (beac!=null) {
                    Log.i(TAG, String.format("Found my nearable: %s",beac.toString()));
                } else {
                    Log.e(TAG, String.format("This is not a nearable message: %s",b.getKeyIdentifier()));
                }
            }
        });
        BeaconTags.getInstance().addRangeNotifierForTag(beaconManager, "cyan", new TagRangeNotifier() {
            @Override
            public void onTaggedBeaconReceived(BeaconMsgBase b) {
                Log.i(TAG, String.format("CYAN Beacon in range for tag:%s, key:%s, ids:%s","cyan", b.getParserSimpleClassname(), b.getIdentifiers().toString()));

                BeaconMsgBase beac = new BeaconMsgNearable(b).parse();
                if (beac!=null) {
                    Log.i(TAG, String.format("Found my nearable: %s",beac.toString()));
                } else {
                    Log.e(TAG, String.format("This is not a nearable message: %s",b.getKeyIdentifier()));
                }
            }
        });
    }
```
7.Before launching the app, add service inside the application tag of your manifest file:

```
        <service android:name=".SandroideExampleService"/>
```

8.and don't forget to declare the activity to tag your beacons to your manifest, as well as define a button or other UI element to start it, as described in our [beacons tutorial](https://github.com/SAndroidEOfficial/framework/wiki/Using-Beacons-in-SAndroidE):
```
        <activity android:name="it.unibs.sandroide.lib.beacon.ui.BeaconTagActivity"
            android:label="Beacon Tagging">
        </activity>
```
