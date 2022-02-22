# Configuration Functions
  - [**RFmxWLAN\_CfgSelectedPortsMultiple**](#RFmxWLAN_CfgSelectedPortsMultiple)
  - [**RFmxWLAN\_CfgFrequency**](#RFmxWLAN_CfgFrequency)
  - [**RFmxWLAN\_CfgReferenceLevel**](#RFmxWLAN_CfgReferenceLevel)
  - [**RFmxWLAN\_CfgExternalAttenuation**](#RFmxWLAN_CfgExternalAttenuation)
  - [**RFmxWLAN\_AutoLevel**](#RFmxWLAN_AutoLevel)
  - [**RFmxWLAN\_AutoDetectSignal**](#RFmxWLAN_AutoDetectSignal)
  - [**Trigger**](#trigger-configuration)
    - [**RFmxWLAN\_DisableTrigger**](#RFmxWLAN_DisableTrigger)
    - [**RFmxWLAN\_CfgDigitalEdgeTrigger**](#RFmxWLAN_CfgDigitalEdgeTrigger)
    - [**RFmxWLAN\_CfgIQPowerEdgeTrigger**](#RFmxWLAN_CfgIQPowerEdgeTrigger)
    - [**RFmxWLAN\_CfgSoftwareEdgeTrigger**](#RFmxWLAN_CfgSoftwareEdgeTrigger)
  - [**RFmxWLAN\_SendSoftwareEdgeTrigger**](#RFmxWLAN_SendSoftwareEdgeTrigger)
  - [**RFmxWLAN\_CfgStandard**](#RFmxWLAN_CfgStandard)
  - [**RFmxWLAN\_CfgChannelBandwidth**](#RFmxWLAN_CfgChannelBandwidth)
  - [**MIMO**](#mimo-configuration)
    - [**RFmxWLAN\_CfgFrequencyArray**](#RFmxWLAN_CfgFrequencyArray)
  - [**DSSS ModAcc**](#dsss-ModAcc-configuration)
    - [**RFmxWLAN\_DSSSModAccCfgAveraging**](#RFmxWLAN_DSSSModAccCfgAveraging)
    - [**RFmxWLAN\_DSSSModAccCfgEVMUnit**](#RFmxWLAN_DSSSModAccCfgEVMUnit)
    - [**RFmxWLAN\_DSSSModAccCfgAcquisitionLength**](#RFmxWLAN_DSSSModAccCfgAcquisitionLength)
    - [**RFmxWLAN\_DSSSModAccCfgMeasurementLength**](#RFmxWLAN_DSSSModAccCfgMeasurementLength)
    - [**RFmxWLAN\_DSSSModAccCfgPowerMeasurementEnabled**](#RFmxWLAN_DSSSModAccCfgPowerMeasurementEnabled)
    - [**RFmxWLAN\_DSSSModAccCfgPowerMeasurementNumberOfCustomGates**](#RFmxWLAN_DSSSModAccCfgPowerMeasurementNumberOfCustomGates)
    - [**RFmxWLAN\_DSSSModAccCfgPowerMeasurementCustomGateArray**](#RFmxWLAN_DSSSModAccCfgPowerMeasurementCustomGateArray)
  - [**OFDM ModAcc**](#ofdm-ModAcc-configuration)
    - [**RFmxWLAN\_OFDMModAccCfgAveraging**](#RFmxWLAN_OFDMModAccCfgAveraging)
    - [**RFmxWLAN\_OFDMModAccCfgMeasurementMode**](#RFmxWLAN_OFDMModAccCfgMeasurementMode)
    - [**RFmxWLAN\_OFDMModAccCfgEVMUnit**](#RFmxWLAN_OFDMModAccCfgEVMUnit)
    - [**RFmxWLAN\_OFDMModAccCfgAcquisitionLength**](#RFmxWLAN_OFDMModAccCfgAcquisitionLength)
    - [**RFmxWLAN\_OFDMModAccCfgMeasurementLength**](#RFmxWLAN_OFDMModAccCfgMeasurementLength)
    - [**RFmxWLAN\_OFDMModAccCfgFrequencyErrorEstimationMethod**](#RFmxWLAN_OFDMModAccCfgFrequencyErrorEstimationMethod)
    - [**RFmxWLAN\_OFDMModAccCfgCommonClockSourceEnabled**](#RFmxWLAN_OFDMModAccCfgCommonClockSourceEnabled)
    - [**RFmxWLAN\_OFDMModAccCfgAmplitudeTrackingEnabled**](#RFmxWLAN_OFDMModAccCfgAmplitudeTrackingEnabled)
    - [**RFmxWLAN\_OFDMModAccCfgPhaseTrackingEnabled**](#RFmxWLAN_OFDMModAccCfgPhaseTrackingEnabled)
    - [**RFmxWLAN\_OFDMModAccCfgSymbolClockErrorCorrectionEnabled**](#RFmxWLAN_OFDMModAccCfgSymbolClockErrorCorrectionEnabled)
    - [**RFmxWLAN\_OFDMModAccCfgChannelEstimationType**](#RFmxWLAN_OFDMModAccCfgChannelEstimationType)
    - [**RFmxWLAN\_OFDMModAccCfgNoiseCompensationEnabled**](#RFmxWLAN_OFDMModAccCfgNoiseCompensationEnabled)
    - [**RFmxWLAN\_OFDMModAccCfgOptimizeDynamicRangeForEVM**](#RFmxWLAN_OFDMModAccCfgOptimizeDynamicRangeForEVM)
    - [**RFmxWLAN\_OFDMModAccClearNoiseCalibrationDatabase**](#RFmxWLAN_OFDMModAccClearNoiseCalibrationDatabase)
    - [**RFmxWLAN\_OFDMModAccValidateCalibrationData**](#RFmxWLAN_OFDMModAccValidateCalibrationData)
    - [**RFmxWLAN\_OFDMModAccCfg1ReferenceWaveform**](#RFmxWLAN_OFDMModAccCfg1ReferenceWaveform)
    - [**RFmxWLAN\_OFDMModAccCfg1ReferenceWaveformSplit**](#RFmxWLAN_OFDMModAccCfg1ReferenceWaveformSplit)
    - [**RFmxWLAN\_OFDMModAccCfgNReferenceWaveforms**](#RFmxWLAN_OFDMModAccCfgNReferenceWaveforms)
    - [**RFmxWLAN\_OFDMModAccCfgNReferenceWaveformsSplit**](#RFmxWLAN_OFDMModAccCfgNReferenceWaveformsSplit)
    - [**RFmxWLAN\_OFDMModAccAutoLevel**](#RFmxWLAN_OFDMModAccAutoLevel)
  - [**SEM**](#sem-configuration)
    - [**RFmxWLAN\_SEMCfgAveraging**](#RFmxWLAN_SEMCfgAveraging)
    - [**RFmxWLAN\_SEMCfgSweepTime**](#RFmxWLAN_SEMCfgSweepTime)
    - [**RFmxWLAN\_SEMCfgSpan**](#RFmxWLAN_SEMCfgSpan)
    - [**RFmxWLAN\_SEMCfgMaskType**](#RFmxWLAN_SEMCfgMaskType)
    - [**RFmxWLAN\_SEMCfgNumberOfOffsets**](#RFmxWLAN_SEMCfgNumberOfOffsets)
    - [**Array**](#array-configuration)
      - [**RFmxWLAN\_SEMCfgOffsetFrequencyArray**](#RFmxWLAN_SEMCfgOffsetFrequencyArray)
      - [**RFmxWLAN\_SEMCfgOffsetRelativeLimitArray**](#RFmxWLAN_SEMCfgOffsetRelativeLimitArray)
  - [**TXP**](#txp-configuration)
    - [**RFmxWLAN\_TXPCfgAveraging**](#RFmxWLAN_TXPCfgAveraging)
    - [**RFmxWLAN\_TXPCfgMaximumMeasurementInterval**](#RFmxWLAN_TXPCfgMaximumMeasurementInterval)
    - [**RFmxWLAN\_TXPCfgBurstDetectionEnabled**](#RFmxWLAN_TXPCfgBurstDetectionEnabled)
  - [**PowerRamp**](#PowerRamp-configuration)
    - [**RFmxWLAN\_PowerRampCfgAveraging**](#RFmxWLAN_PowerRampCfgAveraging)
    - [**RFmxWLAN\_PowerRampCfgAcquisitionLength**](#RFmxWLAN_PowerRampCfgAcquisitionLength)
# **RFmxWLAN\_CfgSelectedPortsMultiple**
int32 \_\_stdcall RFmxWLAN\_CfgSelectedPortsMultiple (niRFmxInstrHandle instrumentHandle, char selectorString[], char selectedPorts[]);
## **Purpose**
Configures the selected ports to each segment/chain based on the values you set in RFMXWLAN_ATTR_NUMBER_OF_FREQUENCY_SEGMENTS and RFMXWLAN_ATTR_NUMBER_OF_RECEIVE_CHAINS attributes. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|selectedPorts|char[]|Specifies the list of MIMO ports to be configured. Use "port::<deviceName>/<channelNumber>" as the format for the selected port. <br>For PXIe-5830/5831/5832 devices on a MIMO session, the selected port includes the instrument port in the format "port::<deviceName>/<channelNumber>/<instrPort>".<br>Example:<br>port::myrfsa1/0/if1<br>You can use the RFmxInstr\_BuildPortString function to build the selected port.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgFrequency**
int32 \_\_stdcall RFmxWLAN\_CfgFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency);
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to this frequency. On a MIMO session, use "segment<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and segment number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"segment0"<br>"signal::sig1/segment0"<br>You can use the RFmxWLAN_BuildChainString function to build the selector string. If number of segments is greater than 1, you can use the RFmxWLAN_BuildSegmentString function to build the selector string.|
|centerFrequency|float64|Specifies the center frequency. This value is expressed in Hz. The default of this attribute is hardware dependent. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgReferenceLevel**
int32 \_\_stdcall RFmxWLAN\_CfgReferenceLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 referenceLevel);
## **Purpose**
Configures the reference level, which represents the maximum expected power of an RF input signal. On a MIMO session, use "port::<deviceName>/<channelNumber>" as the selector string to configure reference level for each port. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and port string. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"port::myrfsa1/0"<br>"signal::sig1/port::myrfsa1/0"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string. On a MIMO session, you can use the RFmxInstr\_BuildPortString function to build the selector string.|
|referenceLevel|float64|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices. The default value of this attribute is hardware dependent. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgExternalAttenuation**
int32 \_\_stdcall RFmxWLAN\_CfgExternalAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 externalAttenuation);
## **Purpose**
Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer. On a MIMO session, use port::(deviceName)/(channelNumber) as a selector string to configure external attenuation for each port.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and port string. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"port::myrfsa1/0"<br>"signal::sig1/port::myrfsa1/0"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string. On a MIMO session, you can use the RFmxInstr\_BuildPortString function to build the selector string.|
|externalAttenuation|float64|Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the *Attenuation and Signal Levels* topic for your device in the *NI RF Vector Signal Analyzers Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_AutoLevel**
int32 \_\_stdcall RFmxWLAN\_AutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval);
## **Purpose**
Examines the input signal to calculate the peak power level and sets it as the value of the RFMXWLAN_ATTR_REFERENCE_LEVEL attribute. Use this function to help calculate an approximate setting for the reference level.
The RFmxWLAN Auto Level function does the following:
You can also specify the starting reference level using the RFMXWLAN_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL attribute.
When using NI-PXie 5663, NI-PXie 5665, or NI-PXie 5668R devices, NI recommends that you set an appropriate value for mechanical attenuation before calling the RFmxWLAN Auto Level function. Setting an appropriate value for mechanical attenuation reduces the number of times the attenuator settings are changed by this function, thus reducing wear and tear, and maximizing the life time of the attenuator.

1. Resets the mixer level, mixer level offset and IF output power offset.
1. Sets the starting reference level to the maximum reference level supported by the device based on the current RF attenuation, mechanical attenuation and preamp enabled settings. 
1. Iterates to adjust the reference level based on the input signal peak power. 
1. Uses immediate triggering and restores the trigger settings back to user setting after completing execution.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|measurementInterval|float64|Specifies the acquisition length. Use this value to compute the number of samples to acquire from the signal analyzer. This value is expressed in seconds. <br>Auto Level function does not use any trigger for acquisition. It ignores the user-configured trigger attributes. NI recommends that you set a sufficiently high measurement interval to ensure that the acquired waveform is at least as long as one period of the signal.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_AutoDetectSignal**
int32 \_\_stdcall RFmxWLAN\_AutoDetectSignal (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout);
## **Purpose**
Automatically detects the standard, channel bandwidth, and burst length of the input signal, and writes the RFMXWLAN_ATTR_AUTO_DETECT_SIGNAL_DETECTED_STANDARD, RFMXWLAN_ATTR_AUTO_DETECT_SIGNAL_DETECTED_CHANNEL_BANDWIDTH, and RFMXWLAN_ATTR_AUTO_DETECT_SIGNAL_DETECTED_BURST_LENGTH attributes.
You must configure the RFMXWLAN_ATTR_REFERENCE_LEVEL attribute before calling this function. If the peak power level of the input is unknown, you can call the RFmxWLAN_AutoLevel function to configure the RFMXWLAN\_ATTR\_REFERENCE\_LEVEL attribute after you set the RFMXWLAN_ATTR_STANDARD and RFMXWLAN_ATTR_CHANNEL_BANDWIDTH attributes to values corresponding to maximum expected channel bandwidth.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# Trigger Configuration

# **RFmxWLAN\_DisableTrigger**
int32 \_\_stdcall RFmxWLAN\_DisableTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Configures the device to not wait for a trigger to mark a reference point within a record. This function defines the signal triggering as immediate.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgDigitalEdgeTrigger**
int32 \_\_stdcall RFmxWLAN\_CfgDigitalEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char digitalEdgeSource[], int32 digitalEdge, float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a digital edge trigger and then marks a reference point within the record.
On a MIMO session, this function configures the digital edge trigger on the master port. By default, the RFMXWLAN_ATTR_SELECTED_PORTS attribute is configured to "segment0/chain0" and is considered as the master port.
Spectral measurements are sometimes implemented with multiple acquisitions and therefore will require that digital triggers are sent for each acquisition. Multiple factors, including the desired span versus the realtime bandwidth of the hardware, affect the number of acquisitions. RFmx recommends repeating the generation until the measurement is completed in order to ensure that all the acquisitions are triggered. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|digitalEdgeSource|char[]|Specifies the source terminal for the digital edge trigger. This parameter is used only when you set the RFMXWLAN_ATTR_TRIGGER_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. The default value of this attribute is hardware dependent. <br>To make a specific MIMO port as the trigger master, you must use the port specifier format "port::/". <br>Example:<br>"port::myrfsa1/PFI0"|

|RFMXWLAN\_VAL\_PFI0\_STR (PFI0) |The trigger is received on PFI 0.|
| :- | :- |
|RFMXWLAN\_VAL\_PFI1\_STR (PFI1) |The trigger is received on PFI 1.|
|RFMXWLAN\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0) |The trigger is received on PXI trigger line 0.|
|RFMXWLAN\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1) |The trigger is received on PXI trigger line 1.|
|RFMXWLAN\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2) |The trigger is received on PXI trigger line 2.|
|RFMXWLAN\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3) |The trigger is received on PXI trigger line 3.|
|RFMXWLAN\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4) |The trigger is received on PXI trigger line 4.|
|RFMXWLAN\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5) |The trigger is received on PXI trigger line 5.|
|RFMXWLAN\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6) |The trigger is received on PXI trigger line 6.|
|RFMXWLAN\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7) |The trigger is received on PXI trigger line 7.|
|RFMXWLAN\_VAL\_PXI\_STAR\_STR (PXI\_STAR) |The trigger is received on the PXI star trigger line.|
|RFMXWLAN\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB) |The trigger is received on the PXIe DStar B trigger line. |
|RFMXWLAN\_VAL\_TIMER\_EVENT\_STR (TimerEvent) |The trigger is received from the timer event. |

| :- | :- | :- |
|digitalEdge|int32|Specifies the active edge for the trigger. This parameter is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. |

|RFMXWLAN\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0) |The trigger asserts on the rising edge of the signal.|
| :- | :- |
|RFMXWLAN\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1) |The trigger asserts on the falling edge of the signal.|

| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgIQPowerEdgeTrigger**
int32 \_\_stdcall RFmxWLAN\_CfgIQPowerEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char IQPowerEdgeSource[], int32 IQPowerEdgeSlope, float64 IQPowerEdgeLevel, float64 triggerDelay, int32 triggerMinQuietTimeMode, float64 triggerMinQuietTimeDuration, int32 IQPowerEdgeLevelType, int32 enableTrigger);
## **Purpose**
Configures the device to wait for the complex power of the I/Q data to cross the specified threshold and then marks a reference point within the record.
On a MIMO session, this function configures the IQ Power edge trigger on the master port. By default, the RFMXWLAN_ATTR_SELECTED_PORTS attribute is configured to "segment0/chain0" and is considered as the master port. 
To trigger on bursty signals, specify a minimum quiet time, which ensures that the trigger does not occur in the middle of the burst signal. The quiet time must be set to a value smaller than the time between bursts, but large enough to ignore power changes within a burst. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"port::myrfsa1/0"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|IQPowerEdgeSource|char[]|Specifies the channel from which the device monitors the trigger. This parameter is used only when you set the RFMXWLAN_ATTR_TRIGGER_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. <br>To make a specific MIMO port as the trigger master, use the port specifier format "port::<deviceName>/<source\_terminal>".<br>Example:<br>port::myrfsa1/0|
|IQPowerEdgeSlope|int32|Specifies whether the device asserts the trigger when the signal power is rising or falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This attribute is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |

|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0) |The trigger asserts when the signal power is rising.|
| :- | :- |
|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1) |The trigger asserts when the signal power is falling.|

| :- | :- | :- |
|IQPowerEdgeLevel|float64|Specifies the power level at which the device triggers. This value is expressed in dB when you set the **IQPowerEdgeLevelType** parameter to RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE and is expressed in dBm when you set the **IQPowerEdgeLevelType** parameter to RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. <br>The device asserts the trigger when the signal exceeds the level specified by the value of this attribute, taking into consideration the specified slope. This attribute is used only when you set the RFMXWLAN_ATTR_TRIGGER_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE|
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. |
|triggerMinQuietTimeMode|int32|Specifies whether the measurement computes the minimum quiet time used for triggering.|
|triggerMinQuietTimeDuration|float64|specifies the duration for which the signal must be quiet before the signal analyzer arms the I/Q Power Edge trigger. If you set the IQ Power Edge Slope parameter to Rising Slope, the signal is quiet when it is below the trigger level. If you set the IQ Power Edge Slope parameter to Falling Slope, the signal is quiet when it is above the trigger level. The default of this property is hardware dependent. This value is expressed in seconds. |
|IQPowerEdgeLevelType|int32|Specifies the reference for the **IQPowerEdgeLevel** parameter. The **IQPowerEdgeLevel** parameter is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |

|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0) |The IQ Power Edge Level attribute is relative to the value of the RFMXWLAN_ATTR_REFERENCE_LEVEL attribute.|
| :- | :- |
|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1) |The IQ Power Edge Level attribute specifies the absolute power.|

| :- | :- | :- |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxWLAN\_CfgSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a software trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_SendSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxWLAN\_SendSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Sends a trigger to the device when you use the RFmxWLAN\_CfgTrigger function to choose a software version of a trigger and the device is waiting for the trigger to be sent. You can also use this function to override a hardware trigger.
This function returns an error in the following situations:

- You configure an invalid trigger.
- You have not previously called the RFmxWLAN_Initiate function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgStandard**
int32 \_\_stdcall RFmxWLAN\_CfgStandard (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 standard);
## **Purpose**
Configures the IEEE 802.11 standard for the signal under analysis.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|standard|int32|Specifies the signal under analysis as defined under *IEEE Standard 802.11*. <br>On a MIMO session, the supported standards are 802.11n, 802.11ac, 802.11ax, and 802.11be. |

|RFMXWLAN\_VAL\_STANDARD\_802\_11\_AG (0) |Corresponds to the OFDM based PPDU formats as defined in *IEEE Standard 802.11a-1999* and *IEEE Standard 802.11g-2003*.|
| :- | :- |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_B (1) |Corresponds to the DSSS based PPDU formats as defined in *IEEE Standard 802.11b-1999*.|
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_J (2) |Corresponds to the OFDM based PPDU formats as defined in *IEEE Standard 802.11j-2004*.|
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_P (3) |Corresponds to the OFDM based PPDU formats as defined in *IEEE Standard 802.11p-2010*.|
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_N (4) |Corresponds to the OFDM based PPDU formats as defined in *IEEE Standard 802.11n-2009*.|
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_AC (5) |Corresponds to the OFDM based PPDU formats as defined in *IEEE Standard 802.11ac-2013*.|
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_AX (6) |Corresponds to the OFDM based PPDU formats as defined in *IEEE Standard P802.11ax/D8.0*.|
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_BE (7) |Corresponds to the OFDM based PPDU formats as defined in *IEEE Standard P802.11be/D1.3*.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CfgChannelBandwidth**
int32 \_\_stdcall RFmxWLAN\_CfgChannelBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 channelBandwidth);
## **Purpose**
Configures the channel bandwidth.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|channelBandwidth|float64|Specifies the channel spacing as defined in section 3.1 of *IEEE Standard 802.11â€“2016 (pp. 130)*. This value is expressed in Hz. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# MIMO Configuration

# **RFmxWLAN\_CfgFrequencyArray**
int32 \_\_stdcall RFmxWLAN\_CfgFrequencyArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency[], int32 numberOfElements);
## **Purpose**
Configures a list of expected carrier frequencies of the RF signal to acquire. The signal analyzers tune to these frequencies based on the value you configure for the RFMXWLAN_ATTR_NUMBER_OF_FREQUENCY_SEGMENTS attribute. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|centerFrequency|float64[]|Specifies the list of center frequencies to be configured for the given number of frequency segments. This value is expressed in Hz. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# DSSS ModAcc Configuration

# **RFmxWLAN\_DSSSModAccCfgAveraging**
int32 \_\_stdcall RFmxWLAN\_DSSSModAccCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount);
## **Purpose**
Configures averaging for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for DSSSModAcc measurements. |

|RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE (1) |The measurement uses the **averagingCount** parameter as the number of acquisitions over which the results are averaged.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_DSSSModAccCfgEVMUnit**
int32 \_\_stdcall RFmxWLAN\_DSSSModAccCfgEVMUnit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 EVMUnit);
## **Purpose**
Configures EVM unit for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|EVMUnit|int32|Specifies the unit for the EVM results. |

|RFMXWLAN\_VAL\_DSSSMODACC\_EVM\_UNIT\_PERCENTAGE (0) |EVM results are returned in dB. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_EVM\_UNIT\_DB (1) |EVM results are returned as a percentage.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_DSSSModAccCfgAcquisitionLength**
int32 \_\_stdcall RFmxWLAN\_DSSSModAccCfgAcquisitionLength (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 acquisitionLengthMode, float64 acquisitionLength);
## **Purpose**
Configures the **acquisitionLength** parameter and the **acquisitionLengthMode** parameter of the acquired waveform for the measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|acquisitionLengthMode|int32|Specifies whether the measurement automatically computes the acquisition length of the waveform based on DSSSModAcc attributes. |

|RFMXWLAN\_VAL\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL (0) |Uses the acquisition length specified by the **acquisitionLength** parameter.|
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE\_AUTO (1) |Computes the acquisition length based on the RFMXWLAN_ATTR_DSSSMODACC_MEASUREMENT_OFFSET attribute and the RFMXWLAN_ATTR_DSSSMODACC_MAXIMUM_MEASUREMENT_LENGTH attribute. |

| :- | :- | :- |
|acquisitionLength|float64|Specifies the length of the waveform to be acquired for the DSSSModAcc measurement when you set the **acquisitionLengthMode** parameter to RFMXWLAN\_VAL\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_DSSSModAccCfgMeasurementLength**
int32 \_\_stdcall RFmxWLAN\_DSSSModAccCfgMeasurementLength (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementOffset, int32 maximumMeasurementLength);
## **Purpose**
Configures the measurement offset and the maximum measurement length for the DSSSModAcc measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|measurementOffset|int32|Specifies the number of data chips to be ignored from the start of the data field for the EVM computation. This value is expressed in chips. |
|maximumMeasurementLength|int32|Specifies the maximum number of data chips that the measurement uses to compute EVM. This value is expressed in chips. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_DSSSModAccCfgPowerMeasurementEnabled**
int32 \_\_stdcall RFmxWLAN\_DSSSModAccCfgPowerMeasurementEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 powerMeasurementEnabled);
## **Purpose**
Configures whether power measurement is enabled for the DSSSModAcc measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|powerMeasurementEnabled|int32|Specifies if power measurement is performed. This parameter computes power of various fields in the PPDU. Additionally, this measurement computes power over the custom gates that you can configure using the RFMXWLAN_ATTR_DSSSMODACC_POWER_NUMBER_OF_CUSTOM_GATES, the RFMXWLAN_ATTR_DSSSMODACC_POWER_CUSTOM_GATE_START_TIME and the RFMXWLAN_ATTR_DSSSMODACC_POWER_CUSTOM_GATE_STOP_TIME attributes. |

|RFMXWLAN\_VAL\_DSSSMODACC\_POWER\_MEASUREMENT\_ENABLED\_FALSE (0) |Disables power measurement.|
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_POWER\_MEASUREMENT\_ENABLED\_TRUE (1) |Enables power measurement.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_DSSSModAccCfgPowerMeasurementNumberOfCustomGates**
int32 \_\_stdcall RFmxWLAN\_DSSSModAccCfgPowerMeasurementNumberOfCustomGates (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfCustomGates);
## **Purpose**
Configures the number of custom gates for power measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|numberOfCustomGates|int32|Specifies the number of custom gates used for power measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_DSSSModAccCfgPowerMeasurementCustomGateArray**
int32 \_\_stdcall RFmxWLAN\_DSSSModAccCfgPowerMeasurementCustomGateArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startTime[], float64 stopTime[], int32 numberOfElements);
## **Purpose**
Configures the custom gate start and stop times for power measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|startTime|float64[]|Specifies the array of start time of the custom power gates. This value is expressed in seconds. A value of 0 indicates that the start time is the start of the PPDU. |
|stopTime|float64[]|Specifies the array of stop time of the custom power gates. This value is expressed in seconds. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# OFDM ModAcc Configuration

# **RFmxWLAN\_OFDMModAccCfgAveraging**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount);
## **Purpose**
Configures averaging for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for OFDMModAcc measurements. |

|RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE (1) |The measurement uses the value of the **averagingCount** parameter as the number of acquisitions over which the results are averaged.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgMeasurementMode**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgMeasurementMode (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMode);
## **Purpose**
Configures the measurement mode for the OFDMModAcc measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|measurementMode|int32|Specifies whether the measurement should calibrate the noise floor of the analyzer or perform the OFDMModAcc measurement. |

|RFMXWLAN\_VAL\_OFDMMODACC\_MEASUREMENT\_MODE\_MEASURE (0) |The OFDMModAcc measurement is performed on the acquired signal. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1) |The OFDMModAcc measurement measures the noise floor of the instrument across the frequency range of interest determined by the carrier frequency and channel bandwidth. In this mode, the measurement expects that the signal generator to be turned off and checks whether no signal power is detected at the RF In port of the analyzer beyond a certain threshold. All scalar results and traces are invalid in this mode. Even if the instrument noise floor is previously calibrated, the measurement performs all the required acquisitions and overwrites any pre-existing noise floor calibration data. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgEVMUnit**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgEVMUnit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 EVMUnit);
## **Purpose**
Configures EVM unit for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|EVMUnit|int32|Specifies the unit for the EVM results. |

|RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_UNIT\_PERCENTAGE (0) |EVM results are returned in dB. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_UNIT\_DB (1) |EVM results are returned as a percentage.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgAcquisitionLength**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgAcquisitionLength (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 acquisitionLengthMode, float64 acquisitionLength);
## **Purpose**
Configures the **acquisitionLength** parameter and the **acquisitionLengthMode** parameter of the acquired waveform for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|acquisitionLengthMode|int32|Specifies whether the measurement automatically computes the acquisition length of the waveform based on other OFDMModAcc attributes. |

|RFMXWLAN\_VAL\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL (0) |Uses the acquisition length specified by the RFMXWLAN_ATTR_OFDMMODACC_ACQUISITION_LENGTH attribute. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE\_AUTO (1) |Computes the acquisition length based on the RFMXWLAN_ATTR_OFDMMODACC_MEASUREMENT_OFFSET and the RFMXWLAN_ATTR_OFDMMODACC_MAXIMUM_MEASUREMENT_LENGTH attributes.|

| :- | :- | :- |
|acquisitionLength|float64|Specifies the length of the waveform to be acquired for the OFDMModAcc measurement when you set the **acquisitionLengthMode** parameter to RFMXWLAN\_VAL\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgMeasurementLength**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgMeasurementLength (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementOffset, int32 maximumMeasurementLength);
## **Purpose**
Configures the measurement offset and maximum measurement length for the OFDMModAcc EVM measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|measurementOffset|int32|Specifies the number of data OFDM symbols to be ignored from the start of the data field for EVM computation. |
|maximumMeasurementLength|int32|Specifies the maximum number of data OFDM symbols that the measurement uses to compute EVM. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgFrequencyErrorEstimationMethod**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgFrequencyErrorEstimationMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 frequencyErrorEstimationMethod);
## **Purpose**
Configures the frequency error estimation method for the OFDMModAcc measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|frequencyErrorEstimationMethod|int32|Specifies the PPDU fields that the measurement uses to estimate the carrier frequency error in the acquired signal. |

|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_DISABLED (0) |Carrier frequency error is not computed and the corresponding result is returned as NaN. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_INITIAL\_PREAMBLE (1) |Initial short and long training fields in the PPDU are used.|
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_PREAMBLE (2) |Initial short and long training fields along with the SIGnal fields are used.|
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_PREAMBLE\_AND\_PILOTS (3) |The initial short and long training fields, SIGnal fields, and the pilot subcarriers in the DATA field are used.|
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_PREAMBLE\_PILOTS\_AND\_DATA (4) |The initial short and long training fields, SIGnal fields, and all the subcarriers in the DATA field are used.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgCommonClockSourceEnabled**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgCommonClockSourceEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 commonClockSourceEnabled);
## **Purpose**
Configures whether the transmitter uses the same reference clock signal for generating the RF carrier and for the symbol clock.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|commonClockSourceEnabled|int32|Specifies if the transmitter uses the same reference clock signal for generating the RF carrier and the symbol clock. |

|RFMXWLAN\_VAL\_OFDMMODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_FALSE (0) |Specifies that the transmitter does not use a common reference clock. The OFDMModAcc measurement computes the symbol clock error and carrier frequency error independently. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE (1) |Specifies that the transmitter uses a common reference clock. The OFDMModAcc measurement derives the symbol clock error from the configured center frequency and carrier frequency error.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgAmplitudeTrackingEnabled**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgAmplitudeTrackingEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 amplitudeTrackingEnabled);
## **Purpose**
Configures whether to enable pilot-based mean amplitude tracking per OFDM data symbol.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|amplitudeTrackingEnabled|int32|Specifies whether to enable pilot-based mean amplitude tracking per OFDM data symbol. Amplitude tracking is useful if the mean amplitude of the OFDM symbols in a PPDU varies over time. However, enabling tracking may degrade EVM because of attempts to track random amplitude distortions caused by additive noise and other distortions. |

|RFMXWLAN\_VAL\_OFDMMODACC\_AMPLITUDE\_TRACKING\_ENABLED\_FALSE (0) |Amplitude tracking is disabled.|
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_AMPLITUDE\_TRACKING\_ENABLED\_TRUE (1) |Amplitude tracking is enabled.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgPhaseTrackingEnabled**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgPhaseTrackingEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 phaseTrackingEnabled);
## **Purpose**
Configures whether to enable pilot-based common phase error correction per OFDM data symbol.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|phaseTrackingEnabled|int32|Specifies whether to enable pilot-based common phase error correction per OFDM data symbol. Phase tracking is useful for tracking the phase variation over the modulation symbol caused by the residual frequency offset and phase noise. |

|RFMXWLAN\_VAL\_OFDMMODACC\_PHASE\_TRACKING\_ENABLED\_FALSE (0) |Phase tracking is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_PHASE\_TRACKING\_ENABLED\_TRUE (1) |Phase tracking is enabled. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgSymbolClockErrorCorrectionEnabled**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgSymbolClockErrorCorrectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 symbolClockErrorCorrectionEnabled);
## **Purpose**
Configures whether to enable symbol clock error correction.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|symbolClockErrorCorrectionEnabled|int32|Specifies whether to enable symbol clock error correction. |

|RFMXWLAN\_VAL\_OFDMMODACC\_SYMBOL\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_FALSE (0) |Symbol clock error correction is disabled.|
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_SYMBOL\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_TRUE (1) |Symbol clock error correction is enabled.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgChannelEstimationType**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgChannelEstimationType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 channelEstimationType);
## **Purpose**
Configures the fields in the PPDU used to estimate the channel frequency response.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|channelEstimationType|int32|Specifies the fields in the PPDU used to estimate the channel frequency response. |

|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_TYPE\_REFERENCE (0) |The channel is estimated using long training fields (LTFs) in the preamble and the most recently received midamble, if present.|
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_TYPE\_REFERENCE\_AND\_DATA (1) |The channel is estimated using long training fields (LTFs) in the preamble, the midamble (if present), and the data field.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgNoiseCompensationEnabled**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgNoiseCompensationEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseCompensationEnabled);
## **Purpose**
Configures whether to enable EVM noise compensation for the OFDMModAcc measurement.
**supporteddevices:**PXIe-5830/5831/5832/5646/5840/5841.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|noiseCompensationEnabled|int32|Specifies whether the contribution of the instrument noise is compensated for EVM computation. |

|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0) |Disables instrument noise compensation for EVM results.|
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1) |Enables instrument noise compensation for EVM results. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgOptimizeDynamicRangeForEVM**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgOptimizeDynamicRangeForEVM (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 optimizeDynamicRangeForEVMEnabled, float64 optimizeDynamicRangeForEVMMargin);
## **Purpose**
Specifies whether to optimize analyzerâ€™s dynamic range for the EVM measurement.
**supporteddevices:**PXIe-5646/5840/5841.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|optimizeDynamicRangeForEVMEnabled|int32|Specifies whether to optimize the analyzerâ€™s dynamic range for the EVM measurement. This parameter computes optimum attenuation settings for the analyzer based on the reference level you specify while still avoiding ADC or onboard signal processing (OSP) overflow. When you specify the reference level and you notice an overflow error, you can increase the reference level or specify a margin above the reference level by configuring the **optimizeDynamicRangeForEVMMargin** parameter. |

|RFMXWLAN\_VAL\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED\_FALSE (0) |Specifies that the dynamic range is not optimized for EVM measurement. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED\_TRUE (1) |Specifies that the dynamic range is optimized for EVM measurement. |

| :- | :- | :- |
|optimizeDynamicRangeForEVMMargin|float64|Specifies the margin above the reference level you specify when you set the **optimizeDynamicRangeForEVMEnabled** parameter to RFMXWLAN\_VAL\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED\_TRUE. This value is expressed in dB. When the parameter's value is 0, the dynamic range is optimized. When you set a positive value to the parameter, the dynamic range reduces from the optimized dynamic range. You can use this parameter to avoid ADC and onboard signal processing (OSP) overflows. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccClearNoiseCalibrationDatabase**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccClearNoiseCalibrationDatabase (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Clears the noise calibration database used for EVM noise compensation.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccValidateCalibrationData**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccValidateCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* calibrationDataValid);
## **Purpose**
Indicates whether calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|calibrationDataValid|int32\*|Returns whether the calibration data is valid.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfg1ReferenceWaveform**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfg1ReferenceWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, NIComplexSingle referenceWaveform[], int32 arraySize);
## **Purpose**
Configures the reference waveform for a SISO measurement when you set the RFMXWLAN_ATTR_OFDMMODACC_EVM_REFERENCE_DATA_SYMBOLS_MODE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE\_REFERENCE\_WAVEFORM. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|x0|float64|Specifies the starting time of the reference waveform. This value is expressed in seconds. |
|dx|float64|Specifies the sampling interval of the reference waveform. This value is expressed in seconds. |
|referenceWaveform|NIComplexSingle[]|Specifies an array of waveform samples of the reference waveform. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfg1ReferenceWaveformSplit**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfg1ReferenceWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, float32 I[], float32 Q[], int32 arraySize);
## **Purpose**
Configures the reference waveform for a SISO measurement when you set the RFMXWLAN_ATTR_OFDMMODACC_EVM_REFERENCE_DATA_SYMBOLS_MODE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE\_REFERENCE\_WAVEFORM. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|x0|float64|Specifies the starting time of the reference waveform. This value is expressed in seconds.|
|dx|float64|Specifies the sampling interval of the reference waveform. This value is expressed in seconds.|
|I|float32[]|Specifies an imaginary part of an array of waveform samples of the reference waveform.|
|Q|float32[]|Specifies the real part of an array of waveform samples of the reference waveform.|
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgNReferenceWaveforms**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgNReferenceWaveforms (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0[], float64 dx[], NIComplexSingle referenceWaveform[], int32 referenceWaveformSize[], int32 arraySize);
## **Purpose**
Configures the reference waveform array for a MIMO measurement when you set the RFMXWLAN_ATTR_OFDMMODACC_EVM_REFERENCE_DATA_SYMBOLS_MODE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE\_REFERENCE\_WAVEFORM. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|x0|float64[]|Specifies the starting time of the reference waveform. This value is expressed in seconds. |
|dx|float64[]|Specifies the sampling interval of the reference waveform. This value is expressed in seconds. |
|referenceWaveform|NIComplexSingle[]|Specifies an array of waveform samples of the reference waveform. |
|referenceWaveformSize|int32[]|Specifies the size of reference waveform.|
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccCfgNReferenceWaveformsSplit**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccCfgNReferenceWaveformsSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0[], float64 dx[], float32 I[], float32 Q[], int32 referenceWaveformSize[], int32 arraySize);
## **Purpose**
Configures the reference waveform array for a MIMO measurement when you set the RFMXWLAN_ATTR_OFDMMODACC_EVM_REFERENCE_DATA_SYMBOLS_MODE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE\_REFERENCE\_WAVEFORM. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|x0|float64[]|Specifies the starting time of the reference waveform. This value is expressed in seconds. |
|dx|float64[]|Specifies the sampling interval of the reference waveform. This value is expressed in seconds. |
|referenceWaveform|NIComplexSingle[]|Specifies an imaginary part of an array of waveform samples of the reference waveform. |
|referenceWaveform|NIComplexSingle[]|Specifies the real part of an array of waveform samples of the reference waveform. |
|referenceWaveformSize|int32[]|Specifies the size of reference waveform.|
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_OFDMModAccAutoLevel**
int32 \_\_stdcall RFmxWLAN\_OFDMModAccAutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout);
## **Purpose**
Performs the user-configured ModAcc measurement at multiple reference levels relative to the user-configured Reference Level attribute and configures the reference level corresponding to the lowest OFDMModAcc Results Composite RMS EVM Mean result. 
This function only measures at the reference levels that do not result in an ADC or OSP overflow when you set the OFDMModAcc Auto Level Allow Overflow attribute to **false**. If you set the OFDMModAcc Auto Level Allow Overflow attribute to **true**, this function measures at a few reference levels beyond the overflow. 
This function expects:
Auto level needs to be performed again if the input signal or RFmx configuration changes.
For repeatable results, you must make sure that the OFDMModAcc measurement is repeatable.
This function measures EVM at reference levels starting at an integer at least 1 dB above the value you configure for the Reference Level attribute, extending upto 12 dB lower when you set the OFDMModAcc Auto Level Allow Overflow attribute to **false**, and up to 17 dB lower when you set the OFDMModAcc Auto Level Allow Overflow attribute to **true** with a step size of 0.5 dB.
When you use this function with the OFDMModAcc Noise Comp Enabled attribute set to **true**, you need to make sure that valid noise calibration data is available for the above measurements. 

- A valid OFDMModAcc measurement configuration
- Reference Level attribute set to peak power of the signal
- Repetitive signals at the analyzer's input along with trigger settings that measure the same portion of the waveform every time the measurement is performed
- No other measurements are running in parallel
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# SEM Configuration

# **RFmxWLAN\_SEMCfgAveraging**
int32 \_\_stdcall RFmxWLAN\_SEMCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the SEM. |

|RFMXWLAN\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE (1) |The measurement uses the **averagingCount** parameter as the number of acquisitions over which the results are averaged.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXWLAN\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for SEM measurement. |

|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one record to the next.|
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_MINIMUM (4) |The least power in the spectrum at each frequency bin is retained from one record to the next.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_SEMCfgSweepTime**
int32 \_\_stdcall RFmxWLAN\_SEMCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the sweep time for the SEM measurement is computed automatically by the measurement or is configured by you. |

|RFMXWLAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE (0) |The sweep time you configure using the **sweepTime** parameter is used as the sweep time for the SEM measurement.|
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE (1) |The sweep time is computed automatically based on the configured standard.|

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time for the SEM measurement. This value is expressed in seconds. This parameter is ignored when you set the **Sweep Time Auto** parameter to RFMXWLAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE. The default value is 1 ms|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_SEMCfgSpan**
int32 \_\_stdcall RFmxWLAN\_SEMCfgSpan (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 spanAuto, float64 span);
## **Purpose**
Configures the frequency range around the center frequency to be acquired for the SEM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|spanAuto|int32|Specifies whether the frequency range of the spectrum used for the SEM measurement is computed automatically by the measurement or is configured by you. This parameter is applicable when you set the RFMXWLAN_ATTR_SEM_MASK_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD. |

|RFMXWLAN\_VAL\_SEM\_SPAN\_AUTO\_FALSE (0) |The span you configure is used as the frequency range for the SEM measurement.|
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_SPAN\_AUTO\_TRUE (1) |The span is automatically computed based on the configured standard and bandwidth.|

| :- | :- | :- |
|span|float64|Specifies the frequency range of the spectrum that is used for the SEM measurement. This value is expressed in Hz. This parameter is applicable only when you set the **spanAuto** parameter to RFMXWLAN\_VAL\_SEM\_SPAN\_AUTO\_FALSE, and the RFMXWLAN_ATTR_SEM_MASK_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_SEMCfgMaskType**
int32 \_\_stdcall RFmxWLAN\_SEMCfgMaskType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 maskType);
## **Purpose**
Configures the mask type for the SEM measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|maskType|int32|Specifies whether the mask used for the SEM measurement is as per the 3GPP standard or specified by you. |

|RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD (0) |Mask limits are configured as per the standard.|
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_CUSTOM (1) |Mask limits are configured by you.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_SEMCfgNumberOfOffsets**
int32 \_\_stdcall RFmxWLAN\_SEMCfgNumberOfOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfOffsets);
## **Purpose**
Configures the number of offset segments for the SEM measurement when you set the RFMXWLAN_ATTR_SEM_MASK_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_CUSTOM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|numberOfOffsets|int32|Specifies the number of SEM offset segments. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# Array Configuration

# **RFmxWLAN\_SEMCfgOffsetFrequencyArray**
int32 \_\_stdcall RFmxWLAN\_SEMCfgOffsetFrequencyArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetStartFrequency[], float64 offsetStopFrequency[], int32 offsetSideband[], int32 numberOfElements);
## **Purpose**
Configures the array of offset start and stop frequencies and specifies whether the offsets are present on one side, or on both the sides of the carrier when you set the RFMXWLAN_ATTR_SEM_MASK_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_CUSTOM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|offsetStartFrequency|float64[]|Specifies the array of offset start frequencies, relative to the carrier frequency. This value is expressed in Hz. |
|offsetStopFrequency|float64[]|Specifies the array of offset stop frequencies, relative to the carrier frequency. This value is expressed in Hz. |
|offsetSideband|int32[]|Specifies whether the offset segments present on one or both sides of the carrier. |

|RFMXWLAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0) |Configures a lower offset segment to the left of the carrier. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1) |Configures an upper offset segment to the right of the carrier.|
|RFMXWLAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2) |Configures both negative and positive offset segments.|

| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_SEMCfgOffsetRelativeLimitArray**
int32 \_\_stdcall RFmxWLAN\_SEMCfgOffsetRelativeLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeLimitStart[], float64 relativeLimitStop[], int32 numberOfElements);
## **Purpose**
Configures an array of relative mask limits corresponding the start and stop frequencies of the offsets when you set the RFMXWLAN_ATTR_SEM_MASK_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_CUSTOM. The relative limits are relative to the peak power of the carrier.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|relativeLimitStart|float64[]|Specifies the array of relative power limits corresponding to the start frequencies of the offsets. The relative limits are relative to the peak power of the carrier. This value is expressed in dB. |
|relativeLimitStop|float64[]|Specifies the array of relative power limits corresponding to the stop frequencies of the offsets. The relative limits are relative to the peak power of the carrier. This value is expressed in dB. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# TXP Configuration

# **RFmxWLAN\_TXPCfgAveraging**
int32 \_\_stdcall RFmxWLAN\_TXPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount);
## **Purpose**
Configures averaging for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the TXP measurement. |

|RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE (1) |The measurement uses the **averagingCount** parameter as the number of acquisitions over which the results are averaged.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_TXPCfgMaximumMeasurementInterval**
int32 \_\_stdcall RFmxWLAN\_TXPCfgMaximumMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 maximumMeasurementInterval);
## **Purpose**
Configures the maximum measurement interval for the TXP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|maximumMeasurementInterval|float64|Specifies the maximum measurement interval. This value is expressed in seconds. When you set the RFMXWLAN_ATTR_TXP_BURST_DETECTION_ENABLED attribute to RFMXWLAN\_VAL\_TXP\_BURST\_DETECTION\_ENABLED\_TRUE, the measurement interval used is equal to the smaller of the duration of the WLAN packet under analysis or the value you set for this parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_TXPCfgBurstDetectionEnabled**
int32 \_\_stdcall RFmxWLAN\_TXPCfgBurstDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 burstDetectionEnabled);
## **Purpose**
Configures burst detection for the TXP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|burstDetectionEnabled|int32|Specifies whether the measurement detects the start and the end of a WLAN packet automatically. |

|RFMXWLAN\_VAL\_TXP\_BURST\_DETECTION\_ENABLED\_FALSE (0) |Disables burst detection.|
| :- | :- |
|RFMXWLAN\_VAL\_TXP\_BURST\_DETECTION\_ENABLED\_TRUE (1) |Enables burst detection.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# PowerRamp Configuration

# **RFmxWLAN\_PowerRampCfgAveraging**
int32 \_\_stdcall RFmxWLAN\_PowerRampCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount);
## **Purpose**
Configures averaging for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the PowerRamp measurement. |

|RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_TRUE (1) |The measurement uses the **averagingCount** parameter as the number of acquisitions over which the results are averaged.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_TRUE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_PowerRampCfgAcquisitionLength**
int32 \_\_stdcall RFmxWLAN\_PowerRampCfgAcquisitionLength (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 acquisitionLength);
## **Purpose**
Configures the waveform acquisition length for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|acquisitionLength|float64|Specifies the duration of the signal to be acquired for the PowerRamp measurement. This value is expressed in seconds. You must set this parameter to a value that is greater than or equal to the duration of the PPDU under analysis, so that the acquired signal contains both rising and falling power ramp transitions. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



