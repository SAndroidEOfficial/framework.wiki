# The SAndroidE functional Diagram
This section explains each single brick of the SAndroidE framework and their roles into the game. The overall architecture is reported in the figure below. SAndroidE is a middleware software which abstracts the BLE radio layer and the connected devices to the developer's application. In order to understand how it works we'll follow the flow of information from the Bluetooth device to the Android App.

![SAndroidE role](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/SAndroidE-FSchema.png)

## The Bluetooth low Energy connection
The framework is composed by many layers with different roles in order to abstract the remote sensors/actuators. The schematic below is clearly divided into two parts: one for classic BLE devices (left stack) and one for BLE Beacons (right stack), because their behaviours are different. What we call a classic BLE device, in fact, is always used as a connected deviece. This means that the considered pheripheral (e.g. a BLE headset) must be coupled with the smartphone using the standard Bluetooth coupling procedure. BLE Beacons, instead, have a different behaviour: they doesn't need any coupling as they are continuosly broadcasting BLE messages to any device in range. Fot these reasons SAndroidE uses a coupling-enabled architecture to deals with classic devices while it uses a broadcast-receiving architecture instead to handle Beacons. 

![SAndroidE completo](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/SAndroidE-FSchemaDetail.png)

Let's start with the classic BLE devices.
## The SAndroidE BLEDevice
The Bluetooth layer (at the bottom of the schematic) directly handles the wireless communication with the remote device (e.g. device discovery and connection). The bluetooth features of the smartphone are used by the BLEDevice which handle the communication with a single remote device. The data and information retrieved from the Bluetooth communication are sent to the DeviceControl as Sevices and Characteristics (following standard structure of BLE communication).

## The Services and Characteristics abstraction

## The DeviceControl
The deviceControl is configured following the description reported on the xml files to handle the features and way-of-using of the related remote device, which typically are different for each kind of device. The initialization and configuration of the remote device is delegated to the deviceControl. The deviceControl are handled by the DevicesManager which is responsible for the creation and connection of the DeviceControl and the related BLEItem. The DevicesManager is called by the BLEItem for connecting with the remote device.
The DevicesManager exploits the functions granted by the BLEContext in order to perform the operations for hanlding the resources of the smart device. 
## The DeviceManager

## The BLEContext
The BLEContext is the "interface" between the Android Context and the SAndroidE framework. Once the DeviceControl is created (and connected with the remote device through the BLEDevice) the BLEItem are directly connected to the related DeviceControl. 

## The BLE Items
The BleItems are the Objects used by the developer in order to easilu retrieve data from the remote sensors or handle the remote actuators to the MainActivity.


The Beacon section is structured in a different way. 
## AltBeacon in SAndroidE
There are already libraries aiming to listen the beacon messages, the SandroidE idea is to wrap the most famouse among these ones (AltBeacon library) in order to make easier using it. The BLERadio for the Beacon is handled by the AltBeacon library, which exports Beacon and Region Objects to the higher leayers of the SandroidE framework.

## The BLEBeaconManager
Exploiting the resources made available by the BLEContext the BLEBeaconManger gathers BLEBeacons (based on the Beacon fournished by the AltBeacon library) in BLERegions (based on the Region fournished by the Altbeacon library)  following the description reported by the xml files. 

## The BLEBeaconClusters
Finally the many BLERegions are gathered in BLEBeaconClusters in order to allow listening the messages of different kind of beacons by a single Object. The three beacon Objects (BleBEacon, BLERegion and BLEBEaconCluster) are sent to the MainActivity through the callbacks defined by the SandroidE framework.
## The BLEBeaconRegions
## The BLEBeacon abstraction
