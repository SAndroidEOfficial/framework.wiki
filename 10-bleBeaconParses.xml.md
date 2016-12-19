# BLE Beacon Parsers

As shown in the [*Device Parsers*](08-bledeviceparsers.xml) section, SAndroidE use specific models to know the means of a received message. The same mechanism is implemented for the BLE Beacons but, due to the specific nature of the Beacons, their parsers are listed in a separate file named *bleBeaconParsers.xml*.
## The file Syntax
The xml file, as shown in the snippet below, starts with the xml prologue, the root tag *<parsers>* that contains a series of child tag *<parser>* each representing a type of beacon message.

```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<parsers>
  <parser>
    parser description here...
  </parser>
  <parser>
    parser description here...
  </parser>
</parsers>
```
The *<parser>* tag can have three different child:

- one *\<main_layout\>*
- and an *\<extra_layout\>*

The *\<main_layout\>* describes that part of the message that is always present. SAndroidE starts to parse the Beacon's message with this specific. If at the end of the bytes matched by the *\<main_layout\>* the message is not ended, the framework starts to parse the the extra bytes with the *\<extra_layout\>*.
---
### The Main layout
The *\<main_layout\>* tag contains:

* one *\<parser_id\>* tag that specifies the message type for the framework.
* the ID *\<matching_bytes\>* used to identify the message type. It has two children: the *<position>* tag, in the usual form of *startByte-endByte*, that define where the ID can be found and the *<value>* tag that specifies the ID value.
* one *<service_uuid>* tag that defines the BLE service unique identification. It has two children: the *<position>* tag, in the usual form of *startByte-endByte*, that define where the ID can be found and the *<value>* tag that specifies the ID value.
* one or more *<beacon_id>* that defines where is reported a ID code for the beacon. It has only one *<position>* child that defines the ID position into the message in the *startByte-endByte* form.
* one *<power>* tag that reports the transmission strength. It has two children: one *<position>* child that defines the position into the message in the *startByte-endByte* form and an *<offset>* tag that reports the measure in dB. [TODO Controllare].

In the following snippet is shown an example of the *<main_layout>* tag.
```xml
<main_layout>
  <parser_id>EDDY_UID</parser_id>
  <matching_bytes>
    <position>2-2</position>
    <value>00</value>
  </matching_bytes>
  <service_uuid>
    <position>0-1</position>
    <value>feaa</value>
  </service_uuid>
  <beacon_id>
    <position>4-13</position>
  </beacon_id>
  <beacon_id>
    <position>14-19</position>
  </beacon_id>
  <power>
    <position>3-3</position>
    <offset>-41</offset>
  </power>
</main_layout>
```
---
### The Extra layout
Sometimes, the message specification add a variable payload after the constant payload described by the *<main_layout>* tag allowing variation of the main spacification (e.g. the Eddystone TLM specification that is an enhancement of the Eddystone UID base specification). The *<extra_layout>* tag has been added to describe this behavior. It has several children:

* the *<matching_bytes>* used to identify the sub-message type. It has two children: the *<position>* tag, in the usual form of *startByte-endByte*, that define where the ID can be found and the *<value>* tag that specifies the ID value.
* one *<service_uuid>* tag that defines the BLE service unique identification. It has two children: the *<position>* tag, in the usual form of *startByte-endByte*, that define where the ID can be found and the *<value>* tag that specifies the ID value.
* one or more *<data>* tags. It describes the data field stacked in sequence. It can have three kinds of children:
    * one *<position>* tag. Mandatory, in the usual form of *startByte-endByte*, that define where the data can be found.
    * one *<type>* tag. Optional, it describes the data type if different from a sensor data.
    * one *<sensor>* tag. Optional, it has as children the available information on the source of the data.

The *<sensor>* tag can list:

