In order to communicate with a particular device, the *SAndroidE* framework needs to know the remote board's resources and the firmware which handles those resources. In the current version of the framework 'devices.xml' describes all the devices which can be discovered by the means of the Flasher application and then included in the user App, which exploits *SAndroidE* framework.

The description in the *devices.xml* file is related to the communication technology and the procedures used to handle the resources remote devices.
Up to now the only supported communication technology is Bluetooth Low Energy, indeed the whole framework is conditioned by BLE (look at the Classes names), however in the next releases other ones will be added. This section describes how the devices shall use and interpret the features of the communication (e.g. messages parsing, description of the resources of the technologies).
The resources are described in the second section of the file, they are intrinsically related to the Items of the library (e.g. BLEButton, BLEAccelerometer). Here is reported how to use the communication to interact with the remote device resources.

## The file Syntax
Let us go deep into the syntax structure. It is a standard xml file: the first two lines are the xml prolog with UTF-8 encoding and the indication to ignore any markup (standalone=yes). The root tag is *<devices>*.
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<devices>
```

### Define the single Device
The only child kind of the *<devices>* element are multiple *<device>* elements. These elements describe all the remote devices supported by the framework. The children of the *<device>* element are single ones:  the *<deviceType>*, the *<nickname>*, the *<ble>* and the *<items>*. The two former elements have no children.  The device Type element (e.g. BLUE_NRG, TI BLE Keyfob...) is enclosed in the *<deviceType>*.
The *<nickname>* element specifies the user friendly name which can be the commercial name used by the producer or the community nickname.

> **NOTE**: for BLE devices (the only ones supported up to now) the *<deviceType>* element contains has to match with the name stored into the *device name* characteristic, which is standard defined by the BLE standard. For other kind of communication this field could be used as a unique type ID to identify the device. Use the *<nickname>* tag for user friendly names it has no practical effects on the library.

The *<ble>* element describes the communication technology supported by the remote device. The tag name depends on the technology available, in the example the device has a Bluetooth Low Energy capability so the technology tag is *<ble>*. When more communication technologies will be available other elements will be included as child of the *<device>* element. *<ble>* and *<item>* elements are described in the next section of the document.
> **NOTE**: the technology element MUST be placed BEFORE the *<item>* element, otherwise the parsing wouldn't work properly (the issue will be fixed in next releases).


```xml
<device>
  <deviceType>MyType</deviceType>
  <nickname>NiceDevice</nickname>
  <ble>
    some BLE stuff here
  </ble>
  <items>
    items list
  </items>
</device>
```
----
### The Communication technology tags
The services available by the communication technology are reported as children of the *<ble>* element. They are structured by *<service>* element, which has children one *<name>*, one *<uuid>* and one *<characteristics>* elements.
*<uuid>* and *<name>* elements have no child, the former one identifies the BLE service, whereas the latter one reports the UUID of the service. The *<characteristics>* element have eventually one or more *<characteristic>* element children, which in turn lists the children:

* ** *<name>* **: an intuitive name chosen by the developer (like the *<name>* element, child of the *<service>* element, this one identifies the BLE characteristics). It has no children.
* ** *<uuid>* **: this element must match the UUID of the characteristic. It has no children.
* ** *<readable>* **: describes how to read the messages acquired by this characteristic. This element is described in the consecutive section. In the following example is reported a readable characteristic.
* ** *<writable>* **: describes the messages useful for modifing/handling this characteristic. This element is described in the 'A writable characteristic' section.

```xml
<ble>
<service>
  <name>accelerometer_service</name>
  <uuid>02366e80-cf3a-11e1-9ab4-0002a5d5c51b</uuid>
  <characteristics>
    <characteristic>
      <name>triassial_accelerometer</name>
      <uuid>340a1b80-cf4b-11e1-ac36-0002a5d5c51b</uuid>
      <readable>
        detailed stuff here
      </readable>
    </characteristic>
    <characteristic>
      ...
    </characteristic>
  </characteristics>
</service>
<service>
  ...
