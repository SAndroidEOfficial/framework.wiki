# Beacon How-to

This article will teach you how to use the supported beacon in SAndroidE.

## Receive Beacons

TODO

## Configure Beacons

Actually only the following beacons can be configured using SAndroidE:

* Estimote 

This due to the specificity of each product and the integration of the producer SDK into the SAndroidE Library.
If you are using a supported beacon and you have already create an instance of *BLEBeacon* you have to create the callbacks to handle all the Beacon Events. Considering the variable *beacon* as an instance of *BLEBeacon* set the handlers as follow:

```
#!java

beacon.setCbs(new BeaconCallbacks() {
            @Override
            public void onAuthorized() {
                Log.d(TAG, "Authorized!");
                //put your stuff here
            }

            @Override
            public void onReadConnect() {
                Log.d(TAG, "Connected!");
                //put your stuff here
            }

            @Override
            public void onWriteConnect() {
                Log.d(TAG, "connected in Write mode");
                //put your stuff here
            }

            @Override
            public void onConnectFailed(String e) {
                Log.e(TAG, "Connection failed: " + e);
                //put your stuff here
            }

            @Override
            public void onAuthenticationError() {
                Log.e(TAG, "Authorize error!");
                //put your stuff here
            }

            @Override
            public void onDisconnected() {
                Log.d(TAG, "Really Disconnected!");
                //put your stuff here
            }

            @Override
            public void commitOnSuccess() {
                Log.d(TAG, "committed!");
                //put your stuff here
            }

            @Override
            public void commitOnError() {
                Log.e(TAG, "Commit Error!");
                //put your stuff here
            }

            @Override
            public void onReadTemperature(Float temp) {
                Log.d(TAG, "Temperature Read!");
                //put your stuff here
            }

            @Override
            public void onReadMajor(int major) {
                //put your stuff here
            }

            @Override
            public void onReadMinor(int minor) {
                //put your stuff here
            }

            @Override
            public void onReadAdvertisingIntervalMillis(int interval) {
                //put your stuff here
            }

            @Override
            public void onReadBroadcastingPower(int power) {
                //put your stuff here
            }

            @Override
            public void onReadEddystoneUrl(String url) {
                //put your stuff here
            }

            @Override
            public void onReadUUID(String uuid) {
                //put your stuff here
            }
        });
```
then you can enable your beacon with:

```
#!java
beacon.setPhysicalDevice();
```
This will configure the *beacon* object to use the physical model set into his xml descriptor. To access or modify the beacon properties use the available get and set methods **inside the right callback**. If you access the get&set methods outside the callbacks you will have a series of NullPointerExceptions as the app try to asyncronously access the beacon property without wait the end of the BLE connection process. 
Please refer to the methods reference to know which get&set methods are available.

After you have finish to interact with the beacon is mandatory that you disable the interaction of the beacon. This is **fundamental** as some beacon (like the Estimotes) stop advertising during the configuration. To disable the beacon connection use the following code:

```
#!java
beacon.physicalDisable()
```
You can also disable the connection directly using the enable parameter in the get&set methods:

```
#!java
beacon.getAdvertisingInterval(false)
beacon.getEddystoneUrl(true)
```

The beacon is automatically connected in read mode when enabled with *setPhysicalDevice()*, if you have disabled the beacon and you need to re-enable it you can use:

```
#!java

beacon.physicalEnable(isRead)
```
method. The *isRead* parameter define if the connection is established in read or write mode.

