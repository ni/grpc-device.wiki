# Configuration Functions
  - [**Configure RF**](#configure-rf)
    - [**RFmxLTE\_CfgFrequency**](#RFmxLTE_CfgFrequency)
    - [**RFmxLTE\_CfgFrequencyReference**](#RFmxLTE_CfgFrequencyReference)
    - [**RFmxLTE\_CfgFrequencyEARFCN**](#RFmxLTE_CfgFrequencyEARFCN)
  - [**RFmxLTE\_CfgReferenceLevel**](#RFmxLTE_CfgReferenceLevel)
  - [**RFmxLTE\_CfgExternalAttenuation**](#RFmxLTE_CfgExternalAttenuation)
  - [**RFmxLTE\_CfgRFAttenuation**](#RFmxLTE_CfgRFAttenuation)
  - [**RFmxLTE\_CfgMechanicalAttenuation**](#RFmxLTE_CfgMechanicalAttenuation)
  - [**RFmxLTE\_AutoLevel**](#RFmxLTE_AutoLevel)
  - [**Trigger**](#trigger)
    - [**RFmxLTE\_DisableTrigger**](#RFmxLTE_DisableTrigger)
    - [**RFmxLTE\_CfgDigitalEdgeTrigger**](#RFmxLTE_CfgDigitalEdgeTrigger)
    - [**RFmxLTE\_CfgIQPowerEdgeTrigger**](#RFmxLTE_CfgIQPowerEdgeTrigger)
    - [**RFmxLTE\_CfgSoftwareEdgeTrigger**](#RFmxLTE_CfgSoftwareEdgeTrigger)
  - [**RFmxLTE\_SendSoftwareEdgeTrigger**](#RFmxLTE_SendSoftwareEdgeTrigger)
  - [**RFmxLTE\_CfgLinkDirection**](#RFmxLTE_CfgLinkDirection)
  - [**RFmxLTE\_CfgDuplexScheme**](#RFmxLTE_CfgDuplexScheme)
  - [**RFmxLTE\_CfgeNodeBCategory**](#RFmxLTE_CfgeNodeBCategory)
  - [**RFmxLTE\_CfgNumberOfDUTAntennas**](#RFmxLTE_CfgNumberOfDUTAntennas)
  - [**RFmxLTE\_CfgTransmitAntennaToAnalyze**](#RFmxLTE_CfgTransmitAntennaToAnalyze)
  - [**RFmxLTE\_CfgNumberOfSubblocks**](#RFmxLTE_CfgNumberOfSubblocks)
  - [**RFmxLTE\_CfgSubblockFrequencyDefinition**](#RFmxLTE_CfgSubblockFrequencyDefinition)
  - [**RFmxLTE\_CfgBand**](#RFmxLTE_CfgBand)
  - [**RFmxLTE\_CfgComponentCarrierSpacing**](#RFmxLTE_CfgComponentCarrierSpacing)
  - [**RFmxLTE\_CfgNumberOfComponentCarriers**](#RFmxLTE_CfgNumberOfComponentCarriers)
  - [**RFmxLTE\_CfgComponentCarrier**](#RFmxLTE_CfgComponentCarrier)
  - [**RFmxLTE\_CfgAutoResourceBlockDetectionEnabled**](#RFmxLTE_CfgAutoResourceBlockDetectionEnabled)
  - [**RFmxLTE\_CfgAutoDMRSDetectionEnabled**](#RFmxLTE_CfgAutoDMRSDetectionEnabled)
  - [**RFmxLTE\_CfgDownlinkTestModel**](#RFmxLTE_CfgDownlinkTestModel)
  - [**RFmxLTE\_CfgDownlinkAutoCellIDDetectionEnabled**](#RFmxLTE_CfgDownlinkAutoCellIDDetectionEnabled)
  - [**RFmxLTE\_CfgEMTCAnalysisEnabled**](#RFmxLTE_CfgEMTCAnalysisEnabled)
  - [**Array Configuration**](#lte-array-configuration)
    - [**RFmxLTE\_CfgComponentCarrierArray**](#RFmxLTE_CfgComponentCarrierArray)
    - [**RFmxLTE\_CfgDownlinkTestModelArray**](#RFmxLTE_CfgDownlinkTestModelArray)
  - [**RFmxLTE\_BuildSubblockString**](#RFmxLTE_BuildSubblockString)
  - [**RFmxLTE\_BuildCarrierString**](#RFmxLTE_BuildCarrierString)
  - [**RFmxLTE\_BuildClusterString**](#RFmxLTE_BuildClusterString)
# Configure RF

# **RFmxLTE\_CfgFrequency**
int32 \_\_stdcall RFmxLTE\_CfgFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency);
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to this frequency. 
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|centerFrequency|float64|Specifies the center frequency of the acquired RF signal for a single carrier. The parameter specifies the reference frequency of the subblock for intra-band carrier aggregation. Depending on the RFMXLTE_ATTR_SUBBLOCK_FREQUENCY_DEFINITION) attribute, the center frequency can either be an absolute frequency or relative to the absolute frequency of the center frequency of the first subblock. All component carrier frequencies within the subblock are defined with respect to this frequency. The default value of this parameter is hardware dependent. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgFrequencyReference**
int32 \_\_stdcall RFmxLTE\_CfgFrequencyReference (niRFmxInstrHandle instrumentHandle, char channelName[], char frequencyReferenceSource[], float64 frequencyReferenceFrequency); 
## **Purpose**
Configures the Reference Clock and the frequency reference source.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgFrequencyReference) function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL. |
|frequencyReferenceSource|char[]|Specifies the frequency reference source. |

|RFMXLTE\_VAL\_ONBOARD\_CLOCK\_STR (OnboardClock)|<p>PXIe-5663/5663E: The RFmx locks the PXIe-5663/5663E to the PXIe-5652 LO source onboard clock. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. On versions of the PXIe-5663/5663E that lack a REF OUT2 connector on the PXIe-5652, connect the REF IN/OUT connector on the PXIe-5652 to the PXIe-5622 CLK IN terminal. </p><p>PXIe-5665: The RFmx locks the PXIe-5665 to the PXIe-5653 LO source onboard clock. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622CLK IN terminal. </p><p>PXIe-5668R: Lock the PXIe-5668 to the PXIe-5653 LO SOURCE onboard clock. Connect the LO2 OUT connector on the PXIe-5606 to the CLK IN connector on the PXIe-5624.</p><p>PXIe-5644/5645/5646: The RFmx locks the device to its onboard clock. </p>|
| :- | :- |
|RFMXLTE\_VAL\_REF\_IN\_STR (RefIn)|<p>PXIe-5663/5663E: Connect the external signal to the PXIe-5652 REF IN/OUT connector. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. </p><p>PXIe-5665: Connect the external signal to the PXIe-5653 REF IN connector. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622 CLK IN connector. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal. </p><p>PXIe-5668R: Connect the external signal to the PXIe-5653 REF IN connector. Connect the LO2 OUT on the PXIe-5606 to the CLK IN connector on the PXIe-5622. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal. </p><p>PXIe-5644R/5645R/5646R: The RFmx locks the device to the signal at the external REF IN connector. </p>|
|RFMXLTE\_VAL\_PXI\_CLK\_STR(PXI\_Clk)|<p>PXIe-5668R: Lock the PXIe-5653 to the PXI backplane clock. Connect the PXIe-5606 LO2 OUT to the LO2 IN connector on the PXIe-5624R.</p><p>PXIe-5644/5645/5646, PXIe-5663/5663E/5665: The RFmx locks these devices to the PXI backplane clock. </p>|
|RFMXLTE\_VAL\_CLK\_IN\_STR (ClkIn)|<p>PXIe-5663/5663E: The RFmx locks the PXIe-5663/5663E to an external 10 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN/OUT connector on the PXIe-5652. </p><p>PXIe-5665: The RFmx locks the PXIe-5665 to an external 100 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>PXIe-5668: Lock the PXIe-5668 to an external 100 MHz signal. Connect the external signal to the CLK IN connector on the PXIe-5624, and connect the PXIe-5624 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>PXIe-5644/5645/5646: This configuration does not apply to the PXIe-5644/5645/5646. </p>|

||||
| :- | :- | :- |
|frequencyReferenceFrequency|float64|Specifies the Reference Clock rate when you set the **frequencyReferenceSource** parameter to RFMXLTE\_VAL\_CLK\_IN\_STR or RFMXLTE\_VAL\_REF\_IN\_STR. This value is expressed in Hz.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgFrequencyEARFCN**
int32 \_\_stdcall RFmxLTE\_CfgFrequencyEARFCN (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 linkDirection, int32 band, int32 EARFCN);
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to the E-UTRA absolute radio frequency channel number (EARFCN) frequency. 
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|linkDirection|int32|Specifies the link direction of the received signal. |

|RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK (0) |The measurement uses 3GPP LTE downlink specification to measure the received signal.|
| :- | :- |
|RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK (1) |The measurement uses 3GPP LTE uplink specification to measure the received signal.|

||||
| :- | :- | :- |
|band|int32|Specifies the E-UTRA operating frequency band of a subblock as defined in section 5.2 of the *3GPP TS 36.521* specification. Valid values are from 1 to 255, inclusive. |
|EARFCN|int32|Specifies the evolved universal terrestrial radio access (E-UTRA) absolute radio frequency channel number. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgReferenceLevel**
int32 \_\_stdcall RFmxLTE\_CfgReferenceLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 referenceLevel);
## **Purpose**
Configures the reference level, which represents the maximum expected power of an RF input signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|referenceLevel|float64|Specifies the reference level, which represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices. The default value of this parameter is hardware dependent. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgExternalAttenuation**
int32 \_\_stdcall RFmxLTE\_CfgExternalAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 externalAttenuation);
## **Purpose**
Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|externalAttenuation|float64|Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the RF Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgRFAttenuation**
int32 \_\_stdcall RFmxLTE\_CfgRFAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 RFAttenuationAuto, float64 RFAttenuationValue);
## **Purpose**
Configures the nominal attenuation and the RFmx setting.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgRFAttenuation) function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL. |
|RFAttenuationAuto|int32|Specifies whether the RFmx computes the RF attenuation. |

|RFMXLTE\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE(0)|Specifies that the RFmx uses the value configured using the **RFAttenuationValue** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_RF\_ATTENUATION\_AUTO\_TRUE(1)|Specifies that the RFmx computes the RF attenuation.|

||||
| :- | :- | :- |
|RFAttenuationValue|float64|Specifies the nominal attenuation setting for all attenuators before the first mixer in the RF signal chain when you set the **RFAttenuationAuto** parameter to RFMXLTE\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgMechanicalAttenuation**
int32 \_\_stdcall RFmxLTE\_CfgMechanicalAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 mechanicalAttenuationAuto, float64 mechanicalAttenuationValue); 
## **Purpose**
Configures the mechanical attenuation and the RFmx attenuation hardware settings.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgMechanicalAttenuation) function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|mechanicalAttenuationAuto|int32|Specifies whether the RFmx chooses an attenuation setting based on the hardware settings. |

|RFMXLTE\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE(0)|Specifies that the RFmx uses the value configured in the **mechanicalAttenuationValue** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_TRUE(1)|Specifies that the measurement computes the mechanical attenuation.|

||||
| :- | :- | :- |
|mechanicalAttenuationValue|float64|Specifies the level of mechanical attenuation for the RF path. This value is expressed in dB.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_AutoLevel**
int32 \_\_stdcall RFmxLTE\_AutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval, float64\* referenceLevel);
## **Purpose**
Examines the input signal to calculate the peak power level and sets it as the value of the RFMXLTE_ATTR_REFERENCE_LEVEL) attribute. Use this function to calculate an approximate setting for the reference level. 
The RFmxLTE Auto Level function completes the following tasks:
You can also specify the starting reference level using RFMXLTE_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL) attribute.
When using PXIe-5663/5665/5668R devices, NI recommends that you set an appropriate value for mechanical attenuation before calling the RFmxLTE Auto Level function. Setting an appropriate value for mechanical attenuation reduces the number of times the attenuator settings are changed by this function; thus reducing wear and tear, and maximizing the life time of the attenuator. 

1. Resets the mixer level, mixer level offset, and IF output power offset. 
1. Sets the starting reference level to the maximum reference level supported by the device based on the current RF attenuation, mechanical attenuation, and preamplifier enabled settings.
1. Iterates to adjust the reference level based on the input signal peak power. 
1. Uses immediate triggering and restores the trigger settings back to user setting after the execution.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|measurementInterval|float64|Specifies the acquisition length. This value is expressed in seconds. Use this value to compute the number of samples to acquire from the signal analyzer. <br>Auto Level VI does not use any trigger for acquisition. It ignores the user-configured trigger properties. NI recommends that you set a sufficiently high measurement interval to ensure that the acquired waveform is at least as long as one period of the signal.|
|*Output*|||
|Name|Type|Description|
|referenceLevel|float64\*|Returns the estimated peak power level of the input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices. The default value of this parameter is hardware dependent.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Trigger

# **RFmxLTE\_DisableTrigger**
int32 \_\_stdcall RFmxLTE\_DisableTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Configures the device to not wait for a trigger to mark a reference point within a record. This function defines the signal triggering as immediate.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgDigitalEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_CfgDigitalEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char digitalEdgeSource[], int32 digitalEdge, float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a digital edge trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|digitalEdgeSource|char[]|Specifies the source terminal for the digital edge trigger. This parameter is used when you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. The default value of this parameter is hardware dependent. |

|RFMXLTE\_VAL\_PFI0\_STR (PFI0) |The trigger is received on PFI 0. |
| :- | :- |
|RFMXLTE\_VAL\_PFI1\_STR (PFI1) |The trigger is received on PFI 1. <br>The trigger is received on PFI 1. |
|RFMXLTE\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0) |The trigger is received on PXI trigger line 0. |
|RFMXLTE\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1) |The trigger is received on PXI trigger line 1. |
|RFMXLTE\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2) |The trigger is received on PXI trigger line 2. |
|RFMXLTE\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3) |The trigger is received on PXI trigger line 3. |
|RFMXLTE\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4) |The trigger is received on PXI trigger line 4. |
|RFMXLTE\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5) |The trigger is received on PXI trigger line 5. |
|RFMXLTE\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6) |The trigger is received on PXI trigger line 6. |
|RFMXLTE\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7) |The trigger is received on PXI trigger line 7. |
|RFMXLTE\_VAL\_PXI\_STAR\_STR (PXI\_STAR) |The trigger is received on the PXI star trigger line. |
|RFMXLTE\_VAL\_PXI\_STAR\_DStarB (PXI\_DStarB) |The trigger is received on the PXI DStarB trigger line. |
|RFMXLTE\_VAL\_TimerEvent (TimerEvent) |The trigger is received from the Timer Event. |

||||
| :- | :- | :- |
|digitalEdge|int32|Specifies the source terminal for the digital edge trigger. This parameter is used when you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. |

|RFMXLTE\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0) |The trigger asserts on the rising edge of the signal.|
| :- | :- |
|RFMXLTE\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1) |The trigger asserts on the falling edge of the signal.|

||||
| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgIQPowerEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_CfgIQPowerEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char IQPowerEdgeSource[], int32 IQPowerEdgeSlope, float64 IQPowerEdgeLevel, float64 triggerDelay, int32 triggerMinQuietTimeMode, float64 triggerMinQuietTimeDuration, int32 IQPowerEdgeLevelType, int32 enableTrigger);
## **Purpose**
Configures the device to wait for the complex power of the I/Q data to cross the specified threshold and then marks a reference point within the record.
To trigger on bursty signals, specify a minimum quiet time, which ensures that the trigger does not occur in the middle of the burst signal. The quiet time must be set to a value smaller than the time between bursts, but large enough to ignore power changes within a burst. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|IQPowerEdgeSource|char[]|Specifies the channel from which the device monitors the trigger. This parameter is used only when you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. The default value of this parameter is hardware dependent. |
|IQPowerEdgeSlope|int32|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This parameter is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |

|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0) |The trigger asserts when the signal power is rising.|
| :- | :- |
|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1) |The trigger asserts when the signal power is falling.|

||||
| :- | :- | :- |
|IQPowerEdgeLevel|float64|Specifies the power level at which the device triggers. This value is expressed in dB when you set the **IQPowerEdgeLevelType** parameter to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE, and this value is expressed in dBm when you set the **IQPowerEdgeLevelType** parameter to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this parameter, taking into consideration the specified slope. This parameter is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. The default value of this parameter is hardware dependent. |
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples. |
|triggerMinQuietTimeMode|int32|Specifies whether the measurement computes the minimum quiet time used for triggering. |

|RFMXLTE\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0) |The minimum quiet time for triggering is the value of the **minQuietTime** parameter. |
| :- | :- |
|RFMXLTE\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1) |The measurement computes the minimum quiet time used for triggering.|

||||
| :- | :- | :- |
|triggerMinQuietTimeDuration|float64|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds. If you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level. |
|IQPowerEdgeLevelType|int32|Specifies the reference for the**IQPowerEdgeLevel** parameter. The **IQPowerEdgeLevelType** parameter is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |

|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0) |The IQ Power Edge Level attribute is relative to the value of the RFMXLTE_ATTR_REFERENCE_LEVEL) attribute.|
| :- | :- |
|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1) |The IQ Power Edge Level attribute specifies the absolute power.|

||||
| :- | :- | :- |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_CfgSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a software trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_SendSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_SendSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Sends a trigger to the device when you use the RFmxLTE\_CfgTrigger function to choose a software version of a trigger and the device is waiting for the trigger to be sent. You can also use this function to override a hardware trigger.
This function returns an error in the following situations:
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgLinkDirection**
int32 \_\_stdcall RFmxLTE\_CfgLinkDirection (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 linkDirection);
## **Purpose**
Configures the link direction of the signal being measured. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|linkDirection|int32|Specifies the link direction of the received signal. |

|RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK (0) |The measurement uses 3GPP LTE downlink specification to measure the received signal.|
| :- | :- |
|RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK (1) |The measurement uses 3GPP LTE uplink specification to measure the received signal.|
|RFMXLTE\_VAL\_LINK\_DIRECTION\_SIDELINK (2) |The measurement uses 3GPP LTE sidelink specification to measure the received signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgDuplexScheme**
int32 \_\_stdcall RFmxLTE\_CfgDuplexScheme (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 duplexScheme, int32 uplinkDownlinkConfiguration);
## **Purpose**
Configures the duplexing technique of the signal being measured.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|duplexScheme|int32|Specifies the duplexing technique of the signal being measured. |

|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_FDD (0) |Specifies that the duplexing technique is frequency-division duplexing. |
| :- | :- |
|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_TDD (1) |Specifies that the duplexing technique is time-division duplexing. |
|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_LAA (2) |Specifies that the duplexing technique is license assisted access. |

||||
| :- | :- | :- |
|uplinkDownlinkConfiguration|int32|Specifies the configuration of the LTE frame structure in the time division duplex (TDD) mode. To configure the LTE frame, refer to table 4.2-2 of the *3GPP TS 36.211* specification.|

|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_0 (0) |The configuration of the LTE frame structure in the TDD duplex mode is 0.|
| :- | :- |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_1 (1) |The configuration of the LTE frame structure in the TDD duplex mode is 1.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_2 (2) |The configuration of the LTE frame structure in the TDD duplex mode is 2.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_3 (3) |The configuration of the LTE frame structure in the TDD duplex mode is 3.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_4 (4) |The configuration of the LTE frame structure in the TDD duplex mode is 4.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_5 (5) |The configuration of the LTE frame structure in the TDD duplex mode is 5.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_6 (6) |The configuration of the LTE frame structure in the TDD duplex mode is 6.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgeNodeBCategory**
int32 \_\_stdcall RFmxLTE\_CfgeNodeBCategory (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 eNodeBCategory);
## **Purpose**
Configures the eNodeB category of the signal being measured. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|eNodeBCategory|int32|Specifies the downlink eNodeB (Base Station) category. |

|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_A (0) |Specifies the eNodeB is Wide Area Base Station - Category A.|
| :- | :- |
|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION1 (1) |Specifies the eNodeB is Wide Area Base Station - Category B Option1.|
|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION2 (2) |Specifies the eNodeB is Wide Area Base Station - Category B Option2.|
|RFMXLTE\_VAL\_ENODEB\_LOCAL\_AREA\_BASE\_STATION (3) |Specifies the eNodeB is Local Area Base Station.|
|RFMXLTE\_VAL\_ENODEB\_HOME\_BASE\_STATION (4) |Specifies the eNodeB is Home Base Station.|
|RFMXLTE\_VAL\_ENODEB\_MEDIUM\_RANGE\_BASE\_STATION (5) |Specifies the eNodeB is Medium Range Base Station.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgNumberOfDUTAntennas**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfDUTAntennas (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfDUTAntennas);
## **Purpose**
Configures the number of physical antennas used for transmission by the DUT in a MIMO setup.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|numberOfDUTAntennas|int32|Specifies the number of physical antennas available at the DUT for transmission in a MIMO setup. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgTransmitAntennaToAnalyze**
int32 \_\_stdcall RFmxLTE\_CfgTransmitAntennaToAnalyze (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 transmitAntennaToAnalyze);
## **Purpose**
Configures the current physical antenna of the DUT in the MIMO setup being tested.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|transmitAntennaToAnalyze|int32|Specifies the physical antenna connected to the analyzer. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgNumberOfSubblocks**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfSubblocks (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfSubblocks);
## **Purpose**
Configures the number of subblocks.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|numberOfSubblocks|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgSubblockFrequencyDefinition**
int32 \_\_stdcall RFmxLTE\_CfgSubblockFrequencyDefinition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 subblockFrequencyDefinition);
## **Purpose**
Configures the subblock center frequency definition, which can be an absolute frequency or relative to the absolute frequency of the first subblock. 
Use "subblock<*n*>" as the selector string to configure this function. 
Refer to the Center Frequency) topic for more information.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|subblockFrequencyDefinition|int32|Specifies if the subblock center frequency is an absolute frequency or relative to the absolute frequency of the first subblock. This parameter is ignored for the first subblock and its center frequency is considered to be absolute by the measurement. |

|RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_RELATIVE (0) |Subblock center frequency is relative to the center frequency of the first subblock. |
| :- | :- |
|RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_ABSOLUTE (1) |Subblock center frequency is an absolute frequency.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgBand**
int32 \_\_stdcall RFmxLTE\_CfgBand (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 band);
## **Purpose**
Configures the evolved universal terrestrial radio access (E-UTRA) operating frequency band of a subblock.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|band|int32|Specifies the E-UTRA operating frequency band of a subblock as defined in section 5.2 of the *3GPP TS 36.521* specification. Valid values are from 1 to 255, inclusive. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgComponentCarrierSpacing**
int32 \_\_stdcall RFmxLTE\_CfgComponentCarrierSpacing (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 componentCarrierSpacingType, int32 componentCarrierAtCenterFrequency);
## **Purpose**
Configures the **componentCarrierSpacingType** and **componentCarrierAtCenterFrequency** parameters, which help to set the spacing between adjacent component carriers within a subblock.
Use "subblock<*n*>" as the selector string to configure this function. 
Refer to the Channel Spacing) and Carrier Frequency Offset Definition and Reference Frequency) topics for more information about carrier spacing. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|componentCarrierSpacingType|int32|Specifies the spacing between the two adjacent component carriers within a subblock. |

|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_NOMINAL (0) |Calculates the frequency spacing between component carriers as defined in section 5.4.1A of the *3GPP TS 36.521* specification, and sets the RFMXLTE_ATTR_COMPONENT_CARRIER_FREQUENCY) attribute.|
| :- | :- |
|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_MINIMUM (1) |Calculates the frequency spacing between component carriers as defined in section 5.4.1A of the *3GPP TS 36.521* specification, and sets the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute.|
|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER (2) |The CC frequency that you configure in the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute is used.|

||||
| :- | :- | :- |
|componentCarrierAtCenterFrequency|int32|Specifies the index of the component carrier having its center at the user-configured center frequency. RFmxLTE uses this attribute along with the CC Spacing Type attribute to calculate the component carrier frequency. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgNumberOfComponentCarriers**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfComponentCarriers (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfComponentCarriers);
## **Purpose**
Configures the number of component carriers within a subblock. 
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|numberOfComponentCarriers|int32|Specifies the number of component carriers configured within a subblock. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgComponentCarrier**
int32 \_\_stdcall RFmxLTE\_CfgComponentCarrier (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierBandwidth, float64 componentCarrierFrequency, int32 cellID);
## **Purpose**
Configures the **componentCarrierBandwidth**, **componentCarrierFrequency**, and **cellID** of the component carrier.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|componentCarrierBandwidth|float64|Specifies the channel bandwidths of the signal being measured. |
|componentCarrierFrequency|float64|Specifies the offsets of the component carrier from the subblock center frequency that you configure in the RFMXLTE_ATTR_CENTER_FREQUENCY) attribute. This parameter is applicable only if you set the RFMXLTE_ATTR_COMPONENT_CARRIER_SPACING_TYPE) attribute to RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER. |
|cellID|int32|Specifies the physical layer cell identities. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgAutoResourceBlockDetectionEnabled**
int32 \_\_stdcall RFmxLTE\_CfgAutoResourceBlockDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoResourceBlockDetectionEnabled);
## **Purpose**
Configures whether the values of the RFMXLTE_ATTR_PUSCH_MODULATION_TYPE), RFMXLTE_ATTR_PUSCH_NUMBER_OF_RESOURCE_BLOCK_CLUSTERS), RFMXLTE_ATTR_PUSCH_RESOURCE_BLOCK_OFFSET), and RFMXLTE_ATTR_PUSCH_NUMBER_OF_RESOURCE_BLOCKS) attributes are automatically detected by the measurement or if you specify the values of these attributes.
The measurement ignores this function, when you set the RFMXLTE_ATTR_LINK_DIRECTION) attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoResourceBlockDetectionEnabled|int32|Specifies whether the values of the RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE, PUSCH Num Clusters, RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes are automatically detected by the measurement or if you specify the values of these attributes. |