</service>
</ble>
```
----

### A readable characteristic
In the following snippet the entire *<readable>* element is reported. A readable characteristic can be read in two way (BLE standard):

* with a request: *SAndroidE* sends a message to the device to trigger the transmission of the data (e.g. read the status of a GPIO)
* as a notification: the remote device (once properly set) sends a message (asynchronously or synchronously depends to the remote device configuration; e.g. an accelerometer sensor that sends a value every change of data)

In order to make faster the handling of received message, the library read only the characteristic with a *<readable>* child, either for simple read and notification (speaking about BLE).
The *<readable>* element has nested one and only one *<parser>* child, which reports the information regarding how the message payload should be interpreted. Message parser definition could be complicate, thus its description is reported in another file, the *<parser_id>* element defines only the parser's id.
For further information about the parsers refer to the [parsers specification](bledeviceparsers.xml.md)
The *<rootitem>* element is deprecated and is reported only for backward compatibility. It will be removed in the next releases.
```xml
<readable>
  <parser>
    <!-- id of the related parser  -->
    <parser_id>ST_ACCELEROMETER</parser_id>
    <!-- name of the rootitem which receives the data by this char,
    for compatibility with previous library version... has to be changed-->
    <rootitem></rootitem>
  </parser>
</readable>
```
----
### A writable characteristic
In the following snippet the entire *<writable>* element is reported. The *<writable>* element has *<model>* children which describe all the message formats that can be sent to the father characteristic.
Each *<model>* includes the *<id>* of the model and the description of the elements which compose the message. Actually two child elements are used to rapresent the message's components:

* *<data>*
* *<static>*

```xml
<writable>
  <model>
    <id>set_alarm</id>
    <data>
      data stuff here...
    </data>
  </model>
  <model>
    <id>stop_alarm</id>
    <static>
      Static stuff here...
    </static>
  </model>
</writable>
```
----
### The Data tag
*<data>* elements describe the variable parts of the message depicted by the *<model>* element.
The *<data>* tag has:

* the *<id>* child. It has no child
* the *<format>* child, which describes data type of the message (e.g. uint8 - Unsigned INTeger with 8 bits)
* the *<type>* child, which defines the type of the *<data>* element; the types recognized by the framework up to this release (version 0.1) are:
    * value (default *<type>* element is missing)
    * alarm_level: in the current release (version 0.1) is used by the BLEAlarm Item
    * gpio_mode: in the current release (version 0.1) is used by the BLEGpio Item
The value type is the simplest and allows to transmit the value to the remote device 'as is' produced by the library. The value can be conveniently processed in order to fit with the remote device requirements. For example scaling the data as shown in the snippet below. In order to state the scaling operation, *<data_handling>* has to be declared as child of *<data>* element. *<data_handling>* element has *<type>* child, which defines the kind of handling. Up to the current release (version 0.1) the *<type>* element can have the value:
	* scaled: with this configuration a intercept is subtracted to the value fournished by the library and the result is multiplied by the slope. intercept and slope value up to this release (version 0.1) are children of the *<data>* element

```xml
<data>
	<data_handling>
		<type>scaled</type>
	</data_handling>
	<intercept>0</intercept>
	<slope>2.55</slope>
	<id>percentage</id>
	<format>uint8</format>
	<position>2-2</position>
</data>
```
The 'alarm_level' and 'gpio_mode' types are special ones recognized by the library. In order to match the value of this 'non-linear' data, a map is introduced by the *<special>* element. The map match keywords recgnized by the library with the related values recognized by the remote devices. The snipped below shown an example of 'alarm_level' type data. In the current release (version 0.1) the keywords are:
	* * 'alarm_level' type (the current release considers only a 2 levels alarm):
		* *high*, which is the high level of the alarm
		* *low*, which is the low level of the alarm
	* * 'gpio_mode' type (self-explanatory keywords):
		* *unavailable*
		* *input*
		* *output*
		* *analog*
		* *pwm*
		* *servo*
* the *<position>* element, child of *<data>* element, rapresents the position of the data in the message to be sent, it is coded with startByte-endByte model (e.g. the first byte is coded as 0-0, the second 1-1, the first two bites 0-1 etc...)

```xml
<data>
	<id>mode</id>
	<format>uint8</format>
	<type>alarm_level</type>
	<special>
		<value>high:2</value>
		<value>low:1</value>
	</special>
	<position>0-0</position>
</data>
```

----
### The static Tag
The message to be transmitted to the remote device depicted for selected operations can include fixed fields, for example an command used to enable some characteristics can be stated by a message composed by a byte set to 1. In cases like this one the information to enable is static, thus *<static>* element describes these fields of the message. The children of *<static>* element are the same to those ones of *<data>* element, but the ones for data handling (i.e. *<type>*, *<special>*, *<slope>*, *<intercept>*).
```xml
<static>
  <id>stop</id>
  <value>0</value>
  <format>uint8</format>
  <position>0-0</position>
