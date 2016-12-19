# Available resources
Based on on the data modeled by the *devices.xml* and related xml files SandroidE is capable of understand if a detected device is suitable to be used by the framework or not. To avoid the programmer to manually detect and describe the available resources for the application, SandroidE provide an automated procedure. For the BLE technology is available the App *BLEembeddedFlasher* that is in charge of detect the in-range, SandroidE-supported BLE devices. The app merge the data from the detected device and the framework database stored into the *devices.xml* file to generate a full description of the resources available to the programmer. All this data is stored in the *bleresources.xml* files.

## The File Syntax
Let's go deeply into the file syntax. As usual the xml file starts with the XML prologue and the root tag that, in this case, is the *<bleresources>* tag. The *<bleresources>* tag has as children a list of *<bleresource>* tags each with, as children, all the tags that describe all the resources details.

```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<bleresources>
	<bleresource>
    resource stuff here....
  </bleresource>
</bleresources>
```
In the following snippet a full *<bleresource>* is reported. The information needed by SandroidE to use the device are:

* *<devname>*: contains the device name. [TODO chi sceglie il nome?]
* *<devtype>*: is the device type. [TODO viene rilevato dal flasher giusto?]
* *<devversion>*: contains the detected version of the device firmware. [TODO if not present?]
* *<devmacaddress>*: contains the device macaddress detected by the BLEembeddedFlasher app.
* *<devItem>*: contains the id of the android Item that will handle the resource in the programmer's app.
* *<type>*: contains the id of the item implemented into the Library
* *<cardinality>*: identify the resource in the list of similar resources mounted on the device. (e.g. a device with 3 button...)
* *<name>*: The resource name. The name is chosen by the programmer during the detection phase in the BLEembeddedFlasher app.
```xml
<bleresource>
  <devname>alarm</devname>
  <devtype>TI BLE Keyfob</devtype>
  <devversion></devversion>
  <devmacaddress>54:4A:16:5E:1D:16</devmacaddress>
  <devItem>key_button_2</devItem>
  <type>ble_button</type>
  <cardinality>2</cardinality>
  <name>alarm_key_button_2</name>
</bleresource>
```
----
## Putting things together: a full example
Int the following snippet a full example is reported.
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<bleresources>
	<bleresource>
		<devname>alarm</devname>
		<devtype>TI BLE Keyfob</devtype>
		<devversion></devversion>
		<devmacaddress>54:4A:16:5E:1D:16</devmacaddress>
		<devItem>key_button_2</devItem>
		<type>ble_button</type>
		<cardinality>2</cardinality>
		<name>alarm_key_button_2</name>
	</bleresource>
	<bleresource>
		<devname>alarm</devname>
		<devtype>TI BLE Keyfob</devtype>
		<devversion></devversion>
		<devmacaddress>54:4A:16:5E:1D:16</devmacaddress>
		<devItem>key_accelerometer</devItem>
		<type>ble_accelerometer</type>
		<cardinality>1</cardinality>
		<name>alarm_key_accelerometer</name>
	</bleresource>
	<bleresource>
		<devname>alarm</devname>
		<devtype>TI BLE Keyfob</devtype>
		<devversion></devversion>
		<devmacaddress>54:4A:16:5E:1D:16</devmacaddress>
		<devItem>key_button_1</devItem>
		<type>ble_button</type>
		<cardinality>1</cardinality>
		<name>alarm_key_button_1</name>
	</bleresource>
	<bleresource>
		<devname>alarm</devname>
		<devtype>TI BLE Keyfob</devtype>
		<devversion></devversion>
		<devmacaddress>54:4A:16:5E:1D:16</devmacaddress>
		<devItem>key_battery</devItem>
		<type>ble_battery</type>
		<cardinality>1</cardinality>
		<name>alarm_key_battery</name>
	</bleresource>
	<bleresource>
		<devname>alarm</devname>
		<devtype>TI BLE Keyfob</devtype>
		<devversion></devversion>
		<devmacaddress>54:4A:16:5E:1D:16</devmacaddress>
		<devItem>key_alarm</devItem>
		<type>ble_alarm</type>
		<cardinality>1</cardinality>
		<name>alarm_key_alarm</name>
	</bleresource>
</bleresources>
```
