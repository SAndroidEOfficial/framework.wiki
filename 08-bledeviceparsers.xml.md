# Message Parsers
The message Parser is that component of SAndroidE in charge of encode and decode the messages for the physical device. Each manufacturer use to develop its own communication protocol due the hardware constraints of their product. Sometimes, for specific kinds of devices e.g. the biomedical ones, some standard exists and should be implemented by the manufacturer of devices. For these reasons the Message Parsers in SAndroidE are stored in a separate file. In this way they can be reused as needed by many device.
The xml file that contains the specification of the Parsers is the XXXdeviceparsers.xml where XXX is the communication technology prefix. For, e.g., the BLE communication the Bluetooth Low Energy Parsers are stored into the bledeviceparsers.xml file.

## The File Syntax
As for the devices.xml files the first two tags of the XXXdeviceparsers.xml file are the XML prologue and the root tag \<parsers\>.
The root tag allows only one kind of child the \<parser\> tag.
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
<parsers>
```
Its contains all the information for a single Parser that are the \<parser_id\> and the \<parsing\> details, all nested inside their own tags as shown in the snippet below. The \<parser_id\> is exactly the id reported into the \<parser\> tag of the \<characteristic\> into the devices.xml file.
The \<parsing\> tag contains, as children, the tags \<parsing_type\>, \<format\> and \<sub_parser\>. The \<parsing_type\> tag defines how the message will be parsed. It can be:

* position: [TODO che signifca?]
* semantic: [TODO che significa?]
* multiple: [TODO che significa?]

The \<format\> tag defines how the bytes must be interpreted. It can be:

* sint8
* uint8
[TODO list the available formats]

The \<sub_parser\> tag define how the message is composed. To do this it has the \<dataClusterModel\> pointer and \<id\> as children. The Data Cluster Models are defined into the [Data Clusters specification](dataClusterModels.md). The \<sub_parser\> tag can have many children \<dataCluster\>. In the snippet below a full example of parser is reported.
```xml
<parser>
  <parser_id>ST_ACCELEROMETER</parser_id>
  <parsing>
    <!-- default -->
    <parsing_type>position</parsing_type>
    <!-- default -->
    <format>sint8</format>
    <sub_parser>
      <dataCluster>
        <dataClusterModel>acc_st</dataClusterModel>
        <id>acc_st</id>  
      </dataCluster>
    </sub_parser>
  </parsing>
</parser>
```
----
### Different types of Parsers
The value of the content of the \<parsing_type\>
[TODO: ci sono differenti tag contenenti dati simili o identici di cui non capisco la differenza...]