|RFMXLTE\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_FALSE (0) |The values of the RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE, RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS, RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes that you specify are used for the measurement. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_TRUE (1) |The values of the RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE, RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS, RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes are detected automatically and used for the measurement.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgAutoDMRSDetectionEnabled**
int32 \_\_stdcall RFmxLTE\_CfgAutoDMRSDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoDMRSDetectionEnabled);
## **Purpose**
Configures whether the demodulation reference signal (DMRS) parameters are configured by a user or automatically detected by a measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoDMRSDetectionEnabled|int32|Specifies whether you need to configure the DMRS parameters, such as the values of the RFMXLTE_ATTR_UPLINK_GROUP_HOPPING_ENABLED), RFMXLTE_ATTR_UPLINK_SEQUENCE_HOPPING_ENABLED), RFMXLTE_ATTR_CELL_ID), RFMXLTE_ATTR_PUSCH_N_DMRS_1), RFMXLTE_ATTR_PUSCH_N_DMRS_2), and RFMXLTE_ATTR_PUSCH_DELTA_SEQUENCE_SHIFT) attributes, or if the measurement should automatically detect the values of these attributes. |

|RFMXLTE\_VAL\_AUTO\_DMRS\_DETECTION\_ENABLED\_FALSE (0) |The user-defined DMRS parameters are used.|
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_DMRS\_DETECTION\_ENABLED\_TRUE (1) |The DMRS parameters are automatically detected. Measurements returns an error if you set the RFMXLTE_ATTR_MODACC_SYNCHRONIZATION_MODE) attribute to RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_FRAME because it is not possible to get the frame boundary when RFmx automatically detects the DMRS parameters.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgDownlinkTestModel**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkTestModel (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 downlinkTestModel);
## **Purpose**
Configures the EUTRA test model type.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|downlinkTestModel|int32|Specifies the EUTRA test model type when you set the RFMXLTE_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE) attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. Refer to section 6.1.1 of the *3GPP 36.141* specification for more information regarding test model configurations. |