* the sensor *<type>*: e.g temperature
* the sensor *<description>*: a human readable description of the sensor e.g. "battery voltage info"
* the sensor *<accuracy>*
* the sensor *<drift>*
* the *<measurementRange>*
* the sensor *<precision>*
* the measure *<unit>*

In the snippet below a full example of *<extra_layout>* is reported.

```xml
<extra_layout>
  <matching_bytes>
    <position>2-2</position>
    <value>20</value>
  </matching_bytes>
  <service_uuid>
    <position>0-1</position>
  </service_uuid>
  <data>
    <position>3-3</position>
    <type>version</type>
  </data>
  <data>
    <position>4-5</position>
    <sensor>
      <type>battery</type>
      <description>battery voltage info</description>
      <accuracy></accuracy>
      <drift></drift>
      <measurementRange>0-3</measurementRange>
      <precision>0.1</precision>
      <unit>V</unit>
    </sensor>
  </data>
  <data>
    <position>6-7</position>
    <sensor>
      <type>temperature</type>
      <unit>°C</unit>
    </sensor>
  </data>
  <data>
    <position>8-11</position>
    <sensor>
      <type>counter</type>
      <description>number of packets sent</description>
    </sensor>
  </data>
  <data>
    <position>12-15</position>
    <sensor>
      <type>timer</type>
      <description>beacon uptime</description>
      <unit>s</unit>
    </sensor>
  </data>
</extra_layout>
```
---
### A reduced parser
The following snippet shows a short version of *<parser>*. It can contains only a *<main_layout>* with a *<parser_id>* and a *<parser_layout>* tag. This tag contains the payload description using the AltBeacon parser format. To Further information please refer to the [AltBeacon documentation](https://github.com/AltBeacon/android-beacon-library)
```xml
<parser>
  <main_layout>
    <parser_id>I_BEACON</parser_id>
    <parser_layout>m:2-3=0215,i:4-19,i:20-21,i:22-23,p:24-24</parser_layout>
  </main_layout>
</parser>
```
---
### Putting things together: a full example with two parsers
In the snippet below a complete example is shown. It is composed by al the possibilities described above showing how them can coexists.
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<parsers>
		<main_layout>
			<parser_id>EDDY_UID</parser_id>
			<matching_bytes>
				<position>2-2</position>
				<value>00</value>
			</matching_bytes>
			<service_uuid>
				<position>0-1</position>
				<value>feaa</value>
			</service_uuid>
			<beacon_id>
				<position>4-13</position>
			</beacon_id>
			<beacon_id>
				<position>14-19</position>
			</beacon_id>
			<power>
				<position>3-3</position>
				<offset>-41</offset>
			</power>
		</main_layout>
		<extra_layout>
			<matching_bytes>
				<position>2-2</position>
				<value>20</value>
			</matching_bytes>
			<service_uuid>
				<position>0-1</position>
			</service_uuid>
			<data>
				<position>3-3</position>
				<type>version</type>
			</data>
			<data>
				<position>4-5</position>
				<sensor>
					<type>battery</type>
					<description>battery voltage info</description>
					<accuracy></accuracy>
					<drift></drift>
					<measurementRange>0-3</measurementRange>
					<precision>0.1</precision>
					<unit>V</unit>
				</sensor>
			</data>
			<data>
				<position>6-7</position>
				<sensor>
					<type>temperature</type>
					<unit>°C</unit>
				</sensor>
			</data>
			<data>
				<position>8-11</position>
				<sensor>
					<type>counter</type>
					<description>number of packets sent</description>
				</sensor>
			</data>
			<data>
				<position>12-15</position>
				<sensor>
					<type>timer</type>
					<description>beacon uptime</description>
					<unit>s</unit>
				</sensor>
			</data>
		</extra_layout>
	</parser>
	<parser>
		<main_layout>
			<parser_id>I_BEACON</parser_id>
			<parser_layout>m:2-3=0215,i:4-19,i:20-21,i:22-23,p:24-24</parser_layout>
		</main_layout>
	</parser>
</parsers>
```
