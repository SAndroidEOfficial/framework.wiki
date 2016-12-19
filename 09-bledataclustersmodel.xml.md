# Data Clusters
Has discussed into the [*Device Parsers*]() section, to model how a message sent from/to a physical device is formatted SAndroidE make use of *Data Clusters Models*. A *Data Cluster* is a data structure that pack, for each data type that can be found into a message, how to handle it, how is formatted and how does each byte means.
## The file Syntax
As usual let us take an example; in the snipped below the general structure is reported. The root tag *<dataclustermodels>* has a series of child *<dataClusterModel>* that contains all the data details.
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<dataclustermodels>
	<dataClusterModel>
    model details here...
  </dataClusterModel>
  <dataClusterModel>
    model details here...
  </dataClusterModel>
</dataclustermodels>
```
---
### The Data Cluster Model
The *<dataClusterModel>* tag has three kinds of children:

* the *<id>* tag that defines the model's ID.
* the *<data_handling>* tag that defines how to handle the cluster.
* and the *<subdata>* tag, one for each field in the message, that describe the means of that part of the message.
```xml
<dataClusterModel>
  <id>the_fancy_ID</id>
  <data_handling>
    you should handle the cluster in this way
  </data_handling>
  <subdata>
    field 1 description
  </subdata>
  <subdata>
    field 2 description
  </subdata>
  ...
  <subdata>
    field n description
  </subdata>
</dataClusterModel>
```
----
#### The ID
[TODO ci sono cose da dire sull'ID? altrimetni cancellare]
#### How to handle the cluster
[TODO ci sono altri tag oltre a Type? se si descrivere tutto, se no cancellare la sezione]
#### Interpreting the data
Each message can have many fields to carry different data types on the same message. As example consider a device equipped with a 3-axis accelerometer and a BLE radio connection. To save power it is a good idea to transmit a one time a longer message with the measures of all the axis than transmits 3 messages with one measure each. The "good" message would have a structure like the following:

| HEADER | X AXIS | Y AXIS | Z AXIS | TRAILER |

The whole message is described by the *<dataClusterModel>* and each AXIS field is described by one *<subdata>*. In the snippet below an example of the *<subdata>* tag for the X Axis of an accelerometer is reported. It contains a string *<id>* for the field, the *<position>* inside the payload of the message coded with the *startByte-endByte* notation and the *<format>* of the numbers (16 bit signed integer in this case). Below the type of the device is defined with a specific tag. The available types tag are:
* [TODO add the list and description of the available tags. Remove and modify the paragraph if the *<sensor>* is the only tag allowed].

In this example the device is an accelerometer so the *<sensor>* tag is used. This tag has several children that define all the details:

* *<type>* define which characteristic the field contains
* *<description>* contains the human readable description of the field
* *<accuracy>* contains the accuracy of the data, if applicable. If not [TODO what's happen?]. The measure unit is [TODO complete]
* *<drift>* contains the drift of the sensor, if applicable. If not [TODO what's happen?]. The measure unit is [TODO complete]
* *<measurementRange>* contains the measurement range of the sensor.
* *<precision>* contains the precision of the sensor.
* *<unit>* contains the measure's unit of the data.
```xml
<subdata>
  <id>acc_x</id>
  <position>0-1</position>
  <format>sint16</format>
  <sensor>
    <type>accelerometer_x</type>
    <description>accelerometer x axis</description>
    <accuracy></accuracy>
    <drift></drift>
    <measurementRange>0-1000</measurementRange>
    <precision>0.1</precision>
    <unit>mg</unit>
  </sensor>
</subdata>
```
----
### Putting things together: the accelerometer full example
In the snippet below the 3-axis accelerometer full example is reported.
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<dataclustermodels>
  <dataClusterModel>
    <id>acc_st</id>
    <data_handling>
      <type>array</type>
    </data_handling>
    <!-- subdata are listed in List. dataCluster can't have position parameter itself-->
    <subdata>
      <id>acc_x</id>
      <position>0-1</position>
      <format>sint16</format>
      <sensor>
        <type>accelerometer_x</type>
        <description>accelerometer x axis</description>
        <accuracy></accuracy>
        <drift></drift>
        <measurementRange>0-1000</measurementRange>
        <precision>0.1</precision>
        <unit>mg</unit>
      </sensor>
    </subdata>
    <subdata>
      <position>2-3</position>
      <id>acc_y</id>
      <format>sint16</format>
      <sensor>
        <type>accelerometer_y</type>
        <description>accelerometer y axis</description>
        <accuracy></accuracy>
        <drift></drift>
        <measurementRange>0-1000</measurementRange>
        <precision>0.1</precision>
        <unit>mg</unit>
      </sensor>
    </subdata>
    <subdata>
      <position>4-5</position>
      <id>acc_z</id>
      <format>sint16</format>
      <sensor>
        <type>accelerometer_z</type>
        <description>accelerometer z axis</description>
        <accuracy></accuracy>
        <drift></drift>
        <measurementRange>0-1000</measurementRange>
        <precision>0.1</precision>
        <unit>mg</unit>
      </sensor>
    </subdata>
  </dataClusterModel>
</dataclustermodels>
```