|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_1 (0) |Specifies an E-UTRA Test Model 1. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_2 (1) |Specifies an E-UTRA Test Model 1.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2 (2) |Specifies an E-UTRA Test Model 2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2A (3) |Specifies an E-UTRA Test Model 2a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2B (8) |Specifies an E-UTRA Test Model 2b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1 (4) |Specifies an E-UTRA Test Model 3.1. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1A (7) |Specifies an E-UTRA Test Mode 3.1a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1B (9) |Specifies an E-UTRA Test Model 3.1b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_2 (5) |Specifies an E-UTRA Test Model 3.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_3 (6) |Specifies an E-UTRA Test Model 3.3. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgDownlinkAutoCellIDDetectionEnabled**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkAutoCellIDDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoCellIDDetectionEnabled);
## **Purpose**
Configures whether the cell ID is configured by the user or auto-detected by the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoCellIDDetectionEnabled|int32|Specifies whether to enable autodetection the of cell ID. If signal being measured does not contain primary and secondary sync signal (PSS/SSS), autodetection of the cell ID is not possible. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgEMTCAnalysisEnabled**
int32 \_\_stdcall RFmxLTE\_CfgEMTCAnalysisEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 EMTCAnalysisEnabled);
## **Purpose**
Configures whether the component carrier contains an enhanced machine type communications (Cat-M1 or Cat-M2) transmission.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|EMTCAnalysisEnabled|int32|Specifies whether the component carrier contains an eMTC transmission. |

