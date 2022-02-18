# Configuration Functions
  - [**RFmxSpecAn\_CfgRF**](#RFmxSpecAn_CfgRF)
  - [**RFmxSpecAn\_CfgFrequency**](#RFmxSpecAn_CfgFrequency)
  - [**RFmxSpecAn\_CfgReferenceLevel**](#RFmxSpecAn_CfgReferenceLevel)
  - [**RFmxSpecAn\_AutoLevel**](#RFmxSpecAn_AutoLevel)
  - [**RFmxSpecAn\_CfgExternalAttenuation**](#RFmxSpecAn_CfgExternalAttenuation)
  - [**Trigger**](#trigger)
    - [**RFmxSpecAn\_CfgIQPowerEdgeTrigger**](#RFmxSpecAn_CfgIQPowerEdgeTrigger)
    - [**RFmxSpecAn\_CfgSoftwareEdgeTrigger**](#RFmxSpecAn_CfgSoftwareEdgeTrigger)
    - [**RFmxSpecAn\_CfgDigitalEdgeTrigger**](#RFmxSpecAn_CfgDigitalEdgeTrigger)
    - [**RFmxSpecAn\_DisableTrigger**](#RFmxSpecAn_DisableTrigger)
  - [**RFmxSpecAn\_SendSoftwareEdgeTrigger**](#RFmxSpecAn_SendSoftwareEdgeTrigger)
  - [**RFmxSpecAn\_CfgFrequencyReference**](#RFmxSpecAn_CfgFrequencyReference)
  - [**RFmxSpecAn\_CfgRFAttenuation**](#RFmxSpecAn_CfgRFAttenuation)
  - [**RFmxSpecAn\_CfgMechanicalAttenuation**](#RFmxSpecAn_CfgMechanicalAttenuation)
  - [**Analog Input**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-ACP-Configuration-Functions)
  - [**CCDF**](#ccdf-configure)
    - [**RFmxSpecAn\_CCDFCfgMeasurementInterval**](#RFmxSpecAn_CCDFCfgMeasurementInterval)
    - [**RFmxSpecAn\_CCDFCfgRBWFilter**](#RFmxSpecAn_CCDFCfgRBWFilter)
    - [**RFmxSpecAn\_CCDFCfgNumberOfRecords**](#RFmxSpecAn_CCDFCfgNumberOfRecords)
    - [**RFmxSpecAn\_CCDFCfgThreshold**](#RFmxSpecAn_CCDFCfgThreshold)
  - [**CHP**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-CHP-Configuration-Functions)
  - [**Fcnt**](#fcnt-configure)
    - [**RFmxSpecAn\_FCntCfgMeasurementInterval**](#RFmxSpecAn_FCntCfgMeasurementInterval)
    - [**RFmxSpecAn\_FCntCfgRBWFilter**](#RFmxSpecAn_FCntCfgRBWFilter)
    - [**RFmxSpecAn\_FCntCfgThreshold**](#RFmxSpecAn_FCntCfgThreshold)
    - [**RFmxSpecAn\_FCntCfgAveraging**](#RFmxSpecAn_FCntCfgAveraging)
  - [**Harmonics**](#harmonics-configure)
    - [**RFmxSpecAn\_HarmCfgFundamentalRBW**](#RFmxSpecAn_HarmCfgFundamentalRBW)
    - [**RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval**](#RFmxSpecAn_HarmCfgFundamentalMeasurementInterval)
    - [**RFmxSpecAn\_HarmCfgNumberOfHarmonics**](#RFmxSpecAn_HarmCfgNumberOfHarmonics)
    - [**RFmxSpecAn\_HarmCfgAutoHarmonics**](#RFmxSpecAn_HarmCfgAutoHarmonics)
    - [**RFmxSpecAn\_HarmCfgHarmonic**](#RFmxSpecAn_HarmCfgHarmonic)
    - [**RFmxSpecAn\_HarmCfgAveraging**](#RFmxSpecAn_HarmCfgAveraging)
    - [**RFmxSpecAn\_HarmCfgHarmonicArray**](#RFmxSpecAn_HarmCfgHarmonicArray)
  - [**OBW**](#obw-configure)
    - [**RFmxSpecAn\_OBWCfgSpan**](#RFmxSpecAn_OBWCfgSpan)
    - [**RFmxSpecAn\_OBWCfgBandwidthPercentage**](#RFmxSpecAn_OBWCfgBandwidthPercentage)
    - [**RFmxSpecAn\_OBWCfgPowerUnits**](#RFmxSpecAn_OBWCfgPowerUnits)
    - [**RFmxSpecAn\_OBWCfgRBWFilter**](#RFmxSpecAn_OBWCfgRBWFilter)
    - [**RFmxSpecAn\_OBWCfgSweepTime**](#RFmxSpecAn_OBWCfgSweepTime)
    - [**RFmxSpecAn\_OBWCfgAveraging**](#RFmxSpecAn_OBWCfgAveraging)
    - [**RFmxSpecAn\_OBWCfgFFT**](#RFmxSpecAn_OBWCfgFFT)
  - [**SEM**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-SEM-Configuration-Functions)
  - [**Spectrum**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-Spectrum-Configuration-Functions)
  - [**Spur**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-Spur-Configuration-Functions)
  - [**TXP**](#txp-configure)
    - [**RFmxSpecAn\_TXPCfgMeasurementInterval**](#RFmxSpecAn_TXPCfgMeasurementInterval)
    - [**RFmxSpecAn\_TXPCfgRBWFilter**](#RFmxSpecAn_TXPCfgRBWFilter)
    - [**RFmxSpecAn\_TXPCfgThreshold**](#RFmxSpecAn_TXPCfgThreshold)
    - [**RFmxSpecAn\_TXPCfgAveraging**](#RFmxSpecAn_TXPCfgAveraging)
    - [**RFmxSpecAn\_TXPCfgVBWFilter**](#RFmxSpecAn_TXPCfgVBWFilter)
  - [**AMPM**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-AMPM-Configuration-Functions)
  - [**DFD**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-DFD-Configuration-Functions)
  - [**IQ**](#iq-configure)
    - [**RFmxSpecAn\_IQCfgAcquisition**](#RFmxSpecAn_IQCfgAcquisition)
    - [**RFmxSpecAn\_IQCfgBandwidth**](#RFmxSpecAn_IQCfgBandwidth)
  - [**IM**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-IM-Configuration-Functions)
  - [**NF**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-NF-Configuration-Functions)
  - [**Phasenoise**](#phasenoise-configure)
    - [**RFmxSpecAn\_PhaseNoiseCfgRangeDefinition**](#RFmxSpecAn_PhaseNoiseCfgRangeDefinition)
    - [**RFmxSpecAn\_PhaseNoiseCfgAutoRange**](#RFmxSpecAn_PhaseNoiseCfgAutoRange)
    - [**RFmxSpecAn\_PhaseNoiseCfgNumberOfRanges**](#RFmxSpecAn_PhaseNoiseCfgNumberOfRanges)
    - [**RFmxSpecAn\_PhaseNoiseCfgRangeArray**](#RFmxSpecAn_PhaseNoiseCfgRangeArray)
    - [**RFmxSpecAn\_PhaseNoiseCfgAveragingMultiplier**](#RFmxSpecAn_PhaseNoiseCfgAveragingMultiplier)
    - [**RFmxSpecAn\_PhaseNoiseCfgSmoothing**](#RFmxSpecAn_PhaseNoiseCfgSmoothing)
    - [**RFmxSpecAn\_PhaseNoiseCfgSpotNoiseFrequencyList**](#RFmxSpecAn_PhaseNoiseCfgSpotNoiseFrequencyList)
    - [**RFmxSpecAn\_PhaseNoiseCfgIntegratedNoise**](#RFmxSpecAn_PhaseNoiseCfgIntegratedNoise)
    - [**RFmxSpecAn\_PhaseNoiseCfgSpurRemoval**](#RFmxSpecAn_PhaseNoiseCfgSpurRemoval)
    - [**RFmxSpecAn\_PhaseNoiseCfgCancellation**](#RFmxSpecAn_PhaseNoiseCfgCancellation)
  - [**PAVT**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-PAVT-Configuration-Functions)
# **RFmxSpecAn\_CfgRF**
int32 \_\_stdcall RFmxSpecAn\_CfgRF (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency, float64 referenceLevel, float64 externalAttenuation); 
## **Purpose**
Configures the RF properties of the signal specified by the selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|centerFrequency|float64|Specifies the carrier frequency, in Hz, of the RF signal that needs to be acquired. The signal analyzer tunes to this frequency.|
|referenceLevel|float64|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is configured in dBm for RF devices and as Vpk-pk for baseband devices. The default of this property is hardware dependent.|
|externalAttenuation|float64|Specifies the attenuation, in dB, of a switch (or cable) connected to the RF IN connector of the signal analyzer. For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgFrequency**
int32 \_\_stdcall RFmxSpecAn\_CfgFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency); 
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to this frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|centerFrequency|float64|Specifies the carrier frequency, in Hz, of the RF signal that needs to be acquired. The signal analyzer tunes to this frequency.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgReferenceLevel**
int32 \_\_stdcall RFmxSpecAn\_CfgReferenceLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 referenceLevel); 
## **Purpose**
Configures the reference level, which represents the maximum expected power of an RF input signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|referenceLevel|float64|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is configured in dBm for RF devices and as Vpk-pk for baseband devices. The default of this property is hardware dependent.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AutoLevel**
int32 \_\_stdcall RFmxSpecAn\_AutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 bandwidth, float64 measurementInterval, float64 \*referenceLevel); 
## **Purpose**
Examines the incoming signal to calculate the peak power level and sets it as the value of the RFMXSPECAN_ATTR_REFERENCE_LEVEL attribute. Use this function to help calculate an approximate setting for the reference level.

The RFmxSpecAn\_AutoLevel function does the following: 

1. Resets the mixer level, mixer level offset, and IF output power offset.
1. Sets the starting reference level to the maximum reference level supported by the device based on the current RF attenuation, mechanical attenuation and preamp enabled settings. 
1. Iterates to adjust the reference level based on the input signal peak power. 
1. Uses immediate triggering and restores the trigger settings back to user setting after completing execution.

When using PXIe-5663, 5665, or 5668 devices, NI recommends that you set an appropriate value for mechanical attenuation before calling the RFmxSpecAn\_AutoLevel function. Setting an appropriate value for mechanical attenuation reduces the number of times the attenuator settings are changed by this function, thus reducing wear and tear, and maximizing the life time of the attenuator. You can also specify the starting reference level using the RFMXSPECAN_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|bandwidth|float64|Specifies the bandwidth, in Hz, of the signal to be analyzed. |
|measurementInterval|float64|Specifies the acquisition length. Use this value to compute the number of samples to acquire from the signal analyzer. This value is expressed in seconds. <br>Auto Level VI does not use any trigger for acquisition. It ignores the user-configured trigger properties. NI recommends that you set a sufficiently high measurement interval to ensure that the acquired waveform is at least as long as one period of the signal.|
|*Output*|||
|Name|Type|Description|
|referenceLevel|float64\*|Returns the estimated peak power level of the input signal. This value is expressed in dBm for RF devices and as Vpk-pk for baseband devices.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgExternalAttenuation**
int32 \_\_stdcall RFmxSpecAn\_CfgExternalAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 externalAttenuation); 
## **Purpose**
Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|externalAttenuation|float64|Specifies the attenuation, in dB, of a switch (or cable) connected to the RF IN connector of the signal analyzer. For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Trigger

# **RFmxSpecAn\_CfgIQPowerEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_CfgIQPowerEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char IQPowerEdgeSource[], float64 IQPowerEdgeLevel, int32 IQPowerEdgeSlope, float64 triggerDelay, int32 triggerMinQuietTimeMode, float64 triggerMinQuietTimeDuration, int32 enableTrigger);
## **Purpose**
Configures the device to wait for the complex power of the I/Q data to cross the specified threshold and then marks a reference point within the record.
To trigger on bursty signals, specify a minimum quiet time, which ensures that the trigger does not occur in the middle of the burst signal. The quiet time must be set to a value smaller than the time between bursts, but large enough to ignore power changes within a burst. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|IQPowerEdgeSource|char[]|Specifies the channel from which the device monitors the trigger. The default of this attribute is hardware dependent. |
|IQPowerEdgeLevel|float64|Specifies the power level at which the device triggers. This value is expressed in dB when you set the **IQPowerEdgeLevelType** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE and is expressed in dBm when you set the **IQPowerEdgeLevelType** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this parameter, taking into consideration the specified slope. The default of this attribute is hardware dependent. |
|IQPowerEdgeSlope|int32|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. |

|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0) |The trigger asserts when the signal power is rising.|
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1) |The trigger asserts when the signal power is falling.|

| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time, in seconds. |
|triggerMinQuietTimeMode|int32|Specifies whether the measurement computes the minimum quiet time used for triggering. |

|RFMXSPECAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0)|The minimum quiet time used for triggering is the value of the **triggerMinQuietTimeDuration** parameter.|
| :- | :- |
|RFMXSPECAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1)|The measurement computes the minimum quiet time used for triggering. |

| :- | :- | :- |
|triggerMinQuietTimeDuration|float64|Specifies the duration, in seconds, for which the signal must be quiet before the signal analyzer arms the I/Q Power Edge trigger. If you set the **IQPowerEdgeSlope** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet when it is below the trigger level. If you set the **IQPowerEdgeSlope** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet when it is above the trigger level. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_CfgSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a software trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|triggerDelay|float64|Specifies the trigger delay time, in seconds. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgDigitalEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_CfgDigitalEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char digitalEdgeSource[], int32 digitalEdge, float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a digital edge trigger and then marks a reference point within the record.
Spectral measurements are sometimes implemented with multiple acquisitions and therefore will require that digital triggers are sent for each acquisition. Multiple factors, including the desired span versus the realtime bandwidth of the hardware, affect the number of acquisitions. RFmx recommends repeating the generation until the measurement is completed in order to ensure that all the acquisitions are triggered. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|digitalEdgeSource|char[]|Specifies the source terminal for the digital edge trigger. The default of this attribute is hardware dependent.|

|RFMXSPECAN\_VAL\_PFI0\_STR (PFI0) |The trigger is received on PFI 0.|
| :- | :- |
|RFMXSPECAN\_VAL\_PFI1\_STR (PFI1) |The trigger is received on PFI 1.|
|RFMXSPECAN\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0) |The trigger is received on PXI trigger line 0.|
|RFMXSPECAN\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1) |The trigger is received on PXI trigger line 1.|
|RFMXSPECAN\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2) |The trigger is received on PXI trigger line 2.|
|RFMXSPECAN\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3) |The trigger is received on PXI trigger line 3.|
|RFMXSPECAN\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4) |The trigger is received on PXI trigger line 4.|
|RFMXSPECAN\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5) |The trigger is received on PXI trigger line 5.|
|RFMXSPECAN\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6) |The trigger is received on PXI trigger line 6.|
|RFMXSPECAN\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7) |The trigger is received on PXI trigger line 7.|
|RFMXSPECAN\_VAL\_PXI\_STAR\_STR (PXI\_STAR) |The trigger is received on the PXI star trigger line.|
|RFMXSPECAN\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB) |The trigger is received on the PXIe DStar B trigger line. |
|RFMXSPECAN\_VAL\_TIMER\_EVENT\_STR (TimerEvent) |The trigger is received from the timer event. |

| :- | :- | :- |
|digitalEdge|int32|Specifies the trigger edge to detect. |

|RFMXSPECAN\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0) |The trigger asserts on the rising edge of the signal.|
| :- | :- |
|RFMXSPECAN\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1) |The trigger asserts on the falling edge of the signal.|

| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time, in seconds. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DisableTrigger**
int32 \_\_stdcall RFmxSpecAn\_DisableTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[]); 
## **Purpose**
Configures the device to not wait for a trigger to mark a reference point within a record. This function defines the signal triggering as immediate.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SendSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_SendSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle); 
## **Purpose**
Sends a trigger to the device when you use the RFmxSpecAn Trigger functions to choose a software version of a trigger, and the device is waiting for the trigger to be sent. You can also use this function to override a hardware trigger.

This function returns an error in the following situations:

- You configure an invalid trigger.
- You have not previously called the RFmxSpecAn_Initiate function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgFrequencyReference**
int32 \_\_stdcall RFmxSpecAn\_CfgFrequencyReference (niRFmxInstrHandle instrumentHandle, char channelName[], char frequencyReferenceSource[], float64 frequencyReferenceFrequency); 
## **Purpose**
Configures the Reference Clock and the frequency reference source.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgFrequencyReference function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|frequencyReferenceSource|char[]|Specifies the frequency reference source.|

|RFMXSPECAN\_VAL\_ONBOARD\_CLOCK\_STR ("Onboard Clock")|PXIe-5663/5663E: The RFmx driver locks the PXIe-5663/5663E to the PXIe-5652 LO source onboard clock. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. On versions of the PXIe-5663/5663E that lack a REF OUT2 connector on the PXIe-5652, connect the REF IN/OUT connector on the PXIe-5652 to the PXIe-5622 CLK IN terminal.<br><br>PXIe-5665: The RFmx driver locks the PXIe-5665 to the PXIe-5653 LO source onboard clock. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622 CLK IN terminal.<br><br>PXIe-5644R/5645R/5646R, PXIe-5840: The RFmx driver locks the device to its onboard clock. |
| :- | :- |
|RFMXSPECAN\_VAL\_REF\_IN\_STR ("RefIn")|PXIe-5663/5663E: Connect the external signal to the PXIe-5652 REF IN/OUT connector. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal.<br><br>PXIe-5665: Connect the external signal to the PXIe-5653 REF IN connector. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622 CLK IN connector. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal.<br><br>PXIe-5644R/5645R/5646R, PXIe-5840: The RFmx driver locks the device to the signal at the external REF IN connector. |
|RFMXSPECAN\_VAL\_PXI\_CLK\_STR ("PXI\_Clk")|PXIe-5644R/5645R/5646R, PXIe-5663/5663E/5665, PXIe-5840: The RFmx driver locks the PXIe-5644R/5645R/5646R, PXIe-5663/5663E/5665 to the PXI backplane clock. |
|RFMXSPECAN\_VAL\_CLK\_IN\_STR ("ClkIn")|PXIe-5663/5663E: The RFmx driver locks the PXIe-5663/5663E to an external 10 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the FREQ REF IN connector on the PXIe-5652.<br><br>PXIe-5665: The RFmx driver locks the PXIe-5665 to an external 100 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz.<br><br>PXIe-5644R/5645R/5646R, PXIe-5840: This configuration does not apply to the PXIe-5644R/5645R/5646R. |

| :- | :- | :- |
|frequencyReferenceFrequency|float64|Specifies the Reference Clock rate, in Hz, when the **frequencyReferenceSource** parameter is set to RFMXSPECAN\_VAL\_CLK\_IN\_STR or RFMXSPECAN\_VAL\_REF\_IN\_STR.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgRFAttenuation**
int32 \_\_stdcall RFmxSpecAn\_CfgRFAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 RFAttenuationAuto, float64 RFAttenuationValue);
## **Purpose**
Configures the nominal attenuation and the RFmx driver setting.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgRFAttenuation function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|RFAttenuationAuto|int32|Specifies whether the RFmx driver computes the RF attenuation.|

|RFMXSPECAN\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE (0)|Specifies that the RFmx driver uses the value configured using the **rfAttenuationValue** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_RF\_ATTENUATION\_AUTO\_TRUE (1)|Specifies that the RFmx driver computes the RF attenuation automatically. |

| :- | :- | :- |
|RFAttenuationValue|float64|Specifies the nominal attenuation setting, in dB, for all attenuators before the first mixer in the RF signal chain when the **rfAttenuationAuto** parameter is set to RFMXSPECAN\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgMechanicalAttenuation**
int32 \_\_stdcall RFmxSpecAn\_CfgMechanicalAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 mechanicalAttenuationAuto, float64 mechanicalAttenuationValue); 
## **Purpose**
Configures the mechanical attenuation and the RFmx driver attenuation hardware settings.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgMechanicalAttenuation function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|mechanicalAttenuationAuto|int32|Specifies whether the RFmx driver automatically chooses an attenuation setting based on the hardware settings.|

|RFMXSPECAN\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE (0)|Specifies that the RFmx driver uses the value configured in the **mechanicalAttenuationValue** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_TRUE (1)|Specifies that the measurement computes the mechanical attenuation. |

| :- | :- | :- |
|mechanicalAttenuationValue|float64|Specifies the level of mechanical attenuation, in dB, for the RF path when the **mechanicalAttenuationAuto** is set to RFMXSPECAN\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# CCDF Configure

# **RFmxSpecAn\_CCDFCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for the complementary cumulative distribution function (CCDF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CCDFCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to measure the power statistics of the signal as seen through this filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to measure the signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|The RBW filter has a response of a 4-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|The RBW filter has a response of a 5-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by the **RRCAlpha** parameter is used as the RBW filter. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CCDFCfgNumberOfRecords**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgNumberOfRecords (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfRecords); 
## **Purpose**
Configures the number of acquisitions used for the complementary cumulative distribution function (CCDF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfRecords|int32|Specifies the number of acquisitions used for the CCDF measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CCDFCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the complementary cumulative distribution function (CCDF) measurement. Enable the threshold when analyzing burst signals or signals with dead time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to be used for the measurement. |

|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power, in dB, of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# Fcnt Configure

# **RFmxSpecAn\_FCntCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_FCntCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to be applied before measuring the frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to measure the signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter.|

|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|The RBW filter has a response of a 4-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|The RBW filter has a response of a 5-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by **RRCAlpha** parameter is used as the RBW filter. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_FCntCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the frequency count (FCnt) measurement. Enable the threshold when analyzing burst signals or signals with dead time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to be used for the measurement.|

|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power, in dB, of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_FCntCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple acquisitions.|

|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MEAN (6)|The mean of the instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MAXIMUM (3)|The maximum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MINIMUM (4)|The minimum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MINMAX (7)|The maximum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. The sign of the phase difference is ignored to find the maximum instantaneous value. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Harmonics Configure

# **RFmxSpecAn\_HarmCfgFundamentalRBW**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgFundamentalRBW (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to be applied on the acquired signal. The bandwidth of the filter specified is applied on the fundamental signal.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to acquire the fundamental signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter.|

|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_RRC (6)|The measurement uses RRC FIR coefficients for filtering. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for acquiring the fundamental signal.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgNumberOfHarmonics**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgNumberOfHarmonics (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfHarmonics); 
## **Purpose**
Configures the number of harmonics, including fundamental, to measure.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfHarmonics|int32|Specifies the number of harmonics, including fundamental, to measure.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgAutoHarmonics**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgAutoHarmonics (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoHarmonicsSetupEnabled); 
## **Purpose**
Configures auto configuration of successive harmonics.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|autoHarmonicsSetupEnabled|int32|Specifies whether to enable auto configuration of successive harmonics. |

|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE (0)|The measurement uses manual configuration for the harmonic order, harmonic bandwidth, and harmonic measurement interval. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE (1)|The measurement uses the RFMXSPECAN_ATTR_HARM_NUMBER_OF_HARMONICS attribute and configuration of the fundamental to configure successive harmonics.<br><br>Bandwidth of Nth order harmonic = N \* (Bandwidth of fundamental).<br><br>Measurement interval of Nth order harmonics = (Measurement interval of fundamental)/N |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgHarmonic**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgHarmonic (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 harmonicOrder, float64 harmonicBandwidth, int32 harmonicEnabled, float64 harmonicMeasurementInterval); 
## **Purpose**
Configures the harmonic frequency, acquisition bandwidth, and acquisition time for the harmonic, when you set the RFMXSPECAN_ATTR_HARM_AUTO_SETUP_ENABLED attribute to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE.

Use "harmonic<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name and harmonic number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"harmonic0"<br><br>"signal::sig1/harmonic0"<br><br>You can use the RFmxSpecAn_BuildHarmonicString2.|
|harmonicOrder|int32|Specifies the order of the harmonic.<br><br>Frequency of Nth order harmonic = N \* (Frequency of fundamental) |
|harmonicBandwidth|float64|Specifies the resolution bandwidth, in Hz, for the harmonic.|
|harmonicEnabled|int32|Specifies whether to enable a particular harmonic for measurement. Only the enabled harmonics are used to measure the total harmonic distortion (THD).|

|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_FALSE (0)|Disables the harmonic for measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE (1)|Enables the harmonic for measurement. |

| :- | :- | :- |
|harmonicMeasurementInterval|float64|Specifies the acquisition time, in seconds, for the harmonic.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the harmonics measurement.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgHarmonicArray**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgHarmonicArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 harmonicOrder[], float64 harmonicBandwidth[], int32 harmonicEnabled[], float64 harmonicMeasurementInterval[], int32 numberOfElements); 
## **Purpose**
Configures the harmonic frequency, acquisition bandwidth, and acquisition time for the harmonic, when you set the RFMXSPECAN_ATTR_HARM_AUTO_SETUP_ENABLED attribute to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|harmonicOrder|int32[]|Specifies the order of the harmonic.<br><br>Frequency of Nth order harmonic = N \* (Frequency of fundamental) |
|harmonicBandwidth|float64[]|Specifies the array of resolution bandwidths, in Hz, for the harmonic.|
|harmonicEnabled|int32[]|Specifies whether to enable a particular harmonic for measurement. Only the enabled harmonics are used to measure the total harmonic distortion (THD). |

|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_FALSE (0)|Disables the harmonic for measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE (1)|Enables the harmonic for measurement. |

| :- | :- | :- |
|harmonicMeasurementInterval|float64[]|Specifies the array of acquisition times, in seconds, for the harmonic. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# OBW Configure

# **RFmxSpecAn\_OBWCfgSpan**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgSpan (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 span); 
## **Purpose**
Configures the frequency range, in Hz, around the center frequency, to acquire for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|span|float64|Specifies the frequency range, in Hz, around the center frequency, to acquire for the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgBandwidthPercentage**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgBandwidthPercentage (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 bandwidthPercentage); 
## **Purpose**
Configures the percentage of the total power that is contained in the occupied bandwidth (OBW).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|bandwidthPercentage|float64|Specifies the percentage of the total power that is contained in the OBW.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgPowerUnits**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 powerUnits); 
## **Purpose**
Configures the units for the absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|powerUnits|int32|Specifies the units for the absolute power. |

|RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the Spectrum topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_FALSE.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_OBW_RBW_FILTER_BANDWIDTH attribute. |

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the occupied bandwidth (OBW) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures window and FFT to obtain a spectrum for the occupied bandwidth (OBW) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum topic for more information about FFT window types.|

|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

| :- | :- | :- |
|FFTPadding|float64|Specifies the factor by which the time-domain waveform is zero-padded before FFT. The FFT size is given by the following formula: waveform size \* padding. This parameter is used only when the acquisition span is less than the device instantaneous bandwidth of the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# TXP Configure

# **RFmxSpecAn\_TXPCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Specifies the acquisition time, in seconds, for the transmit power (TXP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to measure the power of the signal as seen through this filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in hertz (Hz), of the RBW filter used to measure the signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|The RBW filter has a response of a 4-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|The RBW filter has a response of a 5-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by **RRCAlpha** parameter is used as the RBW filter. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the transmit power (TXP) measurement. Enable the threshold when analyzing burst signals or signals with dead time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to be used for the measurement. |

|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power, in dB, of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the transmit power (TXP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging the power over multiple acquisitions. The averaged power trace is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_RMS (0)|The power trace is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_LOG (1)|The power trace is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power trace is averaged. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the power trace at each sample instance is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the power trace at each sample instance is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgVBWFilter**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgVBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 VBWAuto, float64 VBW, float64 VBWToRBWRatio);
## **Purpose**
Configures VBW settings including the VBW mode, video bandwidth (VBW), and the VBW to RBW ratio.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|VBWAuto|int32|specifies whether the VBW is expressed directly or computed based on VBW to RBW ratio. The default value is **True**. |

|RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|<p>Specify the video bandwidth in the **VBW** parameter. The **VBW to RBW Ratio** parameter is disregarded in this mode.</p><p></p>|
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|<p>Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the TXP RBW attribute. The value of the TXP VBW attribute is disregarded in this mode.</p><p></p>|

| :- | :- | :- |
|VBW|float64|specifies the video bandwidth when you set the VBW Auto parameter to **False**. This value is expressed in Hz. The default value is 30KHz. |
|VBWToRBWRatio|float64|Specifies the VBW to RBW Ratio when you set the VBW Auto parameter to **True**. The default value is 3.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# IQ Configure

# **RFmxSpecAn\_IQCfgAcquisition**
int32 \_\_stdcall RFmxSpecAn\_IQCfgAcquisition (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 sampleRate, int32 numberOfRecords, float64 acquisitionTime, float64 pretriggerTime); 
## **Purpose**
Configures the acquisition settings for the I/Q measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sampleRate|float64|Specifies the acquisition sample rate, in samples per second (S/s). |
|numberOfRecords|int32|Specifies the number of records to acquire.|
|acquisitionTime|float64|Specifies the acquisition time, in seconds, for the I/Q measurement.|
|pretriggerTime|float64|Specifies the pretrigger time, in seconds, for the I/Q measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IQCfgBandwidth**
int32 \_\_stdcall RFmxSpecAn\_IQCfgBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 bandwidthAuto, float64 bandwidth); 
## **Purpose**
Configures the bandwidth for the I/Q measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|bandwidthAuto|int32|Specifies whether the measurement computes the minimum acquisition bandwidth. |

|RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the value of the **bandwidth** parameter as the minimum acquisition bandwidth.|
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement uses 0.8 \* sample rate as the minimum signal bandwidth. |

| :- | :- | :- |
|bandwidth|float64|Specifies the minimum acquisition bandwidth, in hertz (Hz), when you set the **bandwidthAuto** parameter to RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# Phasenoise Configure

# **RFmxSpecAn\_PhaseNoiseCfgRangeDefinition**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgRangeDefinition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 rangeDefinition);
## **Purpose**
Specifies how the measurement computes offset subranges.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|rangeDefinition|int32|Specifies how the measurement computes offset subranges. |

|RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL (0) |Specify the offset sub-ranges used for the measurement. Use the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_START\_FREQUENCY attribute and the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_STOP\_FREQUENCY attribute to configure single or multiple range start and range stop frequencies.|
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO (1) |Measurement computes offset sub-ranges by dividing the user configured offset range into multiple decade sub-ranges. The range is specified by the RFMXSPECAN\_ATTR\_PHASENOISE\_START\_FREQUENCY and the RFMXSPECAN\_ATTR\_PHASENOISE\_STOP\_FREQUENCY attributes.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgAutoRange**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgAutoRange (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency, float64 stopFrequency, float64 RBWPercentage);
## **Purpose**
Configures the offset range and the RBW percentage when you set the RFMXSpecAn_ATTR_PHASENOISE_RANGE_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|startFrequency|float64|Specifies the start frequency of the offset frequency when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. This value is expressed in Hz. |
|stopFrequency|float64|Specifies the stop frequency of the offset frequency range when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. This value is expressed in Hz. |
|RBWPercentage|float64|Specifies the RBW as a percentage of the start frequencyof each sub-range when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. This value is expressed as a percentage. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgNumberOfRanges**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgNumberOfRanges (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfRanges);
## **Purpose**
Configures the number of offset ranges when you set the RFMXSpecAn_ATTR_PHASENOISE_RANGE_DEFINITION attribute to **Manual**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfRanges|int32|Specifies the number of manual ranges. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgRangeArray**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgRangeArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 rangeStartFrequency[], float64 rangeStopFrequency[], float64 rangeRBWPercentage[], int32 rangeAveragingCount[], int32 numberOfElements);
## **Purpose**
Configures an array of the offset range, RBW percentage and averaging count when you set the RFMXSpecAn_ATTR_PHASENOISE_RANGE_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|rangeStartFrequency|float64[]|Specifies the start frequency for the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL. |
|rangeStopFrequency|float64[]|Specifies the stop frequency for the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL. This value is expressed in Hz. |
|rangeRBWPercentage|float64[]|Specifies the RBW of the start offset of each sub-range. This value is expressed as a percentage. |
|rangeAveragingCount|int32[]|Specifies the averaging count for the specified range. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgAveragingMultiplier**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgAveragingMultiplier (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingMultiplier);
## **Purpose**
Configures the averaging multiplier.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingMultiplier|int32|Specifies the factor by which the averaging count for each sub-range to increase. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgSmoothing**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgSmoothing (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 smoothingType, float64 smoothingPercentage);
## **Purpose**
Configures the smoothing type and smoothing percentage used to smoothen the measured log plot trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|smoothingType|int32|Specifies the smoothing type used to smoothen a log plot trace. |

|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_NONE (0) |Smoothing is disabled. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_LINEAR (1) |Performs linear moving average filtering on the measured phase noise log plot trace. |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_LOGARITHMIC (2) |Performs logarithmic moving average filtering on the measured phase noise log plot trace. |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_MEDIAN (3) |Performs moving median filtering on the measured phase noise log plot trace. |

| :- | :- | :- |
|smoothingPercentage|float64|Specifies the number of points to use in the moving average filter as a percentage of total number of points in the log plot trace. This value is expressed as a percentage. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgSpotNoiseFrequencyList**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgSpotNoiseFrequencyList (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 frequencyList[], int32 arraySize);
## **Purpose**
Configures a list of frequencies at which the phase noise values are to be read using the smoothed log plot trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|frequencyList|float64[]|Specifies an array of offset frequencies at which the corresponding phase noise is measured using the smoothed log plot trace. This value is expressed in Hz. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgIntegratedNoise**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgIntegratedNoise (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 integratedNoiseRangeDefinition, float64 integratedNoiseStartFrequency[], float64 integratedNoiseStopFrequency[], int32 arraySize);
## **Purpose**
Configures the integrated noise ranges. The smoothed log plot trace is used when computing integrated measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|integratedNoiseRangeDefinition|int32|Specifies whether to use the complete measurement range for computing integrated measurements, or to use the range that you specify. |
|integratedNoiseStartFrequency|float64[]|Specifies an array of the start frequencies for integrated measurement. This value is expressed in Hz. |
|integratedNoiseStopFrequency|float64[]|Specifies an array of the stop offset frequencies for integrated measurement. This value is expressed in Hz. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgSpurRemoval**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgSpurRemoval (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 spurRemovalEnabled, float64 peakExcursion);
## **Purpose**
Configures enabling or disabling of the spur removal and the peak excursion to use when spur removal is enabled.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|spurRemovalEnabled|int32|Specifies whether the spur removal is enabled or disabled.|

|RFMXSPECAN\_VAL\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED\_FALSE (0) |Disables spur removal on the log plot trace.|
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED\_TRUE (1) |Enables spur removal on the log plot trace.|

| :- | :- | :- |
|peakExcursion|float64|Specifies the minimum amplitude variation required in a signal to be considered as a peak. The signal must rise and fall above the threshold level by at least the peak excursion value to be considered as an eligible peak. The threshold is a curve fit performed on the measured phase noise.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgCancellation**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgCancellation (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 cancellationEnabled, float64 cancellationThreshold, float32 frequency[], float32 referencePhaseNoise[], int32 arraySize);
## **Purpose**
Configures the enabling or disabling of the phase noise cancellation, threshold cancellation, and the reference phase noise used for cancellation.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|cancellationEnabled|int32|Specifies whether to enable or disable the phase noise cancellation.|

|RFMXSPECAN\_VAL\_PHASENOISE\_CANCELLATION\_ENABLED\_FALSE (0) |Disables phase noise cancellation.|
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_CANCELLATION\_ENABLED\_TRUE (1) |Enables phase noise cancellation. Specify the value to be used for phase noise cancellation in the RFMXSPECAN\_ATTR\_PHASENOISE\_CANCELLATION\_REFERENCE\_PHASE\_NOISE attribute.|

| :- | :- | :- |
|cancellationThreshold|float64|Specifies the minimum delta between the reference and pre-cancellation traces that must exist before any cancellation is performed. The delta is evaluated on a bin per bin basis. This value is expressed in dB.|
|frequency|float32[]|Specifies an array of frequency offsets where the reference phase noise has been measured. This value is expressed in Hz. |
|referencePhaseNoise|float32[]|Specifies an array of the reference phase noise at the frequency offsets. This value is expressed in dBc/Hz.|
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

