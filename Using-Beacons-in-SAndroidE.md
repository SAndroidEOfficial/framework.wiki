*NOTE: This tutorial should be tested and confirmed with [Beta 0.4 version here](https://github.com/SAndroidEOfficial/framework/releases/tag/v0.4-beta-gio). When tutorial will be fixed and Beta 0.4 confirmed to be ok, the changes from branch **gio** should be merged to **master** branch. Then a new release should be named *v0.4-beta* @ master branch should be created. The old tag **v0.4-beta-gio** may then be removed*


SAndroidE supports the use of [BLE Beacons](https://en.wikipedia.org/wiki/Bluetooth_low_energy_beacon) leveraging on the management layer provided by the famous [AltBeacon library](http://altbeacon.org). Currently SAndroidE is compatible with [Estimote](http://estimote.com/) and [Gimbal](http://gimbal.com/) beacons, but it may also detect any beacon transmitting one or more of the following message formats:

* [Eddystone](https://developers.google.com/beacons/eddystone) messages: Eddystone-UID, Eddystone-URL and Eddystone-TLM
* [IBeacon](https://developer.apple.com/ibeacon/)
* [Gimbal](https://www.quora.com/What-is-the-difference-between-Gimbal-and-iBeacon): even if most of this message is encrypted, SAndroidE is still able to distinguish between different devices
* [Nearable Format](http://developer.estimote.com/nearables/build-a-nearables-app/): message format parsing has been taken from [here](https://github.com/sandeepmistry/node-bleacon/blob/master/estimote-sticker/estimote-sticker.js#L53)
* [AltBeacon](http://altbeacon.org/) specification

Depending on the type of beacon device, it can be usually configured to transmit one or more of the above messages, using the vendor-provided dedicated app.

To use beacons in your application you should essentially perform two steps:

* to tag each individual beacon, or better to say *beacon message* with a name of your choice
* to instruct your app to perform some action when that tag is found near the smartphone.

# Using beacons in your application

To detect a Beacon in your SAndroidE application you should:

1. Add a new activity inside of the *application* tag of your *AndroidManifest.xml* file. This activity named *BeaconTagActivity* is included within the SAndroidE library and it allows to detect beacons and assign them a tag, in order to easily define actions when they come in range.

```
        <activity android:name="eu.angel.bleembedded.lib.beacon.ui.BeaconTagActivity"
            android:label="Beacon Tagging">
        </activity>
```

2. In your main activity, create a button, a new menu item or whatever you want, to start the *BeaconTagActivity* from your app:

Put this in your *MainActivity.java* file

```
    public void startTagConfiguration(View v) {
        BeaconTags.getInstance().startTaggingActivity(this);
    }
```

and this in your xml activity layout file:

```
        <Button
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Configure Tags"
            android:onClick="startTagConfiguration" />
```


3. Then in your *MainActivity.java* file:

3.1. let your activity extend from *SandroideBaseActivity*
3.2. implements the *BeaconConsumer* interface
3.3. and define a *BeaconManager* class variable 

```
public class MainActivityBeacon extends SandroideBaseActivity implements BeaconConsumer {
    protected static final String TAG = "MainActivityBeacon";
    private BeaconManager beaconManager;
```

3.4. in the *OnCreate*'s method initialize the beacon manager
3.5. load the current tags configuration from the application shared preferences
3.6. and initialize the parsers for tags you intend to use for your beacons

```
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_beacon);

        beaconManager = BeaconManager.getInstanceForApplication(this.getApplicationContext());
        try {
            // load tagged beacons from shared preferences
            BeaconTags.getInstance().load(this);
        } catch (JSONException e) {
            e.printStackTrace();
        }

        BeaconTags.getInstance().initLayouts(beaconManager,"near");
        BeaconTags.getInstance().initLayouts(beaconManager,"sky");
        BeaconTags.getInstance().initLayouts(beaconManager,"ice");
    }
```

4. Bind and unbind the beacon manager in *OnResume* and *OnPause* methods:

```
    @Override
    protected void onResume() {
        super.onResume();
        beaconManager.bind(this);
    }

    @Override
    protected void onPause() {
        if (beaconManager.isBound(this)) beaconManager.unbind(this);
        super.onPause();
    }
```

5. Implement the *OnBeaconServiceConnect* by defining how to react when beacons are detected. You can detect and interact with beacons in two different ways:

* **Monitoring**: actions triggered on entering/exiting region's range;
* **Ranging**: actions triggered based on proximity to a beacon;

```
    @Override
    public void onBeaconServiceConnect() {

        BeaconTags.getInstance().clearNotifiers(beaconManager);

        BeaconTags.getInstance().addRangeNotifierForTag(beaconManager, "near", new TagRangeNotifier() {
            @Override
            public void onTaggedBeaconReceived(BeaconMsgBase b) {
                addLogLine(String.format("NEAR Beacon in range for tag:%s, key:%s, ids:%s","near", b.getParserSimpleClassname(), b.getIdentifiers().toString()));

                BeaconMsgBase beac = new BeaconMsgNearable(b).parse();
                if (beac!=null) {
                    addLogLine(String.format("Found my nearable: %s",beac.toString()));
                    Log.i("MainActivityBeacon",String.format("Found my nearable: %s",beac.toString()));
                } else {
                    addLogLine(String.format("This is not a nearable message: %s",b.getKeyIdentifier()));
                    Log.e("MainActivityBeacon",String.format("This is not a nearable message: %s",b.getKeyIdentifier()));
                }
            }
        });

        BeaconTags.getInstance().addRangeNotifierForTag(beaconManager, "ice", new TagRangeNotifier() {
            @Override
            public void onTaggedBeaconReceived(BeaconMsgBase b) {
                addLogLine(String.format("ICE Beacon in range for tag:%s, key:%s, ids:%s","ice", b.getParserSimpleClassname(), b.getIdentifiers().toString()));
            }
        });

        BeaconTags.getInstance().addMonitorNotifier(beaconManager, "sky", new TagMonitorNotifier(){
            @Override
            public void didEnterTag(String tag) {
                addLogLine(String.format("ENTER tag %s",tag));
            }

            @Override
            public void didExitTag(String tag) {
                addLogLine(String.format("EXIT tag %s",tag));
            }

            @Override
            public void didDetermineStateForTag(int i, String tag) {
                addLogLine(String.format("didDetermineStateForTag tag %s, %d",tag,i));
            }
        });
    }
```
As you can see from the code above:


* we range for the *ice* tag, that is, each time a beacon message tagged with *ice*  is received by the smartphone, the callback defined is executed.

* we monitor the *sky* tag, that is, each time a beacon message with tag *sky* enters or leaves the bluetooth range  of the smartphone, the appropriates callbacks are executed.

* we range for the *near* tag, that is each time a beacon message tagged with *near* is received by the smartphone,  the callback defined is executed. It is worth to note the *new BeaconMsgNearable(b).parse();* line, which is able to convert a message into the most appropriate Java class


Start your project in Android Studio
2. Add the SAndroidE library
3. Build your application logic

In this tutorial we will learn how to configure the beacon application for SAndroidE (points 2, 3) and to develope your own beacon App powered by SAndroidE (point 6).