</static>
```
----
### Putting things together: the entire technology element
Below is reported the entire technology element for a BLE example. Be sure to understand all the information contained before continue...
```xml
<ble>
  <service>
    <name>accelerometer_service</name>
    <uuid>02366e80-cf3a-11e1-9ab4-0002a5d5c51b</uuid>
    <characteristics>
      <characteristic>
        <name>triassial_accelerometer</name>
        <uuid>340a1b80-cf4b-11e1-ac36-0002a5d5c51b</uuid>
        <readable>
          <parser>
            <!-- id of the related parser  -->
            <parser_id>ST_ACCELEROMETER</parser_id>
            <!-- name of the rootitem which receives the data by this char,
            for compatibility with previous library version... has to be changed-->
            <rootitem></rootitem>
          </parser>
        </readable>
      </characteristic>
      <characteristic>
        <name>alarm_set</name>
        <uuid>00002a06-0000-1000-8000-00805f9b34fb</uuid>
        <writable>
          <model>
            <id>set_alarm</id>
            <!-- the position in this xml file shall be the position in the message -->
            <data>
              <id>mode</id>
              <format>uint8</format>
              <type>alarm_level</type>
              <position>0-0</position>
              <special>
                <value>high:2</value>
                <value>low:1</value>
              </special>
            </data>
          </model>
		  
          <model>
            <id>stop_alarm</id>
            <!-- the position in this xml file shall be the position in the message -->
            <static>
              <id>stop</id>
              <value>0</value>
              <format>uint8</format>
              <position>0-0</position>
            </static>
          </model>
        </writable>
      </characteristics>
    </service>
    <service>
      ...
    </service>
  </ble>
```
----
### Maps devices' resources to framework: *<items>* element
*<items>* element is the last child to describe of the *<device>* element, repetita iuvat: *<items>* element **MUST** follow the techology element (in current release (version 0.1) the only technology element is *<ble>*). *<items>* element reports the list of the *SAndroidE* items available by the remote devices.
The *<items>* element is structured as in the snippet below. As this version of the framework is grown during the analysis of the hardware, the structure of this section includes some deprecated elements and concepts that will be fixed in the next releases. First of all the *<rootitem>* element (and consequently its child *<name>* element) is deprecated and will be removed in the next releases. Also the *<subitems>* tag, which is nested in the *<rootitem>* element, is deprecated (but not its children).
The *<items>* element is composed by *<init_models>* element and *<item>* elements (nested in the deprecated *<subitems>*).
>**NOTE**: the *<subitems>* element **MUST** follows the *<init_models>* element.


```xml
<items>
  <rootitem> deprecato
    <name></name> deprecato
    <init_models></init_models>
    <subitems> deprecato
      <item>
        item stuff here...
      </item>
      <item>
        item stuff here...
      </item>
    </subitems>
  </rootitem>
</items>
```
---
### How to init a device
The *<init_models>* element contains a list of *<init>* elements which describe the sequence of operations needed by the physical device to boot and warmup some of its features. Typically each remote device and consequently each resource of its needs a particular boot sequence.
The *<init>* element contains its *<id>* child and *<sequence>* child, which in turn has of atomic *<subaction>* which implements the boot sequence, the *<sub_action>* elements has to sorted in the right sequence.
>**NOTE**: the documentation of the atomic functions of the current release is available at the **[init action type reference page](init_action_type)**
A *<subaction>* can use a device *<characteristic>* to trigger/set an operation on the device or make the framework performing actions (e.g. waiting for a timeout to expire).
The *<subaction>* element has four kind of children: 
	* the *<type>* element which is a keyword recognized by the library to point out the atomic function to be implemented
	* the *<writableCharacteristic>* element are implemented only by the atomic functions which need it. This element has two children: *<name>* element, which must fit with the *<name>* of the related charateristic defined in the technology element (case sensitive); *<model>* element, which must fit with the *<id>* of one of the *<model>* elements (child of *<writable>* element), which in turn is the child of the characteristic defined by the brother element. The latter element defines the structure of the message to be sent to the characteristic indicated by the former element.
	* the *<readableCharacteristic>* element are implemented only by the atomic functions which need it. *<name>* element is the only child, which must fit with one of the readable characteristics defined in the technology element (*<ble>*)
	* the *<post_delay>* element defines the delay, inserted by the library, between the execution of the current sub_action and the next one.
The *<post_delay>* child of the *<init>* element is deprecated, should be inserted with the value set to 0. In the next releases it will be removed.

```xml
<init_models>
  <init>
    <id>accelerometer_init</id>
    <sequence>
      <sub_action>
        <!-- the type is a special word for the library, pointing to a specific function -->
        <type>start_notify</type>
        <readableCharacteristic>
          <name>triassial_accelerometer</name>
        </readableCharacteristic>
        <post_delay>0</post_delay>
      </sub_action>
      <!-- the last sub_action of the init trigger the callback to the objects -->
      <sub_action>
        <!-- the type is a special word for the library, pointing to a specific function -->
        <type>idle</type>
        <post_delay>200</post_delay>
      </sub_action>
      <!-- this is the delay introduced before the next subaction involving BLE, it doesn't affect the main thread -->
    </sequence>
    <!-- this delay is deprecated -->
    <post_delay>0</post_delay>
  </init>
  <init>
    <id>thermometer_init</id>
    <sequence>
      <sub_action>
        <!-- the type is a special word for the library, pointing to a specific function -->
        <type>start_fake_notify</type>
        <readableCharacteristic>
          <name>temperature</name>
        </readableCharacteristic>
        <post_delay>0</post_delay>
      </sub_action>
      <!-- the last sub_action of the init trigger the callback to the objects -->
      <sub_action>
        <!-- the type is a special word for the library, pointing to a specific function -->
        <type>idle</type>
        <post_delay>200</post_delay>
      </sub_action>
      <!-- this is the delay introduced before the next subaction involving BLE, it doesn't affect the main thread -->
    </sequence>
    <!-- this delay is deprecated -->
    <post_delay>0</post_delay>
  </init>
