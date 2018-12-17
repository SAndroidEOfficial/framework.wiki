# Introduction

Sometimes it may be useful to send data from a programmable device to our Android application, which is not strictly bound or is completely unrelated to a specific device pin. 

For this reasons, since version 0.7, SAndroidE introduces the sandroide_device bluetooth item, which allows custom strings and parameters to be sent between smartphone and programmable devices. 

Here follows an example on how to receive a custom string from an Adafruit Bluefruit device, which contains a custom value calculated during Bluefruit firmware execution.

## Custom string transmission from Bluefruit firmware

Within the Bluefuit firmware we need to add custom code to send our custom string. In this example, we send an integer incremented each 5 seconds and then send it via bluetooth to smartphone.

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
        int len = sprintf((char *)buf,"W%d",max);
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
   nano = ((SandroideDevice) BLEContext.findViewById("nano_sandroide_device"));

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