# Configuration Functions
  - [**RFmxNR\_CfgRF**](#RFmxNR_CfgRF)
  - [**RFmxNR\_CfgFrequency**](#RFmxNR_CfgFrequency)
  - [**RFmxNR\_CfgFrequencyReference**](#RFmxNR_CfgFrequencyReference)
  - [**RFmxNR\_CfgReferenceLevel**](#RFmxNR_CfgReferenceLevel)
  - [**RFmxNR\_CfgExternalAttenuation**](#RFmxNR_CfgExternalAttenuation)
  - [**RFmxNR\_AutoLevel**](#RFmxNR_AutoLevel)
  - [**Trigger**](#trigger)
    - [**RFmxNR\_DisableTrigger**](#RFmxNR_DisableTrigger)
    - [**RFmxNR\_CfgDigitalEdgeTrigger**](#RFmxNR_CfgDigitalEdgeTrigger)
    - [**RFmxNR\_CfgIQPowerEdgeTrigger**](#RFmxNR_CfgIQPowerEdgeTrigger)
    - [**RFmxNR\_CfgSoftwareEdgeTrigger**](#RFmxNR_CfgSoftwareEdgeTrigger)
  - [**RFmxNR\_SendSoftwareEdgeTrigger**](#RFmxNR_SendSoftwareEdgeTrigger)
  - [**RFmxNR\_CfggNodeBCategory**](#RFmxNR_CfggNodeBCategory)
  - [**RFmxNR\_CfgRFAttenuation**](#RFmxNR_CfgRFAttenuation)
  - [**RFmxNR\_CfgMechanicalAttenuation**](#RFmxNR_CfgMechanicalAttenuation)
  - [**Modacc**](#modacc)
    - [**RFmxNR\_ModAccCfgMeasurementMode**](#RFmxNR_ModAccCfgMeasurementMode)
    - [**RFmxNR\_ModAccCfgNoiseCompensationEnabled**](#RFmxNR_ModAccCfgNoiseCompensationEnabled)
    - [**RFmxNR\_ModAccClearNoiseCalibrationDatabase**](#RFmxNR_ModAccClearNoiseCalibrationDatabase)
    - [**RFmxNR\_ModAccValidateCalibrationData**](#RFmxNR_ModAccValidateCalibrationData)
    - [**RFmxNR\_ModAccAutoLevel**](#RFmxNR_ModAccAutoLevel)
  - [**ACP**](#acp)
    - [**RFmxNR\_ACPCfgAveraging**](#RFmxNR_ACPCfgAveraging)
    - [**RFmxNR\_ACPCfgSweepTime**](#RFmxNR_ACPCfgSweepTime)
    - [**RFmxNR\_ACPCfgNoiseCompensationEnabled**](#RFmxNR_ACPCfgNoiseCompensationEnabled)
    - [**RFmxNR\_ACPCfgMeasurementMethod**](#RFmxNR_ACPCfgMeasurementMethod)
    - [**RFmxNR\_ACPCfgNumberOfEUTRAOffsets**](#RFmxNR_ACPCfgNumberOfEUTRAOffsets)
    - [**RFmxNR\_ACPCfgNumberOfUTRAOffsets**](#RFmxNR_ACPCfgNumberOfUTRAOffsets)
    - [**RFmxNR\_ACPCfgNumberOfNROffsets**](#RFmxNR_ACPCfgNumberOfNROffsets)
    - [**RFmxNR\_ACPCfgNumberOfENDCOffsets**](#RFmxNR_ACPCfgNumberOfENDCOffsets)
    - [**RFmxNR\_ACPCfgRBWFilter**](#RFmxNR_ACPCfgRBWFilter)
    - [**RFmxNR\_ACPCfgPowerUnits**](#RFmxNR_ACPCfgPowerUnits)
    - [**RFmxNR\_ACPValidateNoiseCalibrationData**](#RFmxNR_ACPValidateNoiseCalibrationData)
    - [**RFmxNR\_BuildSubblockString**](#RFmxNR_BuildSubblockString)
  - [**CHP**](#chp)
    - [**RFmxNR\_CHPCfgAveraging**](#RFmxNR_CHPCfgAveraging)
    - [**RFmxNR\_CHPCfgSweepTime**](#RFmxNR_CHPCfgSweepTime)
    - [**RFmxNR\_CHPCfgRBWFilter**](#RFmxNR_CHPCfgRBWFilter)
    - [**RFmxNR\_CHPValidateNoiseCalibrationData**](#RFmxNR_CHPValidateNoiseCalibrationData)
  - [**OBW**](#obw)
    - [**RFmxNR\_OBWCfgAveraging**](#RFmxNR_OBWCfgAveraging)
    - [**RFmxNR\_OBWCfgSweepTime**](#RFmxNR_OBWCfgSweepTime)
    - [**RFmxNR\_OBWCfgRBWFilter**](#RFmxNR_OBWCfgRBWFilter)
  - [**SEM**](#sem)
    - [**RFmxNR\_SEMCfgAveraging**](#RFmxNR_SEMCfgAveraging)
    - [**RFmxNR\_SEMCfgSweepTime**](#RFmxNR_SEMCfgSweepTime)
    - [**RFmxNR\_SEMCfgUplinkMaskType**](#RFmxNR_SEMCfgUplinkMaskType)
    - [**RFmxNR\_SEMCfgComponentCarrierRatedOutputPower**](#RFmxNR_SEMCfgComponentCarrierRatedOutputPower)
    - [**RFmxNR\_SEMCfgNumberOfOffsets**](#RFmxNR_SEMCfgNumberOfOffsets)
    - [**RFmxNR\_SEMCfgOffsetFrequency**](#RFmxNR_SEMCfgOffsetFrequency)
    - [**RFmxNR\_SEMCfgOffsetBandwidthIntegral**](#RFmxNR_SEMCfgOffsetBandwidthIntegral)
    - [**RFmxNR\_SEMCfgOffsetRBWFilter**](#RFmxNR_SEMCfgOffsetRBWFilter)
    - [**RFmxNR\_SEMCfgOffsetLimitFailMask**](#RFmxNR_SEMCfgOffsetLimitFailMask)
    - [**RFmxNR\_SEMCfgOffsetAbsoluteLimit**](#RFmxNR_SEMCfgOffsetAbsoluteLimit)
    - [**RFmxNR\_SEMCfgOffsetRelativeLimit**](#RFmxNR_SEMCfgOffsetRelativeLimit)
    - [**Array Vis**](#array-vis)
      - [**RFmxNR\_SEMCfgComponentCarrierRatedOutputPowerArray**](#RFmxNR_SEMCfgComponentCarrierRatedOutputPowerArray)
      - [**RFmxNR\_SEMCfgOffsetFrequencyArray**](#RFmxNR_SEMCfgOffsetFrequencyArray)
      - [**RFmxNR\_SEMCfgOffsetBandwidthIntegralArray**](#RFmxNR_SEMCfgOffsetBandwidthIntegralArray)
      - [**RFmxNR\_SEMCfgOffsetRBWFilterArray**](#RFmxNR_SEMCfgOffsetRBWFilterArray)
      - [**RFmxNR\_SEMCfgOffsetLimitFailMaskArray**](#RFmxNR_SEMCfgOffsetLimitFailMaskArray)
      - [**RFmxNR\_SEMCfgOffsetAbsoluteLimitArray**](#RFmxNR_SEMCfgOffsetAbsoluteLimitArray)
      - [**RFmxNR\_SEMCfgOffsetRelativeLimitArray**](#RFmxNR_SEMCfgOffsetRelativeLimitArray)
    - [**RFmxNR\_BuildSubblockString**](#RFmxNR_BuildSubblockString)
    - [**RFmxNR\_BuildOffsetString**](#RFmxNR_BuildOffsetString)
  - [**Pvt**](#pvt)
    - [**RFmxNR\_PVTCfgAveraging**](#RFmxNR_PVTCfgAveraging)
    - [**RFmxNR\_PVTCfgMeasurementMethod**](#RFmxNR_PVTCfgMeasurementMethod)
    - [**RFmxNR\_PVTCfgOFFPowerExclusionPeriods**](#RFmxNR_PVTCfgOFFPowerExclusionPeriods)
# **RFmxNR\_CfgRF**
int32 \_\_stdcall RFmxNR\_CfgRF (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency, float64 referenceLevel, float64 externalAttenuation);
## **Purpose**
Configures the RF attributes of the signal specified by the selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|centerFrequency|float64|Specifies the center frequency of the acquired RF signal for a single carrier. This value is expressed in Hz. The parameter specifies the reference frequency of the subblock for intra-band carrier aggregation. Depending on the [RFMXNR_ATTR_SUBBLOCK_FREQUENCY_DEFINITION](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SUBBLOCK_FREQUENCY_DEFINITION.html'\)) attribute, the center frequency can either be an absolute frequency or relative to the absolute frequency of the center frequency of the first subblock. All component carrier frequencies within the subblock are defined with respect to this frequency. The default value of this parameter is hardware dependent. |
|referenceLevel|float64|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and *Vpk-pk* for baseband devices. The default value of this parameter is hardware dependent. |
|externalAttenuation|float64|Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the RF Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgFrequency**
int32 \_\_stdcall RFmxNR\_CfgFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency);
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to this frequency. 
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|centerFrequency|float64|Specifies the center frequency of the acquired RF signal for a single carrier. This value is expressed in Hz. The parameter specifies the reference frequency of the subblock for intra-band carrier aggregation. Depending on the [RFMXNR_ATTR_SUBBLOCK_FREQUENCY_DEFINITION](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SUBBLOCK_FREQUENCY_DEFINITION.html'\)) attribute, the center frequency can either be an absolute frequency or relative to the absolute frequency of the center frequency of the first subblock. All component carrier frequencies within the subblock are defined with respect to this frequency. The default value of this parameter is hardware dependent. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgFrequencyReference**
int32 \_\_stdcall RFmxNR\_CfgFrequencyReference (niRFmxInstrHandle instrumentHandle, char channelName[], char frequencyReferenceSource[], float64 frequencyReferenceFrequency); 
## **Purpose**
Configures the Reference Clock and the frequency reference source.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgFrequencyReference function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL. |
|frequencyReferenceSource|char[]|Specifies the frequency reference source. |

|RFMXNR\_VAL\_ONBOARD\_CLOCK\_STR (OnboardClock)|<p>NI 5663/5663E: The RFmx driver locks the NI 5663/5663E to the NI 5652 LO source onboard clock. Connect the REF OUT2 connector (if it exists) on the NI 5652 to the NI 5622 CLK IN terminal. On versions of the NI 5663/5663E that lack a REF OUT2 connector on the NI 5652, connect the REF IN/OUT connector on the NI 5652 to the NI 5622 CLK IN terminal. </p><p>NI 5665: The RFmx driver locks the NI 5665 to the NI 5653 LO source onboard clock. Connect the 100 MHz REF OUT terminal on the NI 5653 to the NI 5622CLK IN terminal. </p><p>NI 5668R: Lock the NI 5668R to the NI 5653 LO SOURCE onboard clock. Connect the LO2 OUT connector on the NI 5606 to the CLK IN connector on the NI 5624R.</p><p>NI 5644R/5645R/5646R: The RFmx driver locks the device to its onboard clock.</p>|
| :- | :- |
|RFMXNR\_VAL\_REF\_IN\_STR (RefIn)|<p>NI 5663/5663E: Connect the external signal to the NI 5652 REF IN/OUT connector. Connect the REF OUT2 connector (if it exists) on the NI 5652 to the NI 5622 CLK IN terminal. </p><p>NI 5665: Connect the external signal to the NI 5653 REF IN connector. Connect the 100 MHz REF OUT terminal on the NI 5653 to the NI 5622 CLK IN connector. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal. </p><p>NI 5668R: Connect the external signal to the NI 5653 REF IN connector. Connect the LO2 OUT on the NI 5606 to the CLK IN connector on the NI 5622. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal.</p><p>NI 5644R/5645R/5646R: The RFmx driver locks the device to the signal at the external REF IN connector.</p>|
|RFMXNR\_VAL\_PXI\_CLK\_STR(PXI\_Clk)|<p>NI 5668R: Lock the NI 5653 to the PXI backplane clock. Connect the NI 5606 LO2 OUT to the LO2 IN connector on the NI 5624R.</p><p>NI 5644R/5645R/5646R, NI 5663/5663E/5665: The RFmx driver locks these devices to the PXI backplane clock.</p>|
|RFMXNR\_VAL\_CLK\_IN\_STR (ClkIn)|<p>NI 5663/5663E: The RFmx driver locks the NI 5663/5663E to an external 10 MHz signal. Connect the external signal to the NI 5622 CLK IN connector, and connect the NI 5622 CLK OUT connector to the REF IN/OUT connector on the NI 5652. </p><p>NI 5665: The RFmx driver locks the NI 5665 to an external 100 MHz signal. Connect the external signal to the NI 5622 CLK IN connector, and connect the NI 5622 CLK OUT connector to the REF IN connector on the NI 5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>NI 5668R: Lock the NI 5668R to an external 100 MHz signal. Connect the external signal to the CLK IN connector on the NI 5624R, and connect the NI 5624R CLK OUT connector to the REF IN connector on the NI 5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>NI 5644R/5645R/5646R: This configuration does not apply to the NI 5644R/5645R/5646R.</p>|

| :- | :- | :- |
|frequencyReferenceFrequency|float64|Specifies the Reference Clock rate when you set the **frequencyReferenceSource** parameter to RFMXNR\_VAL\_CLK\_IN\_STR or RFMXNR\_VAL\_REF\_IN\_STR. This value is expressed in Hz.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgReferenceLevel**
int32 \_\_stdcall RFmxNR\_CfgReferenceLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 referenceLevel);
## **Purpose**
Configures the reference level which represents the maximum expected power of an RF input signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|referenceLevel|float64|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and *Vpk-pk* for baseband devices. The default value of this parameter is hardware dependent. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgExternalAttenuation**
int32 \_\_stdcall RFmxNR\_CfgExternalAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 externalAttenuation);
## **Purpose**
Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|externalAttenuation|float64|Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the RF Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_AutoLevel**
int32 \_\_stdcall RFmxNR\_AutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval, float64\* referenceLevel);
## **Purpose**
Examines the input signal to calculate the peak power level and sets it as the value of the [RFMXNR_ATTR_REFERENCE_LEVEL](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_REFERENCE_LEVEL.html'\)) attribute. Use this function to calculate an approximate setting for the reference level. 
The RFmxNR Auto Level function completes the following tasks:
When using NI-PXIe 5663, NI-PXIe 5665, or NI-PXIe 5668R device, NI recommends that you set an appropriate value for mechanical attenuation before calling the RFmxNR Auto Level function. Setting an appropriate value for mechanical attenuation reduces the number of times the attenuator settings are changed by this function; thus reducing wear and tear, and maximizing the life time of the attenuator. 

1. Resets the mixer level, mixer level offset, and IF output power offset. 
1. Sets the starting reference level to the maximum reference level supported by the device based on the current RF attenuation, mechanical attenuation, and preamplifier enabled settings.
1. Iterates to adjust the reference level based on the input signal peak power. 
1. Uses immediate triggering and restores the trigger settings back to user setting after the execution.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|measurementInterval|float64|Specifies the acquisition length. This value is expressed in seconds. Use this value to compute the number of samples to acquire from the signal analyzer. <br>Auto Level function does not use any trigger for acquisition. It ignores the user-configured trigger attributes. NI recommends that you set a sufficiently high measurement interval to ensure that the acquired waveform is at least as long as one period of the signal.|
|*Output*|||
|Name|Type|Description|
|referenceLevel|float64\*|Returns the estimated peak power level of the input signal. This value is expressed in dBm. The default value of this parameter is hardware dependent. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Trigger

# **RFmxNR\_DisableTrigger**
int32 \_\_stdcall RFmxNR\_DisableTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Configures the device to not wait for a trigger to mark a reference point within a record. This function defines the signal triggering as immediate.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgDigitalEdgeTrigger**
int32 \_\_stdcall RFmxNR\_CfgDigitalEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char digitalEdgeSource[], int32 digitalEdge, float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a digital edge trigger and then marks a reference point within the record.
Spectral measurements are sometimes implemented with multiple acquisitions and therefore will require that digital triggers are sent for each acquisition. Multiple factors, including the desired span versus the realtime bandwidth of the hardware, affect the number of acquisitions. NI recommends repeating the generation until the measurement is completed in order to ensure that all the acquisitions are triggered. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|digitalEdgeSource|char[]|Specifies the source terminal for the digital edge trigger. This parameter is used when you set the [RFMXNR_ATTR_TRIGGER_TYPE](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_TRIGGER_TYPE.html'\)) attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. The default value of this parameter is hardware dependent. |

|RFMXNR\_VAL\_PFI0\_STR (PFI0) |The trigger is received on PFI 0.|
| :- | :- |
|RFMXNR\_VAL\_PFI1\_STR (PFI1) |The trigger is received on PFI 1.|
|RFMXNR\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0) |The trigger is received on PXI trigger line 0.|
|RFMXNR\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1) |The trigger is received on PXI trigger line 1.|
|RFMXNR\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2) |The trigger is received on PXI trigger line 2.|
|RFMXNR\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3) |The trigger is received on PXI trigger line 3.|
|RFMXNR\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4) |The trigger is received on PXI trigger line 4.|
|RFMXNR\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5) |The trigger is received on PXI trigger line 5.|
|RFMXNR\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6) |The trigger is received on PXI trigger line 6.|
|RFMXNR\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7) |The trigger is received on PXI trigger line 7.|
|RFMXNR\_VAL\_PXI\_STAR\_STR (PXI\_STAR) |The trigger is received on the PXI star trigger line.|
|RFMXNR\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB) |The trigger is received on the PXIe DStar B trigger line.|
|RFMXNR\_VAL\_TIMER\_EVENT\_STR (TimerEvent) |The trigger is received from the timer event.|

| :- | :- | :- |
|digitalEdge|int32|Specifies the source terminal for the digital edge trigger. This parameter is used when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. |

|RFMXNR\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0) |The trigger asserts on the rising edge of the signal.|
| :- | :- |
|RFMXNR\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1) |The trigger asserts on the falling edge of the signal.|

| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires post-trigger samples. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgIQPowerEdgeTrigger**
int32 \_\_stdcall RFmxNR\_CfgIQPowerEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char IQPowerEdgeSource[], int32 IQPowerEdgeSlope, float64 IQPowerEdgeLevel, float64 triggerDelay, int32 triggerMinQuietTimeMode, float64 triggerMinQuietTimeDuration, int32 IQPowerEdgeLevelType, int32 enableTrigger);
## **Purpose**
Configures the device to wait for the complex power of the I/Q data to cross the specified threshold and then marks a reference point within the record. 
To trigger on bursty signals, specify a minimum quiet time, which ensures that the trigger does not occur in the middle of the burst signal. The quiet time must be set to a value smaller than the time between bursts, but large enough to ignore power changes within a burst.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|IQPowerEdgeSource|char[]|Specifies the channel from which the device monitors the trigger. This parameter is used only when you set the [RFMXNR_ATTR_TRIGGER_TYPE](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_TRIGGER_TYPE.html'\)) attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. The default value of this parameter is hardware dependent. |
|IQPowerEdgeSlope|int32|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This parameter is used only when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |
|IQPowerEdgeLevel|float64|Specifies the power level at which the device triggers. This value is expressed in dB when you set the **IQPowerEdgeLevelType** parameter to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE, and this value is expressed in dBm when you set the **IQPowerEdgeLevelType** parameter to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this parameter, taking into consideration the specified slope. This parameter is used only when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. The default value of this parameter is hardware dependent. |
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires post-trigger samples. |
|triggerMinQuietTimeMode|int32|Specifies whether the measurement computes the minimum quiet time used for triggering. |

|RFMXNR\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0) |The minimum quiet time for triggering is the value of the **minQuietTime** parameter. |
| :- | :- |
|RFMXNR\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1) |The measurement computes the minimum quiet time used for triggering.|

| :- | :- | :- |
|triggerMinQuietTimeDuration|float64|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds. If you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level.|
|IQPowerEdgeLevelType|int32|Specifies the reference for the**IQPowerEdgeLevel** parameter. The **IQPowerEdgeLevelType** parameter is used only when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |

|RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0) |The IQ Power Edge Level attribute is relative to the value of the [RFMXNR_ATTR_REFERENCE_LEVEL](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_REFERENCE_LEVEL.html'\)) attribute.|
| :- | :- |
|RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1) |The IQ Power Edge Level attribute specifies the absolute power.|

| :- | :- | :- |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxNR\_CfgSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a software trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires post-trigger samples. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SendSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxNR\_SendSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Sends a trigger to the device when you use the RFmxNR\_CfgTrigger function to choose a software version of a trigger and the device is waiting for the trigger to be sent. You can also use this function to override a hardware trigger.
This function returns an error in the following situations:

- You configure an invalid trigger. 
- You have not previously called the [RFmxNR_Initiate](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_Initiate.html'\)) function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfggNodeBCategory**
int32 \_\_stdcall RFmxNR\_CfggNodeBCategory (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 gNodeBCategory);
## **Purpose**
Configures the gNodeB Category of the signal being measured. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|gNodeBCategory|int32|Specifies the downlink gNodeB (Base station) category. Refer to *3GPP 38.104* specification for more information about gNodeB Category. |

|RFMXNR\_VAL\_GNODEB\_CATEGORY\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_A (0) |Specifies that gNodeB is of type Wide Area Base Station - Category A.|
| :- | :- |
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION1 (1) |Specifies that gNodeB is of type Wide Area Base Station - Category B Option1.|
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION2 (2) |Specifies that gNodeB is of type Wide Area Base Station - Category B Option2.|
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_LOCAL\_AREA\_BASE\_STATION (3) |Specifies that gNodeB is of type Local Area Base Station.|
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_MEDIUM\_RANGE\_BASE\_STATION (5) |Specifies that gNodeB is of type Medium Range Base Station.|
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_FR2\_CATEGORY\_A (6) |Specifies that gNodeB is of type FR2 Category A.|
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_FR2\_CATEGORY\_B (7) |Specifies that gNodeB is of type FR2 Category B.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgRFAttenuation**
int32 \_\_stdcall RFmxNR\_CfgRFAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 RFAttenuationAuto, float64 RFAttenuationValue);
## **Purpose**
Configures the nominal attenuation and the RFmx driver setting.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgRFAttenuation function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL. |
|RFAttenuationAuto|int32|Specifies whether the RFmx driver computes the RF attenuation. |

|RFMXNR\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE(0)|Specifies that the RFmx driver uses the value configured using the **RFAttenuationValue** parameter.|
| :- | :- |
|RFMXNR\_VAL\_RF\_ATTENUATION\_AUTO\_TRUE(1)|Specifies that the RFmx driver computes the RF attenuation.|

| :- | :- | :- |
|RFAttenuationValue|float64|Specifies the nominal attenuation setting for all attenuators before the first mixer in the RF signal chain when you set the **RFAttenuationAuto** parameter to RFMXNR\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CfgMechanicalAttenuation**
int32 \_\_stdcall RFmxNR\_CfgMechanicalAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 mechanicalAttenuationAuto, float64 mechanicalAttenuationValue); 
## **Purpose**
Configures the mechanical attenuation and the RFmx driver attenuation hardware settings.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgMechanicalAttenuation function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|mechanicalAttenuationAuto|int32|Specifies whether the RFmx driver chooses an attenuation setting based on the hardware settings. |

|RFMXNR\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE(0)|Specifies that the RFmx driver uses the value configured in the **mechanicalAttenuationValue** parameter.|
| :- | :- |
|RFMXNR\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_TRUE(1)|Specifies that the measurement computes the mechanical attenuation.|

| :- | :- | :- |
|mechanicalAttenuationValue|float64|Specifies the level of mechanical attenuation for the RF path. This value is expressed in dB.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Modacc

# **RFmxNR\_ModAccCfgMeasurementMode**
int32 \_\_stdcall RFmxNR\_ModAccCfgMeasurementMode (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMode);
## **Purpose**
Configures the measurement mode for the ModAcc measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|measurementMode|int32|Specifies whether the measurement should calibrate the noise floor of the analyzer or perform the ModAcc measurement. |

|RFMXNR\_VAL\_MODACC\_MEASUREMENT\_MODE\_MEASURE (0) |The ModAcc measurement is performed on the acquired signal. |
| :- | :- |
|RFMXNR\_VAL\_MODACC\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1) |The ModAcc measurement measures the noise floor of the instrument across the frequency range of interest determined by the carrier frequency and channel bandwidth. In this mode, the measurement expects that the signal generator to be turned off and checks whether no signal power is detected at the RF In port of the analyzer beyond a certain threshold. All scalar results and traces are invalid in this mode. Even if the instrument noise floor is previously calibrated, the measurement performs all the required acquisitions and overwrites any pre-existing noise floor calibration data. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ModAccCfgNoiseCompensationEnabled**
int32 \_\_stdcall RFmxNR\_ModAccCfgNoiseCompensationEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseCompensationEnabled);
## **Purpose**
Configures whether to enable EVM noise compensation for the ModAcc measurement.
**supporteddevices:**PXIe-5830/5831/5832/5646/5840/5841.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|noiseCompensationEnabled|int32|Specifies whether the contribution of the instrument noise is compensated for EVM computation. |

|RFMXNR\_VAL\_MODACC\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0) |Disables instrument noise compensation for EVM results.|
| :- | :- |
|RFMXNR\_VAL\_MODACC\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1) |Enables instrument noise compensation for EVM results. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ModAccClearNoiseCalibrationDatabase**
int32 \_\_stdcall RFmxNR\_ModAccClearNoiseCalibrationDatabase (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Clears the noise calibration database used for EVM noise compensation.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ModAccValidateCalibrationData**
int32 \_\_stdcall RFmxNR\_ModAccValidateCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* calibrationDataValid);
## **Purpose**
Specifies whether calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|calibrationDataValid|int32\*|Returns whether the calibration data is valid. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ModAccAutoLevel**
int32 \_\_stdcall RFmxNR\_ModAccAutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout);
## **Purpose**
Performs the user-configured ModAcc measurement at multiple reference levels relative to the user-configured Reference Level attribute and configures the reference level corresponding to the lowest ModAcc Results Composite RMS EVM Mean result. 
This function only measures at the reference levels that do not result in an ADC or OSP overflow when you set the ModAcc Auto Level Allow Overflow attribute to **false**. If you set the ModAcc Auto Level Allow Overflow attribute to **true**, this function measures at a few reference levels beyond the overflow. 
This function expects:
Auto level needs to be performed again if the input signal or RFmx configuration changes.
For repeatable results, you must make sure that the ModAcc measurement is repeatable.
This function measures EVM at reference levels starting at an integer at least 1 dB above the value you configure for the Reference Level attribute, extending upto 12 dB lower when you set the ModAcc Auto Level Allow Overflow attribute to **false**, and up to 17 dB lower when you set the ModAcc Auto Level Allow Overflow attribute to **true** with a step size of 0.5 dB.
When you use this function with the ModAcc Noise Comp Enabled attribute set to **true**, you need to make sure that valid noise calibration data is available for the above measurements. 

- A valid ModAcc measurement configuration
- Reference Level attribute set to peak power of the signal
- Repetitive signals at the analyzer's input along with trigger settings that measure the same portion of the waveform every time the measurement is performed
- No other measurements are running in parallel
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# ACP

# **RFmxNR\_ACPCfgAveraging**
int32 \_\_stdcall RFmxNR\_ACPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the ACP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXNR\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXNR\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXNR\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations, but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgSweepTime**
int32 \_\_stdcall RFmxNR\_ACPCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement sets the sweep time. |

|RFMXNR\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXNR\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement calculates the sweep time internally. For DL, the sweep time is calculated based on the value of the [RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH.html'\)) attribute, and for UL, it uses a sweep time of 1 ms.|

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXNR\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgNoiseCompensationEnabled**
int32 \_\_stdcall RFmxNR\_ACPCfgNoiseCompensationEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseCompensationEnabled);
## **Purpose**
Configures compensation of the channel powers for the inherent noise floor of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|noiseCompensationEnabled|int32|Specifies whether to enable compensation of the channel powers for the inherent noise floor of the signal analyzer. |

|RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0) |Disables compensation of the channel powers for the noise floor of the signal analyzer.|
| :- | :- |
|RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1) |Enables compensation of the channel powers for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the ACP measurement and cached for future use. If signal analyzer or measurement parameters change, noise floors are remeasured.<br>**supportedDevices**: PXIe-5663/5665/5668R, PXIe-5830/5831/5832|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgMeasurementMethod**
int32 \_\_stdcall RFmxNR\_ACPCfgMeasurementMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMethod);
## **Purpose**
Configures the method for performing the ACP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|measurementMethod|int32|Specifies the method for performing the ACP measurement. |

|RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL (0) |The ACP measurement acquires the spectrum using the same signal analyzer setting across frequency bands. Use this method when measurement speed is desirable over higher dynamic range.|
| :- | :- |
|RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1) |The ACP measurement acquires the spectrum using the hardware-specific optimizations for different frequency bands. Use this method to get the best dynamic range. **supportedDevices**:PXIe-5665/5668R|
|RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT (2) |The ACP measurement acquires all the samples specified by the [RFMXNR_ATTR_ACP_SWEEP_TIME_INTERVAL](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_SWEEP_TIME_INTERVAL.html'\)) attribute and divides them in to smaller chunks of equal size defined by the [RFMXNR_ATTR_ACP_SEQUENTIAL_FFT_SIZE](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_SEQUENTIAL_FFT_SIZE.html'\)) attribute. FFT is computed for each chunk. The resultant FFTs are averaged to get the spectrum used to compute the ACP. If the total acquired samples is not an integer multiple of the FFT size, the remaining samples at the end of the acquisition are not used. Use this method to optimize for speed. The accuracy of results may be reduced when using this measurement method.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgNumberOfEUTRAOffsets**
int32 \_\_stdcall RFmxNR\_ACPCfgNumberOfEUTRAOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfEUTRAOffsets);
## **Purpose**
Configures the number of E-UTRA adjacent channels of the subblock.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|numberOfEUTRAOffsets|int32|Specifies the number of E-UTRA adjacent channel offsets to be configured at offset positions. For downlink ACP measurement in frequency range 2, and for uplink ACP measurement, this parameter has to be 0. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgNumberOfUTRAOffsets**
int32 \_\_stdcall RFmxNR\_ACPCfgNumberOfUTRAOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfUTRAOffsets);
## **Purpose**
Configures the number of UTRA adjacent channels of the subblock.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|numberOfUTRAOffsets|int32|Specifies the number of UTRA adjacent channel offsets to be configured at offset positions. For uplink ACP measurement in frequency range 2, and for downlink ACP measurement, this parameter has to be 0. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgNumberOfNROffsets**
int32 \_\_stdcall RFmxNR\_ACPCfgNumberOfNROffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfNROffsets);
## **Purpose**
Configures the number of NR adjacent channels of the subblock.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|numberOfNROffsets|int32|Specifies the number of NR adjacent channel offsets to be configured at offset positions. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgNumberOfENDCOffsets**
int32 \_\_stdcall RFmxNR\_ACPCfgNumberOfENDCOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfENDCOffsets);
## **Purpose**
Configures the number of ENDC adjacent channels of the subblock.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. The default is "subblock0".<br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|numberOfENDCOffsets|int32|Specifies the number of ENDC adjacent channel offsets to be configured at offset positions. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgRBWFilter**
int32 \_\_stdcall RFmxNR\_ACPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType);
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. |

|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0) |The measurement uses the RBW that you specify in the **RBW** parameter.|
| :- | :- |
|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1) |The measurement computes the RBW.|

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth of the RBW filter, used to sweep the acquired signal, when you set the **RBWAuto** parameter to RFMXNR\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz. |
|RBWFilterType|int32|Specifies the shape of the RBW filter. |

|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |An RBW filter with a Gaussian response is applied.|
|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FLAT (2) |An RBW filter with a flat response is applied.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPCfgPowerUnits**
int32 \_\_stdcall RFmxNR\_ACPCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 powerUnits);
## **Purpose**
Configures the unit for absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|powerUnits|int32|Specifies the unit of absolute power. |

|RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM (0) |Indicates that the absolute power is expressed in dBm.|
| :- | :- |
|RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ (1) |Indicates that the absolute power is expressed in dBm/Hz.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ACPValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxNR\_ACPValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
## **Purpose**
Indicates whether the ACP noise calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|noiseCalibrationDataValid|int32\*|Returns whether the calibration data is valid. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_BuildSubblockString**
int32 \_\_stdcall RFmxNR\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the non-contiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# CHP

# **RFmxNR\_CHPCfgAveraging**
int32 \_\_stdcall RFmxNR\_CHPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the CHP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXNR\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXNR\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXNR\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations, but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CHPCfgSweepTime**
int32 \_\_stdcall RFmxNR\_CHPCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement sets the sweep time. |

|RFMXNR\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXNR\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement calculates the sweep time internally. For DL, the sweep time is calculated based on the value of the [RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH.html'\)) attribute, and for UL, it uses a sweep time of 1 ms.|

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXNR\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CHPCfgRBWFilter**
int32 \_\_stdcall RFmxNR\_CHPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType);
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. |

|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0) |The measurement uses the RBW that you specify in the **RBW** parameter.|
| :- | :- |
|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1) |The measurement computes the RBW.|

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth of the RBW filter, used to sweep the acquired signal, when you set the **RBWAuto** parameter to RFMXNR\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz. |
|RBWFilterType|int32|Specifies the shape of the RBW filter. |

|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |An RBW filter with a Gaussian response is applied.|
|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FLAT (2) |An RBW filter with a flat response is applied.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CHPValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxNR\_CHPValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
## **Purpose**
Indicates whether the CHP noise calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|noiseCalibrationDataValid|int32\*|Returns whether the calibration data is valid. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# OBW

# **RFmxNR\_OBWCfgAveraging**
int32 \_\_stdcall RFmxNR\_OBWCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the OBW measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXNR\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXNR\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXNR\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations, but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_OBWCfgSweepTime**
int32 \_\_stdcall RFmxNR\_OBWCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement sets the sweep time. |

|RFMXNR\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXNR\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement calculates the sweep time internally. For DL, the sweep time is calculated based on the value of the [RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH.html'\)) attribute, and for UL, it uses a sweep time of 1 ms.|

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXNR\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_OBWCfgRBWFilter**
int32 \_\_stdcall RFmxNR\_OBWCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType);
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. |

|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0) |The measurement uses the RBW that you specify in the **RBW** parameter.|
| :- | :- |
|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1) |The measurement computes the RBW.|

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth of the RBW filter, used to sweep the acquired signal, when you set the **RBWAuto** parameter to RFMXNR\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz. |
|RBWFilterType|int32|Specifies the shape of the RBW filter. |

|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |An RBW filter with a Gaussian response is applied.|
|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FLAT (2) |An RBW filter with a flat response is applied.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# SEM

# **RFmxNR\_SEMCfgAveraging**
int32 \_\_stdcall RFmxNR\_SEMCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the SEM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXNR\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXNR\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations, but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgSweepTime**
int32 \_\_stdcall RFmxNR\_SEMCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement sets the sweep time. |

|RFMXNR\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement calculates the sweep time internally. For DL, the sweep time is calculated based on the value of the [RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH.html'\)) attribute, and for UL, it uses a sweep time of 1 ms.|

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXNR\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgUplinkMaskType**
int32 \_\_stdcall RFmxNR\_SEMCfgUplinkMaskType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 uplinkMaskType);
## **Purpose**
Configures the standard defined mask type that has to be used in the measurement for uplink. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|uplinkMaskType|int32|Specifies the spectrum emission mask used in the measurement for uplink. You must set the mask type to **custom** to configure the custom offset masks. Refer to section 6.5.2 of the *3GPP 38.101* specification for more information about standard-defined mask types. |

|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL (0) |The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.2-1 in section 6.5.2 of the *3GPP TS 38.101-1* specification, Table 6.5.2.1-1 and 6.5A.2.1-1 in section 6.5.2 of the *3GPP TS 38.101-2* specification and Table 6.5B.2.1.1-1 in section 6.5B of the *3GPP TS 38.101-3* specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.1.5-1, 6.6.2.1.5-2, 6.6.2.1A.1.5-1, and 6.6.2.1A.1.5-2 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS35 (1) |The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.1-1 in section 6.5.2 of the *3GPP TS 38.101-1* specification and Table 6.5B.2.1.2.1-1 in section 6.5B of the *3GPP TS 38.101-3* specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.5-1 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CUSTOM (2) |You need to configure the [RFMXNR_ATTR_SEM_NUMBER_OF_OFFSETS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_NUMBER_OF_OFFSETS.html'\)), [RFMXNR_ATTR_SEM_OFFSET_START_FREQUENCY](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_START_FREQUENCY.html'\)), [RFMXNR_ATTR_SEM_OFFSET_STOP_FREQUENCY](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_STOP_FREQUENCY.html'\)), [RFMXNR_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START.html'\)), [RFMXNR_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP.html'\)), [RFMXNR_ATTR_SEM_OFFSET_SIDEBAND](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_SIDEBAND.html'\)), [RFMXNR_ATTR_SEM_OFFSET_RBW_FILTER_BANDWIDTH](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_RBW_FILTER_BANDWIDTH.html'\)), [RFMXNR_ATTR_SEM_OFFSET_RBW_FILTER_TYPE](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_RBW_FILTER_TYPE.html'\)), and [RFMXNR_ATTR_SEM_OFFSET_BANDWIDTH_INTEGRAL](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_OFFSET_BANDWIDTH_INTEGRAL.html'\)) attributes for each offset.|
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS03 (3) |TThe measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.3-1 in section 6.5.2 of the *3GPP TS 38.101-1* specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.1-1 and 6.6.2.2.5.1-2 in section 6.6.2 of the *3GPP TS 36.521-1* specification. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS04 (4) |The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.5.2.3.2-3 in section 6.5.2 of the *3GPP TS 38.101-1* specification. Subcarrier spacing can be configured through [RFMXNR_ATTR_BANDWIDTH_PART_SUBCARRIER_SPACING](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_BANDWIDTH_PART_SUBCARRIER_SPACING.html'\)) attribute. Subcarrier spacing corresponding to first bandwidth part is used for computing mask. Transform precoding can be configured through [RFMXNR_ATTR_PUSCH_TRANSFORM_PRECODING_ENABLED](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_PUSCH_TRANSFORM_PRECODING_ENABLED.html'\)) attribute. Transform precoding corresponding to first bandwidth part is used for computing mask. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.3.2-3 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS06 (5) |The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.4-1 in section 6.5.2 of the *3GPP TS 38.101-1* specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.3-1 and 6.6.2.2.5.3-2 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS21 (6) |The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.3-1 in section 6.5.2 of the *3GPP TS 38.101-1* specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.1-1 and 6.6.2.2.5.1-2 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS27 (7) |The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.8-1 in section 6.5.2 of the *3GPP TS 38.101-1* specification. In case of intra-band contiguous CA consisting of at least one subblock with all NR carriers, for the NR subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.2A.2.3.2.1-1 in section 6.5A.2.3 of the *3GPP TS 38.101-1* specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.3.4-1 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgComponentCarrierRatedOutputPower**
int32 \_\_stdcall RFmxNR\_SEMCfgComponentCarrierRatedOutputPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierRatedOutputPower);
## **Purpose**
Configures the rated output power (Prated, x) of the component carrier.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|componentCarrierRatedOutputPower|float64|Specifies the rated output power (Prated, x), which is used only to choose the limit table for medium range base station, FR2 Category A and FR2 Category B. This value is expressed in dBm. This parameter will be considered when you set the [RFMXNR_ATTR_LINK_DIRECTION](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_LINK_DIRECTION.html'\)) attribute to RFMXNR\_VAL\_LINK\_DIRECTION\_DOWNLINK, [RFMXNR_ATTR_SEM_DOWNLINK_MASK_TYPE](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_DOWNLINK_MASK_TYPE.html'\)) attribute to RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_STANDARD, and [RFMXNR_ATTR_GNODEB_CATEGORY](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_GNODEB_CATEGORY.html'\)) attribute to RFMXNR\_VAL\_GNODEB\_CATEGORY\_MEDIUM\_RANGE\_BASE\_STATION or FR2 Category A or FR2 Category B. For more details please refer to section 6.6.4 and section 9.7.4 of *3GPP 38.104* specification. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgNumberOfOffsets**
int32 \_\_stdcall RFmxNR\_SEMCfgNumberOfOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfOffsets);
## **Purpose**
Configures the number of offset segments for the SEM measurement.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|numberOfOffsets|int32|Specifies the number of SEM offset segments. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetFrequency**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetStartFrequency, float64 offsetStopFrequency, int32 offsetSideband);
## **Purpose**
Configures the start and stop frequencies and the sideband of an offset segment. 
Use "offset<*k*>" or "subblock<*n*>" or "subblock<*n*>/offset<*k*>" as the selector string to configure or read this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|offsetStartFrequency|float64|Specifies the start frequency of an offset segment relative to the component carrier bandwidth edge (single carrier) or subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz. |
|offsetStopFrequency|float64|Specifies the stop frequency of an offset segment relative to the component carrier bandwidth edge (single carrier) or subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz. |
|offsetSideband|int32|Specifies whether the offset segment is present either on one side or on both sides of a carrier. |

|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0) |Configures a lower offset segment to the left of the leftmost carrier.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1) |Configures an upper offset segment to the right of the rightmost carrier.|
|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2) |Configures both the negative and the positive offset segments.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetBandwidthIntegral**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetBandwidthIntegral (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 bandwidthIntegral);
## **Purpose**
Configures the bandwidth integral of the offset segments.
Use "offset<*k*>" or "subblock<*n*>" or "subblock<*n*>/offset<*k*>" as the selector string to configure or read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, carrier number, and offset number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>"signal::sig1/result::r1/subblock0/offset0"<br>"result::r1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|bandwidthIntegral|int32|Specifies the resolution of a spectrum to compare with the spectral mask limits as an integer multiple of the RBW. When you set this parameter to a value greater than 1, the measurement acquires the spectrum with a narrow resolution and then processes it digitally to get a wider resolution that is equal to the product of a bandwidth integral and a RBW. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetRBWFilter**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetRBW, int32 offsetRBWFilterType);
## **Purpose**
Configures the offset RBW and the offset RBW filter type.
Use "offset<*n*>" or "subblock<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|offsetRBW|float64|Specifies the bandwidth of an RBW filter used to sweep an acquired offset segment. This value is expressed in Hz. |
|offsetRBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |The RBW filter has a Gaussian response.|
|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FLAT (2) |The RBW filter has a flat response.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetLimitFailMask**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetLimitFailMask (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 limitFailMask);
## **Purpose**
Configures the limit fail mask of the offset segments that specify the criteria to determine the measurement fail status.
Use "offset<*n*>" or "subblock<*n*>/"offset<*n*>" as the selector string to configure or read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|limitFailMask|int32|Specifies the criteria to determine the measurement fail status. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetAbsoluteLimit**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetAbsoluteLimit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 absoluteLimitStart, float64 absoluteLimitStop);
## **Purpose**
Configures the start and the stop limit of an offset segment.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|absoluteLimitStart|float64|Specifies the absolute power limit corresponding to the beginning of an offset segment. This value is expressed in dBm. |
|absoluteLimitStop|float64|Specifies the absolute power limit corresponding to the end of an offset segment. This value is expressed in dBm. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetRelativeLimit**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetRelativeLimit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeLimitStart, float64 relativeLimitStop);
## **Purpose**
Configures the start and stop relative limit of the offset segment.
Use "offset<*n*>" or "subblock<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|relativeLimitStart|float64|Specifies the relative power limit corresponding to the beginning of the offset segment. This value is expressed in dB. |
|relativeLimitStop|float64|Specifies the relative power limit corresponding to the end of the offset segment. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Array Vis

# **RFmxNR\_SEMCfgComponentCarrierRatedOutputPowerArray**
int32 \_\_stdcall RFmxNR\_SEMCfgComponentCarrierRatedOutputPowerArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierRatedOutputPower[], int32 numberOfElements);
## **Purpose**
Configures an array of the rated output power (Prated, x) of the component carrier.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|componentCarrierRatedOutputPower|float64[]|Specifies an array of the rated output power (Prated, x), which is used only to choose the limit table for medium range base station. This value is expressed in dBm. This parameter will be considered when you set the [RFMXNR_ATTR_LINK_DIRECTION](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_LINK_DIRECTION.html'\)) attribute to RFMXNR\_VAL\_LINK\_DIRECTION\_DOWNLINK, [RFMXNR_ATTR_SEM_DOWNLINK_MASK_TYPE](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_SEM_DOWNLINK_MASK_TYPE.html'\)) attribute to RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_STANDARD, and [RFMXNR_ATTR_GNODEB_CATEGORY](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_GNODEB_CATEGORY.html'\)) attribute to RFMXNR\_VAL\_GNODEB\_CATEGORY\_MEDIUM\_RANGE\_BASE\_STATION. For more details please refer to section 6.6.4 of *3GPP 38.104* specification. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetFrequencyArray**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetFrequencyArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetStartFrequency[], float64 offsetStopFrequency[], int32 offsetSideband[], int32 numberOfElements);
## **Purpose**
Configures an array of the start and stop frequencies and the sideband of an offset segment.
Use "subblock<*n*>" as the selector string to configure or read this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|offsetStartFrequency|float64[]|Specifies an array of the start frequencies of an offset segment relative to the component carrier bandwidth edge (single carrier) or subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz. |
|offsetStopFrequency|float64[]|Specifies an array of the stop frequencies of an offset segment relative to the component carrier bandwidth edge (single carrier) or subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz. |
|offsetSideband|int32[]|Specifies an array of whether the offset segment is present either on one side or on both sides of a carrier. |

|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0) |Configures a lower offset segment to the left of the leftmost carrier.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1) |Configures an upper offset segment to the right of the rightmost carrier.|
|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2) |Configures both the negative and the positive offset segments.|

| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetBandwidthIntegralArray**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetBandwidthIntegralArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 bandwidthIntegral[], int32 numberOfElements);
## **Purpose**
Configures an array of the bandwidth integral of the offset segments.
Use "subblock<*n*>" as the selector string to configure or read this attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|bandwidthIntegral|int32[]|Specifies an array of the resolution of a spectrum to compare with the spectral mask limits as an integer multiple of the RBW. When you set this parameter to a value greater than 1, the measurement acquires the spectrum with a narrow resolution and then processes it digitally to get a wider resolution that is equal to the product of a bandwidth integral and a RBW. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetRBWFilterArray**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetRBWFilterArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetRBW[], int32 offsetRBWFilterType[], int32 numberOfElements);
## **Purpose**
Configures the offset RBW and the offset RBW filter type array.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|offsetRBW|float64[]|Specifies an array of the bandwidth of an RBW filter used to sweep an acquired offset segment. This value is expressed in Hz. |
|offsetRBWFilterType|int32[]|Specifies an array of the shape of the digital RBW filter. |

|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |The RBW filter has a Gaussian response.|
|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FLAT (2) |The RBW filter has a flat response.|

| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetLimitFailMaskArray**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetLimitFailMaskArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 limitFailMask[], int32 numberOfElements);
## **Purpose**
Configures an array of the limit fail mask of the offset segments that specifies the criteria to determine the measurement fail status.
Use "subblock<*n*>" as the selector string to configure or read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|limitFailMask|int32[]|Specifies an array of the criteria to determine the measurement fail status. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetAbsoluteLimitArray**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetAbsoluteLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 absoluteLimitStart[], float64 absoluteLimitStop[], int32 numberOfElements);
## **Purpose**
Configures an array of the start limit and the stop limit of the offset segments.
Use "subblock<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|absoluteLimitStart|float64[]|Specifies an array of the absolute power limit corresponding to the beginning of an offset segment. This value is expressed in dBm. |
|absoluteLimitStop|float64[]|Specifies an array of the absolute power limit corresponding to the end of an offset segment. This value is expressed in dBm. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_SEMCfgOffsetRelativeLimitArray**
int32 \_\_stdcall RFmxNR\_SEMCfgOffsetRelativeLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeLimitStart[], float64 relativeLimitStop[], int32 numberOfElements);
## **Purpose**
Configures an array of the start and stop relative limit of the offset segment.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|relativeLimitStart|float64[]|Specifies an array of the relative power limit corresponding to the beginning of the offset segment. This value is expressed in dB. |
|relativeLimitStop|float64[]|Specifies an array of the relative power limit corresponding to the end of the offset segment. This value is expressed in dB. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_BuildSubblockString**
int32 \_\_stdcall RFmxNR\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the non-contiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildOffsetString**
int32 \_\_stdcall RFmxNR\_BuildOffsetString (char selectorString[], int32 offsetNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the offset string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|offsetNumber|int32|Specifies the offset number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# Pvt

# **RFmxNR\_PVTCfgAveraging**
int32 \_\_stdcall RFmxNR\_PVTCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the PVT measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXNR\_VAL\_PVT\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXNR\_VAL\_PVT\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXNR\_VAL\_PVT\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXNR\_VAL\_PVT\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_PVT\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_PVTCfgMeasurementMethod**
int32 \_\_stdcall RFmxNR\_PVTCfgMeasurementMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMethod);
## **Purpose**
Configures the measurement method for PVT measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|measurementMethod|int32|Specifies the method for performing the PVT measurement. |

|RFMXNR\_VAL\_PVT\_MEASUREMENT\_METHOD\_NORMAL (0) |The measurement is performed using a single acquisition. Use this method when a high dynamic range is not required.|
| :- | :- |
|RFMXNR\_VAL\_PVT\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1) |The measurement is performed using two acquisitions. Use this method when a higher dynamic range is desirable over the measurement speed. **supportedDevices**: PXIe-5644R/5645R/5646R, PXIe-5840/5841. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_PVTCfgOFFPowerExclusionPeriods**
int32 \_\_stdcall RFmxNR\_PVTCfgOFFPowerExclusionPeriods (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 OFFPowerExclusionBefore, float64 OFFPowerExclusionAfter);
## **Purpose**
Configures the time excluded from the off region before and after the burst.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|OFFPowerExclusionBefore|float64|Specifies the time excluded from the Off region before the burst. This value is expressed in seconds. |
|OFFPowerExclusionAfter|float64|Specifies the time excluded from the Off region after the burst. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

