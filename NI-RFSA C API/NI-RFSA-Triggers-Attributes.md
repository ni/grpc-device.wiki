# Triggers Attributes
  - [**Start**](#start)
    - [**NIRFSA\_ATTR\_START\_TRIGGER\_TYPE**](#NIRFSA_ATTR_START_TRIGGER_TYPE)
    - [**Digital Edge**](#digital-edge)
      - [**NIRFSA\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**](#NIRFSA_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE)
      - [**NIRFSA\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**](#NIRFSA_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE)
    - [**Export**](#export)
      - [**NIRFSA\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_START\_TRIGGER\_TERMINAL\_NAME**](#NIRFSA_ATTR_START_TRIGGER_TERMINAL_NAME)
  - [**Ref**](#ref)
    - [**NIRFSA\_ATTR\_REF\_TRIGGER\_TYPE**](#NIRFSA_ATTR_REF_TRIGGER_TYPE)
    - [**NIRFSA\_ATTR\_REF\_TRIGGER\_PRETRIGGER\_SAMPLES**](#NIRFSA_ATTR_REF_TRIGGER_PRETRIGGER_SAMPLES)
    - [**NIRFSA\_ATTR\_REF\_TRIGGER\_MINIMUM\_QUIET\_TIME**](#NIRFSA_ATTR_REF_TRIGGER_MINIMUM_QUIET_TIME)
    - [**Digital Edge**](#ref-digital-edge)
      - [**NIRFSA\_ATTR\_DIGITAL\_EDGE\_REF\_TRIGGER\_SOURCE**](#NIRFSA_ATTR_DIGITAL_EDGE_REF_TRIGGER_SOURCE)
      - [**NIRFSA\_ATTR\_DIGITAL\_EDGE\_REF\_TRIGGER\_EDGE**](#NIRFSA_ATTR_DIGITAL_EDGE_REF_TRIGGER_EDGE)
    - [**IQ Power Edge**](#iq-power-edge)
      - [**NIRFSA\_ATTR\_IQ\_POWER\_EDGE\_REF\_TRIGGER\_SOURCE**](#NIRFSA_ATTR_IQ_POWER_EDGE_REF_TRIGGER_SOURCE)
      - [**NIRFSA\_ATTR\_IQ\_POWER\_EDGE\_REF\_TRIGGER\_LEVEL**](#NIRFSA_ATTR_IQ_POWER_EDGE_REF_TRIGGER_LEVEL)
      - [**NIRFSA\_ATTR\_IQ\_POWER\_EDGE\_REF\_TRIGGER\_SLOPE**](#NIRFSA_ATTR_IQ_POWER_EDGE_REF_TRIGGER_SLOPE)
    - [**Export**](#ref-export)
      - [**NIRFSA\_ATTR\_EXPORTED\_REF\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_REF_TRIGGER_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_REF\_TRIGGER\_TERMINAL\_NAME**](#NIRFSA_ATTR_REF_TRIGGER_TERMINAL_NAME)
    - [**Advanced**](#ref-advanced)
      - [**NIRFSA\_ATTR\_REF\_TRIGGER\_DELAY**](#NIRFSA_ATTR_REF_TRIGGER_DELAY)
      - [**NIRFSA\_ATTR\_START\_TO\_REF\_TRIGGER\_HOLDOFF**](#NIRFSA_ATTR_START_TO_REF_TRIGGER_HOLDOFF)
      - [**NIRFSA\_ATTR\_REF\_TO\_REF\_TRIGGER\_HOLDOFF**](#NIRFSA_ATTR_REF_TO_REF_TRIGGER_HOLDOFF)
      - [**NIRFSA\_ATTR\_REF\_TRIGGER\_OSP\_DELAY\_ENABLED**](#NIRFSA_ATTR_REF_TRIGGER_OSP_DELAY_ENABLED)
  - [**Advance**](#advance)
    - [**NIRFSA\_ATTR\_ADVANCE\_TRIGGER\_TYPE**](#NIRFSA_ATTR_ADVANCE_TRIGGER_TYPE)
    - [**Digital Edge**](#advance-digital-edge)
      - [**NIRFSA\_ATTR\_DIGITAL\_EDGE\_ADVANCE\_TRIGGER\_SOURCE**](#NIRFSA_ATTR_DIGITAL_EDGE_ADVANCE_TRIGGER_SOURCE)
    - [**Export**](#advance-export)
      - [**NIRFSA\_ATTR\_EXPORTED\_ADVANCE\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_ADVANCE_TRIGGER_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_ADVANCE\_TRIGGER\_TERMINAL\_NAME**](#NIRFSA_ATTR_ADVANCE_TRIGGER_TERMINAL_NAME)
  - [**Arm Ref**](#arm-ref)
    - [**NIRFSA\_ATTR\_ARM\_REF\_TRIGGER\_TYPE**](#NIRFSA_ATTR_ARM_REF_TRIGGER_TYPE)
    - [**Digital Edge**](#arm-ref-digital-edge)
      - [**NIRFSA\_ATTR\_DIGITAL\_EDGE\_ARM\_REF\_TRIGGER\_SOURCE**](#NIRFSA_ATTR_DIGITAL_EDGE_ARM_REF_TRIGGER_SOURCE)
  - [**Advanced**](#advanced)
    - [**NIRFSA\_ATTR\_DDC\_REF\_TRIGGER\_OVERRIDE**](#NIRFSA_ATTR_DDC_REF_TRIGGER_OVERRIDE)
    - [**NIRFSA\_ATTR\_START\_TRIGGER\_DELAY**](#NIRFSA_ATTR_START_TRIGGER_DELAY)
  - [**Configuration List Step**](#configuration-list-step)
    - [**Digital Edge**](#configuration-list-step-digital-edge)
      - [**NIRFSA\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_SOURCE**](#NIRFSA_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_SOURCE)
# Start

# **NIRFSA\_ATTR\_START\_TRIGGER\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether you want the Start Trigger to be a digital edge or software trigger.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Set this attribute to NIRFSA\_VAL\_NONE if you set the [NIRFSA_ATTR_ACQUISITION_TYPE](#chmtopic148) attribute to NIRFSA\_VAL\_SPECTRUM or if you set the **acquisitionType** parameter to NIRFSA\_VAL\_SPECTRUM using the [cviniRFSA_ConfigureAcquisitionType](#chmtopic7) function.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_NONE (600)|No Start Trigger is configured. |
| :- | :- |
|NIRFSA\_VAL\_DIGITAL\_EDGE (601)|The Start Trigger is not asserted until a digital edge is detected. The source of the digital edge is specified with the [NIRFSA_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](#chmtopic252) attribute.|
|NIRFSA\_VAL\_SOFTWARE (604)|The Start Trigger is not asserted until a software trigger occurs. You can assert the software trigger by calling the [niRFSA_SendSoftwareEdgeTrigger](#chmtopic32) function and selecting NIRFSA\_VAL\_START\_TRIGGER as the value of the **trigger** parameter.|
**Default Value**: NIRFSA\_VAL\_NONE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# Digital Edge

# **NIRFSA\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ConfigureDigitalEdgeStartTrigger](#chmtopic20)|
## **Description**
Specifies the source terminal for the Start Trigger. This attribute is used only when the [NIRFSA_ATTR_START_TRIGGER_TYPE](#chmtopic251) attribute is set to NIRFSA\_VAL\_DIGITAL\_EDGE.

**Defined Values**:

|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The trigger is received on PFI 0. For the PXIe-5841 with PXIe-5655, the trigger is received on the PXIe-5841 PFI 0.|
| :- | :- |
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The trigger is received on PFI 1.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The trigger is received on PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The trigger is received on PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The trigger is received on PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The trigger is received on PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The trigger is received on PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The trigger is received on PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The trigger is received on PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The trigger is received on PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The trigger is received on the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSA\_VAL\_PXIE\_DSTARB\_STR ("PXIe\_DStarB")|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_TIMER\_EVENT\_STR ("TimerEvent")|The trigger is received from the Timer Event. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841, and for digital edge Advance Triggers on the PXIe-5663E/5665.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# **NIRFSA\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|[niRFSA_ConfigureDigitalEdgeStartTrigger](#chmtopic20)|
## **Description**
Specifies the active edge for the Start Trigger. This attribute is used only when the [NIRFSA_ATTR_START_TRIGGER_TYPE](#chmtopic251) attribute is set to NIRFSA\_VAL\_DIGITAL\_EDGE.

**Defined and Valid Values:**


|**Value**|**Description**|**Valid For**|
| :-: | :-: | :-: |
|NIRFSA\_VAL\_RISING\_EDGE (900)|The trigger asserts on the rising edge of the signal.|PXI-5661, PXIe-5663/5663E/5665/5668|
|NIRFSA\_VAL\_FALLING\_EDGE (901)|The trigger asserts on the falling edge of the signal|PXIe-5668|
**Default Value**: NIRFSA\_VAL\_RISING\_EDGE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# Export

# **NIRFSA\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the exported Start Trigger.

**Defined Values:**


|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists on only the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_START\_TRIGGER\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string. 

**Default Values**: 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/StartTrigger, where *BasebandModule* is the name of the baseband module of your device in MAX. 

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/StartTrigger, where *ModuleName* is the name of your device in MAX. 

**All other devices**: /*DigitizerName*/StartTrigger, where *DigitizerName* is the name associated with your digitizer module in MAX.

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# Ref

# **NIRFSA\_ATTR\_REF\_TRIGGER\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether you want the Reference Trigger to be a digital edge, I/Q power edge, or software trigger.

**Defined Values:**


|NIRFSA\_VAL\_NONE (600)|No Reference Trigger is configured. |
| :- | :- |
|NIRFSA\_VAL\_DIGITAL\_EDGE (601)|The Reference Trigger is not asserted until a digital edge is detected. The source of the digital edge is specified with the [NIRFSA_ATTR_DIGITAL_EDGE_REF_TRIGGER_SOURCE](#chmtopic259) attribute.|
|NIRFSA\_VAL\_IQ\_POWER\_EDGE (603)|The Reference Trigger is asserted when the signal is changing past the level specified with the slope (rising or falling) configured with the [NIRFSA_ATTR_IQ_POWER_EDGE_REF_TRIGGER_SLOPE](#chmtopic263) attribute.|
|NIRFSA\_VAL\_SOFTWARE\_EDGE (604)|The Reference Trigger is not asserted until a software trigger occurs. You can assert the software trigger by calling the [niRFSA_SendSoftwareEdgeTrigger](#chmtopic32) function and selecting NIRFSA\_VAL\_REF\_TRIGGER as the **trigger** parameter.|
|NIRFSA\_VAL\_IQ\_ANALOG\_EDGE (605)|The Reference Trigger is asserted when the I or Q signal is changed past the level specified with the slope configured with the [NIRFSA_ATTR_IQ_ANALOG_EDGE_REF_TRIGGER_SLOPE](#chmtopic377) attribute. This value is valid only for PXIe-5644/5645 devices. |
**Default Value**: NIRFSA\_VAL\_NONE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5840/5841

**Related Topics**

Triggers
# **NIRFSA\_ATTR\_REF\_TRIGGER\_PRETRIGGER\_SAMPLES**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|R/W|[niRFSA_ConfigureDigitalEdgeRefTrigger](#chmtopic24)<br>[niRFSA_ConfigureSoftwareEdgeRefTrigger](#chmtopic26)<br>[niRFSA_ConfigureIQPowerEdgeRefTrigger](#chmtopic25)|
## **Description**
Specifies the number of pretrigger samples—the samples acquired before the Reference Trigger is received—to be acquired per record.

**Default Value**: 0 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# **NIRFSA\_ATTR\_REF\_TRIGGER\_MINIMUM\_QUIET\_TIME**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies a time duration, in seconds, for which the signal must be quiet before the device arms the trigger. The signal is quiet when it is below the trigger level if the trigger slope, specified by the [NIRFSA_ATTR_IQ_POWER_EDGE_REF_TRIGGER_SLOPE](#chmtopic263) attribute, is set to NIRFSA\_VAL\_RISING\_SLOPE or when it is above the trigger level if the trigger slope is set to NIRFSA\_VAL\_FALLING\_SLOPE.

By default, this value is set to 0, which means the device does not wait for a quiet time before arming the trigger. This attribute is useful to trigger the acquisition on signals containing repeated bursts, but for which each burst may have large changes in signal power within itself. By configuring the minimum quiet time to the time between bursts, you can ensure that the trigger occurs at the beginning of a burst rather than at the signal power change within a burst.

**Default Value**: 0 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# Ref Digital Edge

# **NIRFSA\_ATTR\_DIGITAL\_EDGE\_REF\_TRIGGER\_SOURCE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ConfigureDigitalEdgeRefTrigger](#chmtopic24)|
## **Description**
Specifies the source terminal for the digital edge Reference Trigger. This attribute is used only when the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute is set to NIRFSA\_VAL\_DIGITAL\_EDGE.

**Defined Values:**


|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The trigger is received on PFI 0. For the PXIe-5841 with PXIe-5655, the trigger is received on the PXIe-5841 PFI 0.|
| :- | :- |
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The trigger is received on PFI 1.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The trigger is received on PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The trigger is received on PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The trigger is received on PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The trigger is received on PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The trigger is received on PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The trigger is received on PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The trigger is received on PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The trigger is received on PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The trigger is received on the PXI star trigger line. This value is not supported by the PXIe-5644/5645/5646.|
|NIRFSA\_VAL\_PXIE\_DSTARB\_STR ("PXIe\_DStarB")|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_TIMER\_EVENT\_STR ("TimerEvent")|The trigger is received from the Timer Event. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841, and for digital edge Advance Triggers on the PXIe-5663E/5665/5667.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# **NIRFSA\_ATTR\_DIGITAL\_EDGE\_REF\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|[niRFSA_ConfigureDigitalEdgeRefTrigger](#chmtopic24)|
## **Description**
Specifies the active edge for the Reference Trigger. This attribute is used only when the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute is set to NIRFSA\_VAL\_DIGITAL\_EDGE.

**Defined Values:**


|NIRFSA\_VAL\_RISING\_EDGE (900)|The trigger asserts on the rising edge of the signal.|
| :- | :- |
|NIRFSA\_VAL\_FALLING\_EDGE (901)|The trigger asserts on the falling edge of the signal|
**Default Value**: NIRFSA\_VAL\_RISING\_EDGE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# IQ Power Edge

# **NIRFSA\_ATTR\_IQ\_POWER\_EDGE\_REF\_TRIGGER\_SOURCE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ConfigureIQPowerEdgeRefTrigger](#chmtopic25)|
## **Description**
Specifies the channel from which the device monitors the trigger. NI-RFSA currently supports only 0 as the value of this attribute. 

**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# **NIRFSA\_ATTR\_IQ\_POWER\_EDGE\_REF\_TRIGGER\_LEVEL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|[niRFSA_ConfigureIQPowerEdgeRefTrigger](#chmtopic25)|
## **Description**
Specifies the power level, in dBm, at which the device triggers. The device asserts the trigger when the signal crosses the level specified by the value of this attribute, taking into consideration the specified slope. If you are using external gain, refer to the [NIRFSA_ATTR_EXTERNAL_GAIN](#chmtopic158) attribute for more information about how this attribute affects the I/Q power edge trigger level.

**Default Value**: 0 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5840/5841

**Related Topics**

Triggers
# **NIRFSA\_ATTR\_IQ\_POWER\_EDGE\_REF\_TRIGGER\_SLOPE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|[niRFSA_ConfigureIQPowerEdgeRefTrigger](#chmtopic25)|
## **Description**
Specifies whether the device asserts the trigger when the signal power is rising or falling. When you set the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute to NIRFSA\_VAL\_IQ\_POWER\_EDGE, the device asserts the trigger when the signal power exceeds the specified level with the slope you specify. 

**Defined Values:**


|NIRFSA\_VAL\_RISING\_SLOPE (1000)|The trigger asserts when the signal power is rising.|
| :- | :- |
|NIRFSA\_VAL\_FALLING\_SLOPE (1001)|The trigger asserts when the signal power is falling.|
**Default Value**: NIRFSA\_VAL\_RISING\_SLOPE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# Ref Export

# **NIRFSA\_ATTR\_EXPORTED\_REF\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the exported Reference Trigger.

**Defined Values:**


|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists on only the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string)

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_REF\_TRIGGER\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string.

**Default Values**: 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/RefTrigger, where *BasebandModule* is the name of your baseband module of your device in MAX. 

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/RefTrigger, where *ModuleName* is the name of your device in MAX. 

**All other devices**: /*DigitizerName*/RefTrigger, where *DigitizerName* is the name associated with your digitizer module in MAX. 

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# Ref Advanced

# **NIRFSA\_ATTR\_REF\_TRIGGER\_DELAY**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the trigger delay time, in seconds. The trigger delay time is the length of time the IF digitizer waits after it receives the trigger before it asserts the Reference Event.

**Units:** seconds

**Default Value**: 0 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_START\_TO\_REF\_TRIGGER\_HOLDOFF**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the minimum time, in seconds, that must elapse after the Start Trigger is received before the device recognizes a Reference Trigger.

**Units:** seconds

**Default Value**: 0 

**Supported Devices**: PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_REF\_TO\_REF\_TRIGGER\_HOLDOFF**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the minimum time, in seconds, that must elapse between Reference Triggers of two records. The device does not recognize the Reference Trigger of the next record before this minimum time elapses.

**Units:** seconds

**Default Value**: 0

**Supported Devices**: PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_REF\_TRIGGER\_OSP\_DELAY\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether the digitizer OSP block delays Reference Triggers, along with the data samples, moving through the OSP block or if the Reference Triggers bypass the OSP block and are processed immediately.

Enabling this attribute requires the following equipment configurations:

- All digitizers being used must be the same model and hardware revision.
- All digitizers must use the same firmware.
- All digitizers must be configured with the same I/Q rate.
- All devices must use the same signal path.

**PXIe-5663/5663E**—Read the value of the [NIRFSA_ATTR_IF_FILTER](#chmtopic199) attribute to determine the IF filters used by the PXIe-5663/5663E.

**PXIe-5665/5667/5668**—Refer to the device-specific information in the [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206) attribute to determine the IF filters used by the PXIe-5665/5667/5668. If you set the [NIRFSA_ATTR_FFT_WIDTH](#chmtopic230) attribute, refer to the device-specific information for this attribute and the NIRFSA\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH attribute to determine the IF filters used. For frequencies less than 3.6 GHz, set the [NIRFSA_ATTR_RF_PREAMP_ENABLED](#chmtopic166) to the same value for all devices.

**PXIe-5665 14 GHz**—Set the [NIRFSA_ATTR_PRESELECTOR_ENABLED](#chmtopic191) to the same value for all devices.

If the I/Q rate is set programmatically for I/Q acquisitions, the following attributes should be identical for the best device synchronization:

- [NIRFSA_ATTR_DIGITAL_IF_EQUALIZATION_ENABLED](#chmtopic175)
- [NIRFSA_ATTR_SPECTRUM_OSP_SAMPLING_RATIO](#chmtopic229)

For spectrum acquisitions, the following attributes should be identical for the best device synchronization:

- [NIRFSA_ATTR_SPECTRUM_SPAN](#chmtopic218)
- [NIRFSA_ATTR_RESOLUTION_BANDWIDTH_TYPE](#chmtopic221)
- [NIRFSA_ATTR_DIGITAL_IF_EQUALIZATION_ENABLED](#chmtopic175)
- [NIRFSA_ATTR_SPECTRUM_OSP_SAMPLING_RATIO](#chmtopic229)

For more information about the digitizer OSP block and Reference Triggers, refer to the following topics in the *NI High-Speed Digitizers Help*:

- NI 5622 Onboard Signal Processing (OSP)
- NI 5142 Onboard Signal Processing (OSP)
- NI PXIe-5622 Trigger Sources
- NI PXI-5142 Trigger Sources
- NI PXIe-5622 Block Diagram
- NI PXI-5142 Trigger Sources

**Defined Values:**


|NIRFSA\_VAL\_DISABLED (1900)|The Reference Triggers bypass the OSP block and are processed immediately.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED (1901)|The Reference Triggers, along with the data samples, are delayed through the digitizer OSP block.|
**Default Value**: NIRFSA\_VAL\_ENABLED

**Supported Devices**:PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841 
# Advance

# **NIRFSA\_ATTR\_ADVANCE\_TRIGGER\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether you want the Advance Trigger to be a digital edge or software trigger.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Set this attribute to NIRFSA\_VAL\_NONE if you set the [NIRFSA_ATTR_ACQUISITION_TYPE](#chmtopic148) attribute to NIRFSA\_VAL\_SPECTRUM or if you set the **acquisitionType** parameter to NIRFSA\_VAL\_SPECTRUM using the [niRFSA_ConfigureAcquisitionType](#chmtopic7) function.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_NONE (600)|No Advance Trigger is configured. |
| :- | :- |
|NIRFSA\_VAL\_DIGITAL\_EDGE (601)|The Advance Trigger is not asserted until a digital edge is detected. The source of the digital edge is specified with the [NIRFSA_ATTR_DIGITAL_EDGE_ADVANCE_TRIGGER_SOURCE](#chmtopic271) attribute.|
|NIRFSA\_VAL\_SOFTWARE (604)|The Advance Trigger is not asserted until a software trigger occurs. You can assert the software trigger by calling the [niRFSA_SendSoftwareEdgeTrigger](#chmtopic32) function and selecting NIRFSA\_VAL\_ADVANCE\_TRIGGER as the **trigger** parameter.|
**Default Value**: NIRFSA\_VAL\_NONE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
# Advance Digital Edge

# **NIRFSA\_ATTR\_DIGITAL\_EDGE\_ADVANCE\_TRIGGER\_SOURCE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ConfigureDigitalEdgeAdvanceTrigger](#chmtopic29)|
## **Description**
Specifies the source terminal for the Advance Trigger. This attribute is used only when the [NIRFSA_ATTR_ADVANCE_TRIGGER_TYPE](#chmtopic270) attribute is set to NIRFSA\_VAL\_DIGITAL\_EDGE.

**Defined Values:**


|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The trigger is received on PFI 0. For the PXIe-5841 with PXIe-5655, the trigger is received on the PXIe-5841 PFI 0.|
| :- | :- |
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The trigger is received on PFI 1.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The trigger is received on PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The trigger is received on PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The trigger is received on PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The trigger is received on PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The trigger is received on PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The trigger is received on PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The trigger is received on PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The trigger is received on PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The trigger is received on the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSA\_VAL\_PXIE\_DSTARB\_STR ("PXIe\_DStarB")|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_TIMER\_EVENT\_STR ("TimerEvent")|The trigger is received from the Timer Event. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841, and for digital edge Advance Triggers on the PXIe-5663E/5665.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# Advance Export

# **NIRFSA\_ATTR\_EXPORTED\_ADVANCE\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the exported Advance Trigger.

**Defined Values:**


|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists on only the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_ADVANCE\_TRIGGER\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string. 

**Default Values**: 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/AdvanceTrigger, where *BasebandModule* is the name of the baseband module of your device in MAX. 

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/AdvanceTrigger, where *ModuleName* is the name of your device in MAX. 

**All other devices**: /*DigitizerName*/AdvanceTrigger, where *DigitizerName* is the name associated with your digitizer module in MAX. 

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# Arm Ref

# **NIRFSA\_ATTR\_ARM\_REF\_TRIGGER\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether you want the Arm Reference Trigger to be a digital edge or software trigger.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  The PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841 only support NIRFSA\_VAL\_NONE.|
| :- | :- |


|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Set this attribute to NIRFSA\_VAL\_NONE if you set the [NIRFSA_ATTR_ACQUISITION_TYPE](#chmtopic148) attribute to NIRFSA\_VAL\_SPECTRUM or if you set the **acquisitionType** parameter to NIRFSA\_VAL\_SPECTRUM using the [niRFSA_ConfigureAcquisitionType](#chmtopic7) function.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_NONE (600)|No Arm Reference Trigger is configured. |
| :- | :- |
|NIRFSA\_VAL\_DIGITAL\_EDGE (601)|The Arm Reference Trigger is not asserted until a digital edge is detected. The source of the digital edge is specified with the [NIRFSA_ATTR_DIGITAL_EDGE_ARM_REF_TRIGGER_SOURCE](#chmtopic275) attribute.|
|NIRFSA\_VAL\_SOFTWARE (604)|The Arm Reference Trigger is not asserted until a software trigger occurs. You can assert the software trigger by calling the [niRFSA_SendSoftwareEdgeTrigger](#chmtopic32) function and selecting NIRFSA\_VAL\_ARM\_REF\_TRIGGER as the **trigger** parameter.|
**Default Value**: NIRFSA\_VAL\_NONE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667, PXIe-5820/5830/5831/5832/5840/5841
# Arm Ref Digital Edge

# **NIRFSA\_ATTR\_DIGITAL\_EDGE\_ARM\_REF\_TRIGGER\_SOURCE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Specifies the source terminal for the digital edge Arm Reference Trigger. This attribute is used only when the [NIRFSA_ATTR_ARM_REF_TRIGGER_TYPE](#chmtopic274) attribute is set to NIRFSA\_VAL\_DIGITAL\_EDGE.

**Defined Values:**


|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The trigger is received on PFI 0. For the PXIe-5841 with PXIe-5655, the trigger is received on the PXIe-5841 PFI 0.|
| :- | :- |
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The trigger is received on PFI 1.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The trigger is received on PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The trigger is received on PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The trigger is received on PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The trigger is received on PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The trigger is received on PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The trigger is received on PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The trigger is received on PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The trigger is received on PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The trigger is received on the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSA\_VAL\_PXIE\_DSTARB\_STR ("PXIe\_DStarB")|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_TIMER\_EVENT\_STR ("TimerEvent")|The trigger is received from the Timer Event. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841, and for digital edge Advance Triggers on the PXIe-5663E/5665.|
**Default Value**: "" (empty string) 

|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  The PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841 devices only support "" (empty string).|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Triggers
# Advanced

# **NIRFSA\_ATTR\_DDC\_REF\_TRIGGER\_OVERRIDE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|RO|None|
## **Description**
This attribute is not for customer use. 
# **NIRFSA\_ATTR\_START\_TRIGGER\_DELAY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
This attribute is not for customer use.
# Configuration List Step

# Configuration List Step Digital Edge

# **NIRFSA\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_SOURCE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
This attribute is not for customer use.