</init_models>
```
---
### Define the software item
The other child of *<items>* element is the *<item>* element (ingnoring the *<rootitem>* and *<subitems>* tags). *<item>* elements define the *SAndroidE* items (the virtualized itemd), which can be used by the Android Developer into his App to interface with the remote device. It has its *<name>* element and its type. Actually, because *SAndroidE* was primarily developed to support BLE technology, the *<item>* type is defined using the *<bletype>* element. The terminology will be fixed in the next releases, when other communication technology will be included.
>**NOTE**: the *<bletype>* **MUST** match one of the bletype defined by the framework. The full list can be found into the [item type page](item_type_page).

The *<service>* child defines the service (services if the *<service>* elements are more then one) and charactersitics mandatory for the avilability of this item. The child *<name>* value must match with the *<name>* of the suitable service defined in the technology element (*<ble>*), the *<characteristic>* value must match with the *<name>* suitable characteristics defined in the technology element too (the owner of these characteristics has to be the service pointed out by the *<name>* element). This information is used by the framework to check whether the connected device has all the technology feature to safely operate under the *SAndroidE* control or not.

The *<readableCharacteristic>* elements define the useful characteristics to be read for current *<item>*. As stated in the section of the technology element, each characteristic is paired with a particular parser, which decodes the messages coming from the remote device. As a single message can carry information useful for more than one item the parser is structured in clusters of data, which are composed by one or more data all useful for the current *<item>*. In order to pair the item with the suitable cluster the *<readableCharacteristic>* has two child:
	* the *<name>* element has to match with the *<name>* of the characteristic described in the technology element.
	* the *<dataCluster>* element has to match with the *<id>* of the *<dataCluster>* element defined in the *<subParser>* in the bledeviceparsers.xml file. For further information about parsers and data clusters please refer to the [parsers specification](bledeviceparsers.xml.md)].

The *<action>* children are equal to the *<init>* element child of the *<init_models>*. The only differece is the meaning of the *<id>* elements, which in this case are keywords recognized by the library, used to handle the virtual Items of the library. Below ther is the list of the defined actions, but in the next release the user will be able to call a custom action using a proper function of the library. 

The actions supported by the library are:
	* 'write': used when the library needs to write a value on a characteristic of the remote device (e.g. enabling a feature, setting a parameter). This action needs a *<writableCharacteristic>* element to be defined.
	* 'read': used when the library needs to read a value of a characteristic of the remote device (e.g. reading the current value of a sensor). This action needs a *<readableCharacteristic>* element to be defined.
	* 'start_notify': used when the library needs to start the notification of a characteristic (e.g. start the reception of the accelerometer data). This action needs a *<readableCharacteristic>* element to be defined.
	* 'stop_notify': used when the library needs to stop the notification of a characteristic (e.g. stop the reception of the accelerometer data). This action needs a *<readableCharacteristic>* element to be defined.
	* 'start_fake_notify': used when the library needs to start the notification of a characteristic, but the remote device doesn't support the notification for that characteristic (the library schedules a timer to expire at fixed rate in order to 'read' the value of the characteristic). This action needs a *<readableCharacteristic>* element to be defined.
	* 'idle': used when the library need to be in idle state for the item communication for a certain amount of time. No need of characteristic definition.
In the snipped below the *<item>* element has no *<action>* child, some example could be found in the device.xml file available for downloading.
	
```xml
<item>
  <name>nrg_accelerometer</name>
  <bletype>ble_accelerometer</bletype>
  <!-- service and attribute mandatory for work with this item,
  service and attribute shall match the name reported in the ble section of this xml.
  up to now only one service for item allowed -->
  <service>
    <name>accelerometer_service</name>
    <characteristic>triassial_accelerometer</characteristic>
  </service>
  <!-- the data will be transmitted through the callback in the same order they are in here -->
  <readableCharacteristic>
    <name>triassial_accelerometer</name>
    <dataCluster>acc_st</dataCluster>
  </readableCharacteristic>
  <init>
    <id>accelerometer_init</id>
  </init>
