# XML Files
All the information regarding the the supported devices and their resources are stored into XML files.
In SAndroidE there are, actually, 3 kind of XML files:

- **Devices File**
- **Resources File**
- **Description Files**
- **Beacon Files**

## Devices File
The devices.xml file is the main configuration file of SAndroidE. It contains all the information about the hardware supported by the framework in a single file.
Actually the programmer of the firmware (or whoever knows the device) should edit the file adding the needed information. Up to now all the information of all the devices are stored in a single file, however as the library grows we have planned to split the file into several files, one for product.
Into the [devices file page](05-devices.xml.md) is available the detailed description of the xml syntax.

## Resource File
The bleresources.xml file contains the information to reach about the single sensor, actuator or functionality available on the considered device.
Usually the Flasher app (recommended solution) writes this file, but it can be edited by the user if needed. The file devices.xml describing the device has to be stored in the smartphone memory to allow the Flasher app to edit the bleresources.xml file. The details about the xml syntax is avalaible in the [resources file page](06-bleresources.xml.md).

## Description File
SAndroidE has different files to describe the different data gathered from the variety of resources available. In particular:

- the device parser description file
- the data cluster model file
- the beacon parsers file

### Device Parsers Description
The Device Parsers file contains the data format available from the devices listed into the Devices file. It describes how the received message should be parsed, the format of the data (e.g. int8, int16...) and the Data Cluster associated to the data type. For further information the description of the syntax of this file is available in the [device parsers file page](07-bledeviceparsers.xml.md).

### Data Clusters Model
As previously said each message received from the resource (the single sensor, actuator or service on the device) is formatted as described into the [device parser file](07-bledeviceparsers.xml.md), but its payload can contains many and different data and furthermore the composition of the data type into the message can vary. For these reasons each data parser contains one or more Data Cluster which describes the different types of messages sent by the device. For further information and the xml syntax please refer to the [Data Clusters Model file page](08-bledataclustersmodel.xml.md).

### Beacon Parsers file
As already stated into the [Functional Diagram section](Functional Diagram) the BLE Beacons are a devicen different from the other devices based on the classical BLE technology. Due to this distinction their parsers result different and need their own separated descriptions. The Beacon Parsers file contains the information to decode the messages received from a BLE Beacon. The xml syntax and the full description of the parsers are available on the [Beacon Parsers file page](09-bleBeaconParsers.xml.md)