|RFMXLTE\_VAL\_EMTC\_ANALYSIS\_ENABLED\_FALSE (0) |The measurement considers the signal as LTE FDD/TDD transmission.|
| :- | :- |
|RFMXLTE\_VAL\_EMTC\_ANALYSIS\_ENABLED\_TRUE (1) |Detects the eMTC half duplex pattern, narrow band hopping, and eMTC guard symbols present in the uplink transmission. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Lte Array Configuration

# **RFmxLTE\_CfgComponentCarrierArray**
int32 \_\_stdcall RFmxLTE\_CfgComponentCarrierArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierBandwidth[], float64 componentCarrierFrequency[], int32 cellID[], int32 numberOfElements);
## **Purpose**
Configures an array of bandwidths, carrier offset frequencies, and cell IDs of component carriers.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|componentCarrierBandwidth|float64[]|Specifies the array of channel bandwidths of the signal being measured. |
|componentCarrierFrequency|float64[]|Specifies the array of offsets of the component carrier from the subblock center frequency that you configure in the RFMXLTE_ATTR_CENTER_FREQUENCY) attribute. This parameter is applicable only if you set the RFMXLTE_ATTR_COMPONENT_CARRIER_SPACING_TYPE) attribute to RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER. |
|cellID|int32[]|Specifies the array of the physical layer cell identities. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_CfgDownlinkTestModelArray**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkTestModelArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 downlinkTestModel[], int32 numberOfElements);
## **Purpose**
Configures the EUTRA test model type for each component carrier within the subblock.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|downlinkTestModel|int32[]|Specifies the array of EUTRA test model types when you set the RFMXLTE_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE) attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. Refer to section 6.1.1 of the *3GPP 36.141* specification for more information regarding test model configurations. |

