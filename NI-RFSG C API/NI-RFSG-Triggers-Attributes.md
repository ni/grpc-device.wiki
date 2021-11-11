# Triggers Attributes
  - [**Configuration List Step**](#configuration-list-step)
    - [**Digital Edge**](#digital-edge)
      - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_EDGE**](#NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_EDGE)
      - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_SOURCE)
    - [**NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_CONFIGURATION_LIST_STEP_TRIGGER_OUTPUT_TERMINAL)
    - [**NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TERMINAL\_NAME**](#NIRFSG_ATTR_CONFIGURATION_LIST_STEP_TRIGGER_TERMINAL_NAME)
    - [**NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TYPE**](#NIRFSG_ATTR_CONFIGURATION_LIST_STEP_TRIGGER_TYPE)
  - [**Script**](#script)
    - [**Digital Edge**](#script-digital-edge)
      - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_EDGE**](#NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_EDGE)
      - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_SOURCE)
    - [**Digital Level**](#digital-level)
      - [**NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_ACTIVE\_LEVEL**](#NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL)
      - [**NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE)
    - [**NIRFSG\_ATTR\_EXPORTED\_SCRIPT\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_SCRIPT_TRIGGER_OUTPUT_TERMINAL)
    - [**NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TERMINAL\_NAME**](#NIRFSG_ATTR_SCRIPT_TRIGGER_TERMINAL_NAME)
    - [**NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TYPE**](#NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE)
  - [**Start**](#start)
    - [**Digital Edge**](#start-digital-edge)
      - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**](#NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE)
      - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE)
    - [**NIRFSG\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL)
    - [**FIFO Fullness**](#fifo-fullness)
      - [**NIRFSG\_ATTR\_P2P\_ENDPOINT\_FULLNESS\_START\_TRIGGER\_LEVEL**](#NIRFSG_ATTR_P2P_ENDPOINT_FULLNESS_START_TRIGGER_LEVEL)
    - [**NIRFSG\_ATTR\_START\_TRIGGER\_TERMINAL\_NAME**](#NIRFSG_ATTR_START_TRIGGER_TERMINAL_NAME)
    - [**NIRFSG\_ATTR\_START\_TRIGGER\_TYPE**](#NIRFSG_ATTR_START_TRIGGER_TYPE)
# Configuration List Step

# Digital Edge

# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_EDGE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150103|ViInt32|R/W|None|None|
## **Description**
Specifies the active edge for the Configuration List Step trigger. This attribute is valid only when the [NIRFSG_ATTR_CONFIGURATION_LIST_STEP_TRIGGER_TYPE](#chmtopic335) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set this attribute, the NI-RFSG device must be in the Configuration state.

|NIRFSG\_VAL\_RISING\_EDGE|Specifies the rising edge as the active edge. The rising edge occurs when the signal transitions from low level to high level. |
| :- | :- |
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode
# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150099|ViString|R/W|None|None|
## **Description**
Specifies the source terminal for the Configuration List Step Trigger. This attribute is valid only when the NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TYPE attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE.

**Defined Values**: 

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5840/5841.|
|NIRFSG\_VAL\_MARKER0\_EVENT\_STR |The trigger is received from the Marker Event 0.|
|NIRFSG\_VAL\_MARKER1\_EVENT\_STR|The trigger is received from the Marker Event 1.|
|NIRFSG\_VAL\_MARKER2\_EVENT\_STR|The trigger is received from the Marker Event 2.|
|NIRFSG\_VAL\_MARKER3\_EVENT\_STR|The trigger is received from the Marker Event 3.|
|NIRFSG\_VAL\_TIMER\_EVENT\_STR |The trigger is received from the Timer Event.|
|NIRFSG\_VAL\_TRIG\_IN\_STR |The trigger is received on the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

PFI Lines

PXI Trigger Lines

Marker Events
# **NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_OUTPUT\_TERMINAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150105|ViString|R/W|None|None|
## **Description**
Specifies the destination terminal for exporting the Configuration List Step trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5840/5841.|
|NIRFSG\_VAL\_TRIG\_OUT\_STR|The signal is exported to the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150117|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the fully-qualified signal name as a string.

**Default Values**:

PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696: /*ModuleName*/ConfigurationListStepTrigger, where *ModuleName* is the name of your device in MAX.

PXIe-5673E: /*AWGName*/ConfigurationListStepTrigger, where *AWGName* is the name of your associated AWG module in MAX.

PXIe-5820/5830/5831/5832/5840/5841: /*ModuleName*/ao/0/ConfigurationListStepTrigger, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Syntax for Terminal Names
# **NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150098|ViInt32|R/W|None|None|
## **Description**
Specifies the type of trigger to use as the Configuration List Step Trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_NONE|Generation starts immediately, but the list does not advance.|
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_EDGE|Data operation does not start until a digital edge is detected. The source of the digital edge is specified in the [NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_SOURCE](#chmtopic332) attribute, and the active edge is always rising.|
**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode
# Script

# Script Digital Edge

# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_EDGE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150021|ViInt32|R/W|None|[niRFSG_ConfigureDigitalEdgeScriptTrigger](#chmtopic36)|
## **Description**
Specifies the active edge for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set the NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_EDGE attribute, the NI-RFSG device must be in the Configuration state. 

**Defined Values:**

|NIRFSG\_VAL\_RISING\_EDGE|Asserts the trigger when the signal transitions from low level to high level.|
| :- | :- |
|NIRFSG\_VAL\_FALLING\_EDGE|Asserts the trigger when the signal transitions from high level to low level.|
**Default Value:** NIRFSG\_VAL\_RISING\_EDGE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Digital Edge Trigger
# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150020|ViString|R/W|None|[niRFSG_ConfigureDigitalEdgeScriptTrigger](#chmtopic36)|
## **Description**
Specifies the source terminal for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PFI2\_STR|The trigger is received on PFI 2.|
|NIRFSG\_VAL\_PFI3\_STR|The trigger is received on PFI 3.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXI\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid on the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_SYNC\_SCRIPT\_TRIGGER\_STR|The trigger is received on the Sync Script trigger line. This value is valid on only the PXIe-5644/5645/5646.|

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

PFI Lines

PXI Trigger Lines
# Digital Level

# **NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_ACTIVE\_LEVEL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150055|ViInt32|R/W|None|None|
## **Description**
Specifies the active level for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_LEVEL.

**Defined Values:**

|NIRFSG\_VAL\_ACTIVE\_HIGH |Trigger when the digital trigger signal is high.|
| :- | :- |
|NIRFSG\_VAL\_ACTIVE\_LOW|Trigger when the digital trigger signal is low.|
**Default Value:** NIRFSG\_VAL\_ACTIVE\_HIGH 

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Digital Level Trigger
# **NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150054|ViString|R/W|None|None|
## **Description**
Specifies the source terminal for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_LEVEL. The NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE attribute is not case-sensitive.

To set the NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PFI2\_STR|The trigger is received on PFI 2.|
|NIRFSG\_VAL\_PFI3\_STR|The trigger is received on PFI 3.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXI\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid on the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_EXPORTED\_SCRIPT\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150022|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Script Trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger—Refer to this topic for information about trigger delay.

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150116|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/ScriptTrigger*X*, where *AWGName* is the name of your associated AWG module in MAX and *X* is Script Trigger 0 through 3.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/ScriptTrigger*X*, where *BasebandModule* is the name of the baseband module of your device in MAX and *X* is Script Trigger 0 through 3.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/ScriptTrigger*X*, where *ModuleName* is the name of your device in MAX and *X* is Script Trigger 0 through 3.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Syntax for Terminal Names
# **NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TYPE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150019|ViInt32|R/W|N/A|None|[niRFSG_ConfigureDigitalEdgeScriptTrigger](#chmtopic36)|
## **Description**
Specifies the Script Trigger type. Depending upon the value of this attribute, more attributes may be needed to fully configure the trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_NONE|No trigger is configured. Signal generation starts immediately.|
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_EDGE|The data operation does not start until a digital edge is detected. The source of the digital edge is specified with the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](#chmtopic344) attribute, and the active edge is specified with the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE](#chmtopic343) attribute. |
|NIRFSG\_VAL\_DIGITAL\_LEVEL|The data operation does not start until the digital level is detected. The source of the digital level is specified in the [NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE](#chmtopic339) attribute, and the active level is specified in the [NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL](#chmtopic338) attribute. |
|NIRFSG\_VAL\_SOFTWARE|The data operation does not start until a software trigger occurs. You can create a software event by calling the [niRFSG_SendSoftwareEdgeTrigger](#chmtopic39) function. |



**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Trigger Types
# Start

# Start Digital Edge

# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250459|ViInt32|R/W|None|[niRFSG_ConfigureDigitalEdgeStartTrigger](#chmtopic32)|
## **Description**
Specifies the active edge for the Start Trigger. This attribute is used when the [NIRFSG_ATTR_START_TRIGGER_TYPE](#chmtopic348) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set the NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE attribute, the NI-RFSG device must be in the Configuration state. 

PXIe-5654/5654 with PXIe-5696: The Start Trigger is valid only with a timer-based list when RF list mode is enabled.

**Defined Values:**

|NIRFSG\_VAL\_RISING\_EDGE|Occurs when the signal transitions from low level to high level.|
| :- | :- |
|NIRFSG\_VAL\_FALLING\_EDGE|Occurs when the signal transitions from high level to low level.|
**Default Value:** NIRFSG\_VAL\_RISING\_EDGE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

Digital Edge Trigger
# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150002|ViString|R/W|None|[niRFSG_ConfigureDigitalEdgeStartTrigger](#chmtopic32)|
## **Description**
Specifies the source terminal for the Start Trigger. This attribute is used when the [NIRFSG_ATTR_START_TRIGGER_TYPE](#chmtopic348) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. The NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE attribute is not case-sensitive. To set the NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE attribute, the NI-RFSG device must be in the Configuration state.

PXIe-5654/5654 with PXIe-5696: The Start Trigger is valid only with a timer-based list when RF list mode is enabled.

**Defined Values**:

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PFI2\_STR|The trigger is received on PFI 2.|
|NIRFSG\_VAL\_PFI3\_STR|The trigger is received on PFI 3.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXI\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid on the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXI DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_SYNC\_START\_TRIGGER\_STR|The trigger is received on the Sync Start trigger line. This value is valid on only the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_TRIG\_IN\_STR|The trigger is received on the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150003|ViString|R/W|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Start Trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

PXIe-5654/5654 with PXIe-5696: The Start Trigger is valid only with a timer-based list when RF list mode is enabled.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_TRIG\_OUT\_STR|The signal is exported to the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

PFI Lines

PXI Trigger Lines
# FIFO Fullness

# **NIRFSG\_ATTR\_P2P\_ENDPOINT\_FULLNESS\_START\_TRIGGER\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data Type**|**Access**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|1150128|ViInt32|R/W|Yes|None|
## **Description**
Specifies the number of samples the endpoint must receive before the device starts generation. If no level is specified, NI-RFSG automatically sets this value to -1. This attribute applies only when the [NIRFSG_ATTR_START_TRIGGER_TYPE](#chmtopic348) attribute is set to NIRFSG\_VAL\_P2P\_ENDPOINT\_FULLNESS.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Due to an additional internal FIFO in the RF signal generator, the writer peer actually needs to write 2,304 bytes more than the quantity of data specified by this attribute to satisfy the trigger level.|
| :- | :- |
**Default Value:** -1, which allows NI-RFSG to select the appropriate fullness value.

**Supported Devices:** PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger
# **NIRFSG\_ATTR\_START\_TRIGGER\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150114|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXIe-5654/5654 with PXIe-5696: /*ModuleName*/StartTrigger, where *ModuleName* is the name of your device in MAX.

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/StartTrigger, where *ModuleName* is the name of your associated AWG module in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/StartTrigger, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/StartTrigger, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

Syntax for Terminal Names
# **NIRFSG\_ATTR\_START\_TRIGGER\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250458|ViInt32|R/W|None|[niRFSG_ConfigureDigitalEdgeStartTrigger](#chmtopic32)<br>[niRFSG_ConfigureSoftwareStartTrigger](#chmtopic31)<br>[niRFSG_DisableStartTrigger](#chmtopic34)|
## **Description**
Specifies the Start Trigger type. Depending upon the value of this attribute, more attributes may be needed to fully configure the trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_NONE|No trigger is configured.|
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_EDGE|The data operation does not start until a digital edge is detected. The source of the digital edge is specified with the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](#chmtopic344) attribute, and the active edge is specified in the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE](#chmtopic343) attribute. |
|NIRFSG\_VAL\_SOFTWARE|The data operation does not start until a software event occurs. You may create a software trigger by calling the [niRFSG_SendSoftwareEdgeTrigger](#chmtopic39) function. |
|NIRFSG\_VAL\_P2P\_ENDPOINT\_FULLNESS|The data operation does not start until the endpoint reaches the threshold specified in the [NIRFSG_ATTR_P2P_ENDPOINT_FULLNESS_START_TRIGGER_LEVEL](#chmtopic346) attribute. |
**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

Trigger Types