</item>
<item>
  <name>nrg_thermometer</name>
  <!-- shall match one of the bletype defined by the library -->
  <bletype>ble_temperature</bletype>
  <!-- service and attribute mandatory for work with this item,
  service and attribute shall match the name reported in the ble section of this xml.
  up to now only one service for item allowed -->
  <service>
    <name>environmental_service</name>
    <characteristic>temperature</characteristic>
  </service>
  <!-- the data will be transmitted through the callback in the same order they are in here -->
  <readableCharacteristic>
    <name>temperature</name>
    <dataCluster>term</dataCluster>
  </readableCharacteristic>
  <init>
    <id>thermometer_init</id>
  </init>
```
## Putting things together: a complete example with one device
As the end of the file is reached, in the snippet below the full example file is reported. Make sure you can understand everything before try to insert your own hardware. In case of doubt feel free to contact us. We will use your feedback to improve the documentation.
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<devices>
  <device>
    <deviceType>MyType</deviceType>
    <nickname>NiceDevice</nickname>
    <ble>
      <service>
        <name>accelerometer_service</name>
        <uuid>02366e80-cf3a-11e1-9ab4-0002a5d5c51b</uuid>
        <characteristics>
          <characteristic>
            <name>triassial_accelerometer</name>
            <uuid>340a1b80-cf4b-11e1-ac36-0002a5d5c51b</uuid>
            <readable>
              <parser>
                <!-- id of the related parser  -->
                <parser_id>ST_ACCELEROMETER</parser_id>
                <!-- name of the rootitem which receives the data by this char,
                for compatibility with previous library version... has to be changed-->
                <rootitem></rootitem>
              </parser>
            </readable>
          </characteristic>
          <characteristic>
            <name>alarm_set</name>
            <uuid>00002a06-0000-1000-8000-00805f9b34fb</uuid>
            <writable>
              <model>
                <id>set_alarm</id>
                <!-- the position in this xml file shall be the position in the message -->
                <data>
                  <id>mode</id>
                  <format>uint8</format>
                  <type>alarm_level</type>
                  <position>0-0</position>
                  <special>
                    <value>high:2</value>
                    <value>low:1</value>
                  </special>
                </data>
              </model>
              <model>
                <id>stop_alarm</id>
                <!-- the position in this xml file shall be the position in the message -->
                <static>
                  <id>stop</id>
                  <value>0</value>
                  <format>uint8</format>
                  <position>0-0</position>
                </static>
              </model>
            </writable>
          </characteristics>
        </service>
        <service>
          ...
        </service>
      </ble>
      <items>
        <rootitem> deprecated
          <name></name> deprecated
          <init_models></init_models>
          <subitems> deprecato
            <item>
              <name>nrg_accelerometer</name>
              <bletype>ble_accelerometer</bletype>
              <!-- service and attribute mandatory for work with this item,
              service and attribute shall match the name reported in the ble section of this xml.
              up to now only one service for item allowed -->
              <service>
                <name>accelerometer_service</name>
                <characteristic>triassial_accelerometer</characteristic>
              </service>
              <!-- the data will be transmitted through the callback in the same order they are in here -->
              <readableCharacteristic>
                <name>triassial_accelerometer</name>
                <dataCluster>acc_st</dataCluster>
              </readableCharacteristic>
              <init>
                <id>accelerometer_init</id>
              </init>
            </item>
            <item>
              <name>nrg_thermometer</name>
              <!-- shall match one of the bletype defined by the library -->
              <bletype>ble_temperature</bletype>
              <!-- service and attribute mandatory for work with this item,
              service and attribute shall match the name reported in the ble section of this xml.
              up to now only one service for item allowed -->
              <service>
                <name>environmental_service</name>
                <characteristic>temperature</characteristic>
              </service>
              <!-- the data will be transmitted through the callback in the same order they are in here -->
              <readableCharacteristic>
                <name>temperature</name>
                <dataCluster>term</dataCluster>
              </readableCharacteristic>
              <init>
                <id>thermometer_init</id>
              </init>
            </item>
          </subitems>
        </rootitem>
      </items>
    </device>
  </devices>
```