|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_1 (0) |Specifies an E-UTRA Test Model 1. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_2 (1) |Specifies an E-UTRA Test Model 1.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2 (2) |Specifies an E-UTRA Test Model 2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2A (3) |Specifies an E-UTRA Test Model 2a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2B (8) |Specifies an E-UTRA Test Model 2b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1 (4) |Specifies an E-UTRA Test Model 3.1. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1A (7) |Specifies an E-UTRA Test Mode 3.1a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1B (9) |Specifies an E-UTRA Test Model 3.1b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_2 (5) |Specifies an E-UTRA Test Model 3.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_3 (6) |Specifies an E-UTRA Test Model 3.3. |

||||
| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_BuildSubblockString**
int32 \_\_stdcall RFmxLTE\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string to use as the selector string with the subblock configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_BuildCarrierString**
int32 \_\_stdcall RFmxLTE\_BuildCarrierString (char selectorString[], int32 carrierNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the carrier string to use as the selector string with the SEM and ACP carrier configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|carrierNumber|int32|Specifies the carrier number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_BuildClusterString**
int32 \_\_stdcall RFmxLTE\_BuildClusterString (char selectorString[], int32 clusterNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a cluster string to use as the selector string with the ModAcc cluster configuration or the fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|clusterNumber|int32|Specifies the cluster number. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

