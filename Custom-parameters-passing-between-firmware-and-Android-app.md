# Introduction

Sometimes it may be useful to send data from a programmable device to our Android application, which is not strictly bound or is completely unrelated to a specific device pin. 

For this reasons, since version 0.7, SAndroidE introduces the sandroide_device bluetooth item, which allows custom strings and parameters to be sent between smartphone and programmable devices. 

Here follows an example on how to receive a custom string from a Redbear Nano, which contains a custom value calculated by the Nano firmware.

> PLEASE NOTE: sandroide_device bluetooth item and thus the content of this page is currently **VALID ONLY FOR REDBEAR NANO AND ARDUINO, BUT NOT YET FOR RASPBERRY PI**.

## Custom string transmission from Nano firmware

> NOTE: You can find the full [firmware source code here](https://os.mbed.com/users/giowild/code/Sandroide-Nano-SendCustomParameters/). The original [Sandroide firmware for Nano](https://os.mbed.com/users/giowild/code/BLE_RedBearNano-SAndroidEDevice/) has been modified by adding instructions to send a custom string via bluetooth to the connected Android app. Down below we highlight these changes.

Within the Nano firmware we need to add custom code to send our custom calculated string. In this example, we calculate the paramters to be sent every 5 seconds and then send it to the bluetooth queue for transmission.

Here is the method to calculate and send the custom parameter
```
AnalogIn ain(P0_6);
void fnCustomParameter() {
    unsigned short val,max;
    int i;
    if (ble.getGapState().connected) {
        i=0;
        max=0;
        while(i++<300) {  // read the max of 3 consecutive samples = 3*100 (100=10ms/100us)
            val = ain.read_u16();
            if (val>max) max=val;
            wait_us(100);
        }
        
        // enqueue into bluetooth queue
        uint8_t buf[TXRX_BUF_LEN];
        int len = sprintf((char *)buf,"W%d",val);
        enqueueItem(toSendQueue, buf, len);
    }
}
```

Within the *main* method we add a ticker to execute the code above every 5 seconds:

```
int main(void)
{
    ...
    Ticker customParameterTicker;
    customParameterTicker.attach(fnCustomParameter, 5);
    ...
}
```

## Within the Android app

> NOTE: Code below onyl works on SandroidE v0.7 or later

Within  the Android app it is sufficient to correctly parse the custom string when it is received:

```
   nano = ((SandroideDevice) BLEContext.findViewById("arduino_sandroide_device"));

   if(nano != null){

            nano.setOnDeviceConnected(new SandroideDevice.OnDeviceConnectedListener() {
                @Override
                public void onEvent(SandroideDevice device) {
                    Log.d(TAG, "OK, Nano connected");
                }
            }).setCustomOnMessageReceived(new SandroideDevice.OnMessageReceivedListener() {
                @Override
                public boolean onEvent(byte[] msg) {
                    if (msg.length>0) {
                        byte cmd = msg[0]; // first byte identifies type of command
                        switch(cmd) {
                            case 'W':
                                try {
                                    String str = new String(msg);
                                    int val = Integer.parseInt(str.substring(1));
                                    Log.d(TAG,"Extra parameter: "+val);
                                }catch(Exception ex){
                                }
                                return false; // if command is custom one, don't go further with default handling
                            default:
                                    break;
                        }
                    }

                    return true; // default processing
                }
            });

```