# Inherent IVI Attributes Attributes
  - [**Advanced Session Information**](#advanced-session-information)
    - [**NIRFSG\_ATTR\_LOGICAL\_NAME**](#NIRFSG_ATTR_LOGICAL_NAME)
    - [**NIRFSG\_ATTR\_IO\_RESOURCE\_DESCRIPTOR**](#NIRFSG_ATTR_IO_RESOURCE_DESCRIPTOR)
    - [**NIRFSG\_ATTR\_DRIVER\_SETUP**](#NIRFSG_ATTR_DRIVER_SETUP)
  - [**Driver Capabilities**](#driver-capabilities)
    - [**NIRFSG\_ATTR\_GROUP\_CAPABILITIES**](#NIRFSG_ATTR_GROUP_CAPABILITIES)
    - [**NIRFSG\_ATTR\_SUPPORTED\_INSTRUMENT\_MODELS**](#NIRFSG_ATTR_SUPPORTED_INSTRUMENT_MODELS)
  - [**Driver Identification**](#driver-identification)
    - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION)
    - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION)
    - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_DESCRIPTION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_DESCRIPTION)
    - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_PREFIX**](#NIRFSG_ATTR_SPECIFIC_DRIVER_PREFIX)
    - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_VENDOR**](#NIRFSG_ATTR_SPECIFIC_DRIVER_VENDOR)
    - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_REVISION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_REVISION)
  - [**Instrument Identification**](#instrument-identification)
    - [**NIRFSG\_ATTR\_INSTRUMENT\_FIRMWARE\_REVISION**](#NIRFSG_ATTR_INSTRUMENT_FIRMWARE_REVISION)
    - [**NIRFSG\_ATTR\_INSTRUMENT\_MANUFACTURER**](#NIRFSG_ATTR_INSTRUMENT_MANUFACTURER)
    - [**NIRFSG\_ATTR\_INSTRUMENT\_MODEL**](#NIRFSG_ATTR_INSTRUMENT_MODEL)
  - [**User Options**](#user-options)
    - [**NIRFSG\_ATTR\_CACHE**](#NIRFSG_ATTR_CACHE)
    - [**NIRFSG\_ATTR\_INTERCHANGE\_CHECK**](#NIRFSG_ATTR_INTERCHANGE_CHECK)
    - [**NIRFSG\_ATTR\_QUERY\_INSTRUMENT\_STATUS**](#NIRFSG_ATTR_QUERY_INSTRUMENT_STATUS)
    - [**NIRFSG\_ATTR\_RANGE\_CHECK**](#NIRFSG_ATTR_RANGE_CHECK)
    - [**NIRFSG\_ATTR\_RECORD\_COERCIONS**](#NIRFSG_ATTR_RECORD_COERCIONS)
    - [**NIRFSG\_ATTR\_SIMULATE**](#NIRFSG_ATTR_SIMULATE)
# Advanced Session Information

# **NIRFSG\_ATTR\_LOGICAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050305|ViString|RO|None|None|
## **Description**
Returns a string that contains the logical name you specified when opening the current IVI session. You can pass a logical name to the [niRFSG_init](#chmtopic3) function or the [niRFSG_InitWithOptions](#chmtopic83) function. The IVI Configuration Utility must contain an entry for the logical name. The logical name entry refers to a driver session section in the IVI Configuration file. The driver session section specifies a physical device and initial user options.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_IO\_RESOURCE\_DESCRIPTOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050304|ViString|RO|None|None|
## **Description**
Returns a string that contains the resource name NI-RFSG uses to identify the physical device. If you initialize NI-RFSG with a logical name, this attribute contains the resource name that corresponds to the entry in the IVI Configuration Utility. If you initialize NI-RFSG with the resource name, this attribute contains that value.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_DRIVER\_SETUP**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050007|ViString|RO|None|None|
## **Description**
Returns a string that contains the initial values for attributes that are specific to NI-RFSG.

The Driver Setup string is in the following format: 

*Tag*:*Value*

*Tag* is the name of the Driver Setup string attribute. *Value* is the value set to the attribute. If multiple attributes are set, their assignments are separated with a semicolon.

This attribute only returns the Driver Setup string that has already been defined. Refer to the [niRFSG_InitWithOptions](#chmtopic83) function for additional information about the **optionString** parameter.

**Default Value:** "" (empty string)

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5840/5841

**Related Topics**

Driver Setup Options—Refer to this topic for more information about configuring the Driver Setup string.
# Driver Capabilities

# **NIRFSG\_ATTR\_GROUP\_CAPABILITIES**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050401|ViString|RO|None|None|
## **Description**
Returns a string that contains a comma-separated list of class-extension groups that NI-RFSG implements.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SUPPORTED\_INSTRUMENT\_MODELS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050327|ViString|RO|None|None|
## **Description**
Returns a string that contains a model code of the NI-RFSG device. For drivers that support more than one device, this attribute contains a comma-separated list of supported devices.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Driver Identification

# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050515|ViInt32|RO|None|None|
## **Description**
Returns the major version number of the class specification with which NI-RFSG is compliant.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050516|ViInt32|RO|None|None|
## **Description**
Returns the minor version number of the class specification with which NI-RFSG is compliant.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_DESCRIPTION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050514|ViString|RO|None|None|
## **Description**
Returns a string that contains a brief description of NI-RFSG. This attribute returns **National Instruments RF Signal Generator Instrument Driver**.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_PREFIX**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050302|ViString|RO|None|None|
## **Description**
Returns a string that contains the prefix for NI-RFSG. The name of each user-callable function in NI-RFSG starts with this prefix. This attribute returns **niRFSG**.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_VENDOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050513|ViString|RO|None|None|
## **Description**
Returns a string that contains the name of the vendor that supplies NI-RFSG. This attribute returns **National Instruments**.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_REVISION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050551|ViString|RO|None|None|
## **Description**
Returns a string that contains additional version information about NI-RFSG. For example, NI-RFSG can return **Driver: NI-RFSG 14.5.0, Compiler: MSVC 9.00, Components: IVI Engine 4.00, VISA-Spec 4.00** as the value of this attribute.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Instrument Identification

# **NIRFSG\_ATTR\_INSTRUMENT\_FIRMWARE\_REVISION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050510|ViString|RO|None|[niRFSG_revision_query](#chmtopic95)|
## **Description**
Returns a string that contains the firmware revision information for the NI-RFSG device you are currently using.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_INSTRUMENT\_MANUFACTURER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050511|ViString|RO|None|None|
## **Description**
Returns a string that contains the name of the manufacturer of the NI-RFSG device you are currently using.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_INSTRUMENT\_MODEL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050512|ViString|RO|None|None|
## **Description**
Returns a string that contains the model number or name of the NI-RFSG device that you are currently using. For drivers that support more than one device, this attribute returns a comma-separated list of supported devices.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# User Options

# **NIRFSG\_ATTR\_CACHE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050004|ViBoolean|R/W|None|None|
## **Description**
Specifies whether to cache the value of attributes. When caching is enabled, NI-RFSG tracks the current NI-RFSG device settings and avoids sending redundant commands to the device. NI-RFSG can always cache or never cache particular attributes, regardless of the setting of this attribute. Call the [niRFSG_InitWithOptions](#chmtopic83) function to override the default value.

**Defined Values:**

|VI\_TRUE|Enables caching.|
| :- | :- |
|VI\_FALSE|Disables caching.|
**Default Value:** VI\_TRUE

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_INTERCHANGE\_CHECK**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050021|ViBoolean|R/W|None|None|
## **Description**
Specifies whether to perform interchangeability checking and retrieve interchangeability warnings.

**Defined Values:**

|VI\_TRUE|Interchange check is enabled. |
| :- | :- |
|VI\_FALSE|Interchange check is disabled. |
**Default Value:** VI\_FALSE

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Enabling interchangeability check is not supported.|
| :- | :- |
**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_QUERY\_INSTRUMENT\_STATUS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050003|ViBoolean|R/W|None|None|
## **Description**
Specifies whether NI-RFSG queries the NI-RFSG device status after each operation. Querying the device status is useful for debugging. After you validate your program, set this attribute to VI\_FALSE to disable status checking and maximize performance.

NI-RFSG can choose to ignore status checking for particular attributes, regardless of the setting of this attribute. Use the [niRFSG_InitWithOptions](#chmtopic83) function to override the default value.

**Defined Values:**

|VI\_TRUE|NI-RFSG queries the instrument status after each operation.|
| :- | :- |
|VI\_FALSE|NI-RFSG does not query the instrument status.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_RANGE\_CHECK**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050002|ViBoolean|R/W|None|None|
## **Description**
Specifies whether to validate attribute values and function parameters. Range checking parameters is very useful for debugging. After you validate your program, set this attribute to VI\_FALSE to disable range checking and maximize performance. NI-RFSG can choose to ignore range checking for particular attributes, regardless of the setting of this attribute. Use the [niRFSG_InitWithOptions](#chmtopic83) function to override the default value.

**Defined Values:**

|VI\_TRUE|Enable range checking.|
| :- | :- |
|VI\_FALSE|Disable range checking.|
**Default Value:** VI\_TRUE

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_RECORD\_COERCIONS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050006|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the IVI engine keeps a list of the value coercions it makes for integer and real type attributes.

**Defined Values:**

|VI\_TRUE|The IVI engine keeps a list of coercions.|
| :- | :- |
|VI\_FALSE|The IVI engine does not keep a list of coercions.|
**Default Value:** VI\_FALSE

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Enabling record value coercions is not supported.|
| :- | :- |
**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SIMULATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050005|ViBoolean|R0|None|None|
## **Description**
Returns whether NI-RFSG simulates I/O operations. This attribute is useful for debugging applications without using hardware. After a session is opened, you cannot change the simulation state. Use the [niRFSG_InitWithOptions](#chmtopic83) function to enable simulation.

**Defined Values:**

|VI\_TRUE|Simulation is enabled.|
| :- | :- |
|VI\_FALSE|Simulation is disabled.|
**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
