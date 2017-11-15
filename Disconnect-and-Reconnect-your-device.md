To disconnect the bluetooth device and reconnect it when needed use the following code:

**Disconnect the device**

    public void stopDevice(View v) {
       DevicesManager.stopDeviceControl(new ArrayList<BLEItem>(), device); // where device is a SandroideDevice defined as a class and instantiate in onCreate
    }

**Connect the device**

    public void startDevice(View v) {
       DevicesManager.connectDevice(device, device.getType());
    }
