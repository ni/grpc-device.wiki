# Fetch Results Functions
  - [**Modacc**](#modacc)
    - [**RFmxNR\_ModAccFetchRMSEVMPerSubcarrierMeanTrace**](#RFmxNR_ModAccFetchRMSEVMPerSubcarrierMeanTrace)
    - [**RFmxNR\_ModAccFetchPeakEVMPerSubcarrierMaximumTrace**](#RFmxNR_ModAccFetchPeakEVMPerSubcarrierMaximumTrace)
    - [**RFmxNR\_ModAccFetchRMSEVMPerSlotMeanTrace**](#RFmxNR_ModAccFetchRMSEVMPerSlotMeanTrace)
    - [**RFmxNR\_ModAccFetchPeakEVMPerSlotMaximumTrace**](#RFmxNR_ModAccFetchPeakEVMPerSlotMaximumTrace)
    - [**RFmxNR\_ModAccFetchRMSEVMPerSymbolMeanTrace**](#RFmxNR_ModAccFetchRMSEVMPerSymbolMeanTrace)
    - [**RFmxNR\_ModAccFetchPeakEVMPerSymbolMaximumTrace**](#RFmxNR_ModAccFetchPeakEVMPerSymbolMaximumTrace)
    - [**RFmxNR\_ModAccFetchRMSEVMHighPerSymbolMeanTrace**](#RFmxNR_ModAccFetchRMSEVMHighPerSymbolMeanTrace)
    - [**RFmxNR\_ModAccFetchRMSEVMLowPerSymbolMeanTrace**](#RFmxNR_ModAccFetchRMSEVMLowPerSymbolMeanTrace)
    - [**RFmxNR\_ModAccFetchSpectralFlatnessTrace**](#RFmxNR_ModAccFetchSpectralFlatnessTrace)
    - [**RFmxNR\_ModAccFetchSubblockInBandEmissionTrace**](#RFmxNR_ModAccFetchSubblockInBandEmissionTrace)
    - [**RFmxNR\_ModAccFetchInBandEmissionTrace**](#RFmxNR_ModAccFetchInBandEmissionTrace)
    - [**RFmxNR\_ModAccFetchIQGainImbalancePerSubcarrierMeanTrace**](#RFmxNR_ModAccFetchIQGainImbalancePerSubcarrierMeanTrace)
    - [**RFmxNR\_ModAccFetchIQQuadratureErrorPerSubcarrierMeanTrace**](#RFmxNR_ModAccFetchIQQuadratureErrorPerSubcarrierMeanTrace)
    - [**RFmxNR\_ModAccFetchPUSCHDataConstellationTrace**](#RFmxNR_ModAccFetchPUSCHDataConstellationTrace)
    - [**RFmxNR\_ModAccFetchPUSCHDMRSConstellationTrace**](#RFmxNR_ModAccFetchPUSCHDMRSConstellationTrace)
    - [**RFmxNR\_ModAccFetchPUSCHPTRSConstellationTrace**](#RFmxNR_ModAccFetchPUSCHPTRSConstellationTrace)
    - [**RFmxNR\_ModAccFetchPUSCHDemodulatedBits**](#RFmxNR_ModAccFetchPUSCHDemodulatedBits)
    - [**RFmxNR\_ModAccFetchPDSCHDMRSConstellationTrace**](#RFmxNR_ModAccFetchPDSCHDMRSConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCHPTRSConstellationTrace**](#RFmxNR_ModAccFetchPDSCHPTRSConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCHQPSKConstellationTrace**](#RFmxNR_ModAccFetchPDSCHQPSKConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCH16QAMConstellationTrace**](#RFmxNR_ModAccFetchPDSCH16QAMConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCH1024QAMConstellationTrace**](#RFmxNR_ModAccFetchPDSCH1024QAMConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCH8PSKConstellationTrace**](#RFmxNR_ModAccFetchPDSCH8PSKConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCHDemodulatedBits**](#RFmxNR_ModAccFetchPDSCHDemodulatedBits)
    - [**RFmxNR\_ModAccFetchPDSCH16QAMConstellationTraceSplit**](#RFmxNR_ModAccFetchPDSCH16QAMConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPDSCH256QAMConstellationTrace**](#RFmxNR_ModAccFetchPDSCH256QAMConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCH256QAMConstellationTraceSplit**](#RFmxNR_ModAccFetchPDSCH256QAMConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPDSCH64QAMConstellationTrace**](#RFmxNR_ModAccFetchPDSCH64QAMConstellationTrace)
    - [**RFmxNR\_ModAccFetchPDSCH64QAMConstellationTraceSplit**](#RFmxNR_ModAccFetchPDSCH64QAMConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPDSCHDMRSConstellationTraceSplit**](#RFmxNR_ModAccFetchPDSCHDMRSConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPDSCHPTRSConstellationTraceSplit**](#RFmxNR_ModAccFetchPDSCHPTRSConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPDSCHQPSKConstellationTraceSplit**](#RFmxNR_ModAccFetchPDSCHQPSKConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPUSCHDataConstellationTraceSplit**](#RFmxNR_ModAccFetchPUSCHDataConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPUSCHDMRSConstellationTraceSplit**](#RFmxNR_ModAccFetchPUSCHDMRSConstellationTraceSplit)
    - [**RFmxNR\_ModAccFetchPUSCHPTRSConstellationTraceSplit**](#RFmxNR_ModAccFetchPUSCHPTRSConstellationTraceSplit)
  - [**ACP**](#acp)
    - [**RFmxNR\_ACPFetchTotalAggregatedPower**](#RFmxNR_ACPFetchTotalAggregatedPower)
    - [**RFmxNR\_ACPFetchSubblockMeasurement**](#RFmxNR_ACPFetchSubblockMeasurement)
    - [**RFmxNR\_ACPFetchComponentCarrierMeasurement**](#RFmxNR_ACPFetchComponentCarrierMeasurement)
    - [**RFmxNR\_ACPFetchComponentCarrierMeasurementArray**](#RFmxNR_ACPFetchComponentCarrierMeasurementArray)
    - [**RFmxNR\_ACPFetchOffsetMeasurement**](#RFmxNR_ACPFetchOffsetMeasurement)
    - [**RFmxNR\_ACPFetchOffsetMeasurementArray**](#RFmxNR_ACPFetchOffsetMeasurementArray)
    - [**RFmxNR\_ACPFetchSpectrum**](#RFmxNR_ACPFetchSpectrum)
    - [**RFmxNR\_ACPFetchRelativePowersTrace**](#RFmxNR_ACPFetchRelativePowersTrace)
    - [**RFmxNR\_ACPFetchAbsolutePowersTrace**](#RFmxNR_ACPFetchAbsolutePowersTrace)
  - [**CHP**](#chp)
    - [**RFmxNR\_CHPFetchTotalAggregatedPower**](#RFmxNR_CHPFetchTotalAggregatedPower)
    - [**RFmxNR\_CHPFetchSubblockPower**](#RFmxNR_CHPFetchSubblockPower)
    - [**RFmxNR\_CHPFetchComponentCarrierMeasurement**](#RFmxNR_CHPFetchComponentCarrierMeasurement)
    - [**RFmxNR\_CHPFetchComponentCarrierMeasurementArray**](#RFmxNR_CHPFetchComponentCarrierMeasurementArray)
    - [**RFmxNR\_CHPFetchSpectrum**](#RFmxNR_CHPFetchSpectrum)
  - [**OBW**](#obw)
    - [**RFmxNR\_OBWFetchMeasurement**](#RFmxNR_OBWFetchMeasurement)
    - [**RFmxNR\_OBWFetchSpectrum**](#RFmxNR_OBWFetchSpectrum)
  - [**SEM**](#sem)
    - [**RFmxNR\_SEMFetchTotalAggregatedPower**](#RFmxNR_SEMFetchTotalAggregatedPower)
    - [**RFmxNR\_SEMFetchMeasurementStatus**](#RFmxNR_SEMFetchMeasurementStatus)
    - [**RFmxNR\_SEMFetchSubblockMeasurement**](#RFmxNR_SEMFetchSubblockMeasurement)
    - [**RFmxNR\_SEMFetchComponentCarrierMeasurement**](#RFmxNR_SEMFetchComponentCarrierMeasurement)
    - [**RFmxNR\_SEMFetchLowerOffsetMargin**](#RFmxNR_SEMFetchLowerOffsetMargin)
    - [**RFmxNR\_SEMFetchLowerOffsetPower**](#RFmxNR_SEMFetchLowerOffsetPower)
    - [**RFmxNR\_SEMFetchUpperOffsetMargin**](#RFmxNR_SEMFetchUpperOffsetMargin)
    - [**RFmxNR\_SEMFetchUpperOffsetPower**](#RFmxNR_SEMFetchUpperOffsetPower)
    - [**RFmxNR\_SEMFetchComponentCarrierMeasurementArray**](#RFmxNR_SEMFetchComponentCarrierMeasurementArray)
    - [**RFmxNR\_SEMFetchLowerOffsetMarginArray**](#RFmxNR_SEMFetchLowerOffsetMarginArray)
    - [**RFmxNR\_SEMFetchLowerOffsetPowerArray**](#RFmxNR_SEMFetchLowerOffsetPowerArray)
    - [**RFmxNR\_SEMFetchUpperOffsetMarginArray**](#RFmxNR_SEMFetchUpperOffsetMarginArray)
    - [**RFmxNR\_SEMFetchUpperOffsetPowerArray**](#RFmxNR_SEMFetchUpperOffsetPowerArray)
    - [**RFmxNR\_SEMFetchSpectrum**](#RFmxNR_SEMFetchSpectrum)
  - [**TXP**](#txp)
    - [**RFmxNR\_TXPFetchMeasurement**](#RFmxNR_TXPFetchMeasurement)
    - [**RFmxNR\_TXPFetchPowerTrace**](#RFmxNR_TXPFetchPowerTrace)
  - [**Pvt**](#pvt)
    - [**RFmxNR\_PVTFetchMeasurement**](#RFmxNR_PVTFetchMeasurement)
    - [**RFmxNR\_PVTFetchMeasurementArray**](#RFmxNR_PVTFetchMeasurementArray)
    - [**RFmxNR\_PVTFetchSignalPowerTrace**](#RFmxNR_PVTFetchSignalPowerTrace)
    - [**RFmxNR\_PVTFetchWindowedSignalPowerTrace**](#RFmxNR_PVTFetchWindowedSignalPowerTrace)
  - [**Build String**](#build-string)
    - [**RFmxNR\_BuildSignalString**](#RFmxNR_BuildSignalString)
    - [**RFmxNR\_BuildSubblockString**](#RFmxNR_BuildSubblockString)
    - [**RFmxNR\_BuildOffsetString**](#RFmxNR_BuildOffsetString)
    - [**RFmxNR\_BuildCarrierString**](#RFmxNR_BuildCarrierString)
    - [**RFmxNR\_BuildBandwidthPartString**](#RFmxNR_BuildBandwidthPartString)
    - [**RFmxNR\_BuildUserString**](#RFmxNR_BuildUserString)
    - [**RFmxNR\_BuildPUSCHString**](#RFmxNR_BuildPUSCHString)
    - [**RFmxNR\_BuildPUSCHClusterString**](#RFmxNR_BuildPUSCHClusterString)
    - [**RFmxNR\_BuildPDSCHString**](#RFmxNR_BuildPDSCHString)
    - [**RFmxNR\_BuildPDSCHClusterString**](#RFmxNR_BuildPDSCHClusterString)
# Modacc

# **RFmxNR\_ModAccFetchRMSEVMPerSubcarrierMeanTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchRMSEVMPerSubcarrierMeanTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 RMSEVMPerSubcarrierMean[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the EVM of each allocated subcarrier averaged across all the symbols within the measurement length. 
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|RMSEVMPerSubcarrierMean|float32[]|Returns an array the EVM of each allocated subcarrier averaged across all the symbols within the measurement length.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPeakEVMPerSubcarrierMaximumTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPeakEVMPerSubcarrierMaximumTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 peakEVMPerSubcarrierMaximum[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the peak value of EVM for each allocated subcarrier computed across all the symbols within the measurement length. 
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|peakEVMPerSubcarrierMaximum|float32[]|Returns an array the peak value of EVM for each allocated subcarrier computed across all the symbols within the measurement length. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchRMSEVMPerSlotMeanTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchRMSEVMPerSlotMeanTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 RMSEVMPerSlotMean[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the EVM of each slot averaged across all the symbols and all the allocated subcarriers within each slot.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|RMSEVMPerSlotMean|float32[]|Returns an array the EVM of each slot averaged across all the symbols and all the allocated subcarriers within each slot.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPeakEVMPerSlotMaximumTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPeakEVMPerSlotMaximumTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 peakEVMPerSlotMaximum[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the peak value of EVM for each slot computed across all the symbols and all the allocated subcarriers.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|peakEVMPerSlotMaximum|float32[]|Returns an array the peak value of EVM for each slot computed across all the symbols and all the allocated subcarriers.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchRMSEVMPerSymbolMeanTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchRMSEVMPerSymbolMeanTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 RMSEVMPerSymbolMean[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the EVM on each symbol within the measurement length averaged across all the allocated subcarriers.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|RMSEVMPerSymbolMean|float32[]|Returns an array the EVM on each symbol within the measurement length averaged across all the allocated subcarriers.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPeakEVMPerSymbolMaximumTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPeakEVMPerSymbolMaximumTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 peakEVMPerSymbolMaximum[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the peak value of EVM for each symbol computed across all the allocated subcarriers.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|peakEVMPerSymbolMaximum|float32[]|Returns an array the the peak value of EVM for each symbol computed across all the allocated subcarriers.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchRMSEVMHighPerSymbolMeanTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchRMSEVMHighPerSymbolMeanTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 RMSEVMHighPerSymbolMean[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the EVM per symbol trace for all confgured slots. The EVM is obtained by using FFT window position Delta\_C+W/2.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|RMSEVMHighPerSymbolMean|float32[]|Returns an array of the EVM per symbol for all confgured slots.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchRMSEVMLowPerSymbolMeanTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchRMSEVMLowPerSymbolMeanTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 RMSEVMLowPerSymbolMean[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the EVM per symbol trace for all confgured slots. The EVM is obtained by using FFT window position Delta\_C-W/2.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|RMSEVMLowPerSymbolMean|float32[]|Returns an array of the EVM per symbol for all confgured slots.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchSpectralFlatnessTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchSpectralFlatnessTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectralFlatness[], float32 spectralFlatnessLowerMask[], float32 spectralFlatnessUpperMask[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns the spectral flatness, upper mask, and lower mask traces. Spectral flatness is the magnitude of equalizer coefficients at each allocated subcarrier. Lower and upper masks are derived from section 6.5.2.4.5 of *3GPP TS 38.521-1* specification. 
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|spectralFlatness|float32[]|Returns an array of the spectral flatness values at each allocated subcarrier.|
|spectralFlatnessLowerMask|float32[]|Returns an array of the lower mask values for the spectral flatness.|
|spectralFlatnessUpperMask|float32[]|Returns an array of the upper mask values for the spectral flatness.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchSubblockInBandEmissionTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchSubblockInBandEmissionTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 subblockInBandEmission[], float64 subblockInBandEmissionMask[], float64 subblockInBandEmissionRBIndices[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns the in-band emission trace and limit trace for the the subblocks aggregated bandwidth. In-band emission is measured as the ratio of the power in non-allocated resource blocks to the power in the allocated resource blocks averaged over the measurement interval. The IBE for various regions (general, carrier leakage, and I/Q Image) are obtained and concatenated to form a composite trace and the limits are defined in section 6.4A.2.2.2 of *3GPP 38.101-1*, and section 6.4A.2.3 of *3GPP 38.101-2*. The trace is not returned when there is clustered PUSCH allocation, or when there is more than one active carrier, or when there is full allocation of resource blocks, or when carriers with different sub-carrier spacing are aggregated, or when the number of carriers is greater than 2.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|subblockInBandEmission|float64[]|Returns the array of subblock in-band emission measurement trace. |
|subblockInBandEmissionMask|float64[]|Returns the array of subblock in-band emission mask trace. |
|subblockInBandEmissionRBIndices|float64[]|Returns the array of resource block indices for the subblock in-band emission trace. It can have non integer values depending upon the spacing between carriers. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchInBandEmissionTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchInBandEmissionTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 inBandEmission[], float32 inBandEmissionMask[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-band emission trace and limits trace for the component carrier. In-band emission is measured as the ratio of the power in non-allocated resource blocks to the power in the allocated resource blocks averaged over the measurement interval. The IBE for various regions (general, carrier leakage, and I/Q Image) are obtained and concatenated to form a composite trace and the limits are defined in section 6.4.2.3 of *3GPP 38.101-1*, and section 6.4.2.3 of *3GPP 38.101-2*. The trace is not returned when there is full allocation of bandwidth, or there is clustered PUSCH or there is more than one active component carrier.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the of the resource block.|
|dx|float64\*|Returns the subcarrier spacing.|
|inBandEmission|float32[]|Returns an array of the in-band emission value as an array for each of the resource blocks. In-band emission is the interference falling into non-allocated resource blocks. This value is expressed in dB. |
|inBandEmissionMask|float32[]|Returns an array of the in-band emission limit value as an array for each of the resource blocks. The in-band emission limit for regions such as general, carrier leakage and IQ image, are evaluated according to the method defined in the 3GPP specification and concatenated to form a composite limit trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchIQGainImbalancePerSubcarrierMeanTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchIQGainImbalancePerSubcarrierMeanTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 IQGainImbalancePerSubcarrierMean[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches mean value of IQ Gain Imbalance.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the resource grid.|
|dx|float64\*|Returns the sampling duration of the analyzed signal.|
|IQGainImbalancePerSubcarrierMean|float32[]|Returns the mean value of IQ Gain Imbalance. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchIQQuadratureErrorPerSubcarrierMeanTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchIQQuadratureErrorPerSubcarrierMeanTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 IQQuadratureErrorPerSubcarrierMean[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the mean value of IQ Quadrature Error.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start point of the resource grid.|
|dx|float64\*|Returns the sampling duration of the analyzed signal.|
|IQQuadratureErrorPerSubcarrierMean|float32[]|Returns the mean value of IQ Quadrature Error. This value is expressed in degrees. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPUSCHDataConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPUSCHDataConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle PUSCHDataConstellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PUSCH Data Constellation trace. The constellation points of different slots in the measurement length is concatenated.
Use "user<*k*>" or "carrier<*l*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*l*>/user<*k*>" as the selector string to read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/user0"<br>"signal::sig1/subblock0/carrier0/user0"<br>"result::r1/subblock0/carrier0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|PUSCHDataConstellation|NIComplexSingle[]|Returns the PUSCH data constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPUSCHDMRSConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPUSCHDMRSConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle PUSCHDMRSConstellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PUSCH DMRS trace. The constellation points of different slots in the measurement length is concatenated.
Use "user<*k*>" or "carrier<*l*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*l*>/user<*k*>" as the selector string to read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/user0"<br>"signal::sig1/subblock0/carrier0/user0"<br>"result::r1/subblock0/carrier0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|PUSCHDMRSConstellation|NIComplexSingle[]|Returns the PDSCH DMRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPUSCHPTRSConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPUSCHPTRSConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle PUSCHPTRSConstellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PUSCH PTRS trace. The constellation points of different slots in the measurement length is concatenated.
Use "user<*k*>" or "carrier<*l*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*l*>/user<*k*>" as the selector string to read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/user0"<br>"signal::sig1/subblock0/carrier0/user0"<br>"result::r1/subblock0/carrier0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|PUSCHPTRSConstellation|NIComplexSingle[]|Returns the PUSCH PTRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPUSCHDemodulatedBits**
int32 \_\_stdcall RFmxNR\_ModAccFetchPUSCHDemodulatedBits (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int8 bits[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the recovered bits during EVM calculation. The bits of different slots in the measurement length are concatenated. 
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|bits|int8[]|Returns an array of the recovered bits during EVM calculation. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCHDMRSConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCHDMRSConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle PDSCHDMRSConstellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PDSCH DMRS trace. The constellation points of different slots in the measurement length is concatenated.
Use "user<*k*>" or "carrier<*l*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*l*>/user<*k*>" as the selector string to read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/user0"<br>"signal::sig1/subblock0/carrier0/user0"<br>"result::r1/subblock0/carrier0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|PDSCHDMRSConstellation|NIComplexSingle[]|Returns the PDSCH DMRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCHPTRSConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCHPTRSConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle PDSCHPTRSConstellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PDSCH PTRS trace.
Use "user<*k*>" or "carrier<*l*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*l*>/user<*k*>" as the selector string to read this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/user0"<br>"signal::sig1/subblock0/carrier0/user0"<br>"result::r1/subblock0/carrier0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|PDSCHPTRSConstellation|NIComplexSingle[]|Returns the PDSCH PTRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCHQPSKConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCHQPSKConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle QPSKConstellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PDSCH QPSK trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|QPSKConstellation|NIComplexSingle[]|Returns the QPSK constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCH16QAMConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH16QAMConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle QAM16Constellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PDSCH 16 QAM trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|QAM16Constellation|NIComplexSingle[]|Returns the 16 QAM constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCH1024QAMConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH1024QAMConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle QAM1024Constellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the PDSCH 1024 QAM constellation trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|QAM1024Constellation|NIComplexSingle[]|Returns the 1024 QAM constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCH8PSKConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH8PSKConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle PSK8Constellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PDSCH 8 PSK constellation trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|PSK8Constellation|NIComplexSingle[]|Returns the PDSCH 8 PSK constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCHDemodulatedBits**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCHDemodulatedBits (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int8 bits[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the recovered bits during EVM calculation. The bits of different slots in the measurement length are concatenated. 
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|bits|int8[]|Returns an array of the recovered bits during EVM calculation. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCH16QAMConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH16QAMConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PDSCH 16 QAM trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of 16 QAM constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of 16 QAM constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPDSCH256QAMConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH256QAMConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle QAM256Constellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PDSCH 256 QAM trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|QAM256Constellation|NIComplexSingle[]|Returns the 256 QAM constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCH256QAMConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH256QAMConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PDSCH 256 QAM trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of 256 QAM constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of 256 QAM constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPDSCH64QAMConstellationTrace**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH64QAMConstellationTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle QAM64Constellation[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches PDSCH 64 QAM trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|QAM64Constellation|NIComplexSingle[]|Returns the 64 QAM constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ModAccFetchPDSCH64QAMConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCH64QAMConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PDSCH 64 QAM trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of 64 QAM constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of 64 QAM constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPDSCHDMRSConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCHDMRSConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PDSCH DMRS trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of PDSCH DMRS constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of PDSCH DMRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPDSCHPTRSConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCHPTRSConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PDSCH PTRS trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of PDSCH PTRS constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of PDSCH PTRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPDSCHQPSKConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPDSCHQPSKConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PDSCH QPSK trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of QPSK constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of QPSK constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPUSCHDataConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPUSCHDataConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches in-phase and quadrature-phase part of PUSCH Data Constellation trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of PUSCH data constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of PUSCH data constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPUSCHDMRSConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPUSCHDMRSConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PUSCH DMRS trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of PDSCH DMRS constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of PDSCH DMRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_ModAccFetchPUSCHPTRSConstellationTraceSplit**
int32 \_\_stdcall RFmxNR\_ModAccFetchPUSCHPTRSConstellationTraceSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the in-phase and quadrature-phase part of PUSCH PTRS trace.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Returns the in-phase part of PUSCH PTRS constellation trace. |
|Q|float32[]|Returns the quadrature-phase part of PUSCH PTRS constellation trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# ACP

# **RFmxNR\_ACPFetchTotalAggregatedPower**
int32 \_\_stdcall RFmxNR\_ACPFetchTotalAggregatedPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalAggregatedPower);
## **Purpose**
Returns the sum of powers in all the subblocks.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalAggregatedPower|float64\*|Returns the total power of all the subblocks. The power in each subblock is the sum of powers of all the frequency bins over the integration bandwidth of the subblocks. This value includes the power in the inter-carrier gaps within a subblock, but it does not include the power within the subblock gaps. The carrier power is reported in dBm when you set the ACP Pwr Units attribute to dBm, and in dBm/Hz when you set the ACP Pwr Units attribute to dBm/Hz.|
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

# **RFmxNR\_ACPFetchSubblockMeasurement**
int32 \_\_stdcall RFmxNR\_ACPFetchSubblockMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* subblockPower, float64\* integrationBandwidth, float64\* frequency);
## **Purpose**
Fetches the power, integration bandwidth, and center frequency of the subblock.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|subblockPower|float64\*|Returns the sum of powers of all the frequency bins over the integration bandwidth of the subblock. This includes the power in inter-carrier gaps within a subblock. The carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
|integrationBandwidth|float64\*|Returns the integration bandwidth used in calculating the power of the subblock. Integration bandwidth is the span from left edge of the leftmost carrier to the right edge of the rightmost carrier within a subblock. This value is expressed in Hz. |
|frequency|float64\*|Returns the absolute center frequency of the subblock. This value is the center of the subblock integration bandwidth. This value is expressed in Hz. |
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

# **RFmxNR\_ACPFetchComponentCarrierMeasurement**
int32 \_\_stdcall RFmxNR\_ACPFetchComponentCarrierMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* absolutePower, float64\* relativePower);
## **Purpose**
Returns the absolute and relative powers measured in the component carriers.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64\*|Returns the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm. The carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
|relativePower|float64\*|Returns the component carrier power relative to its subblock power. This value is expressed in dB. |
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

# **RFmxNR\_ACPFetchComponentCarrierMeasurementArray**
int32 \_\_stdcall RFmxNR\_ACPFetchComponentCarrierMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 absolutePower[], float64 relativePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of the absolute and relative powers measured in the component carriers.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64[]|Returns an array of the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm. The carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
|relativePower|float64[]|Returns an array of the component carrier power relative to its subblock power. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ACPFetchOffsetMeasurement**
int32 \_\_stdcall RFmxNR\_ACPFetchOffsetMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* lowerRelativePower, float64\* upperRelativePower, float64\* lowerAbsolutePower, float64\* upperAbsolutePower);
## **Purpose**
Returns the absolute and relative power of the lower and upper offset channel. The relative power is relative to subblock power.
Use "offset<*k*>" or "subblock<*n*>" or "subblock<*n*>/offset<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, carrier number, and offset number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>"signal::sig1/result::r1/subblock0/offset0"<br>"result::r1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|lowerRelativePower|float64\*|Returns the power in lower (negative) offset channel relative to the total aggregated power. This value is expressed in dB. |
|upperRelativePower|float64\*|Returns the power in the upper (positive) offset channel relative to the total aggregated power. This value is expressed in dB. |
|lowerAbsolutePower|float64\*|Returns the lower offset channel power. The carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
|upperAbsolutePower|float64\*|Returns the upper offset channel power. The carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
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

# **RFmxNR\_ACPFetchOffsetMeasurementArray**
int32 \_\_stdcall RFmxNR\_ACPFetchOffsetMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 lowerRelativePower[], float64 upperRelativePower[], float64 lowerAbsolutePower[], float64 upperAbsolutePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of the absolute and relative power of the lower and upper offset channel.
The relative power is relative to the subblock power. The order of the offsets in the result array is UTRA (1, 2, â€¦k) and NR (1, 2, â€¦n) for Uplink, and EUTRA (1, 2, â€¦m) and NR (1, 2, â€¦n) for Downlink, where k, m, and n are the number of UTRA offsets, number of EUTRA offsets, and number of NR offsets, respectively.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|lowerRelativePower|float64[]|Returns an array of the power in lower (negative) offset channel relative to the total aggregated power. This value is expressed in dB. |
|upperRelativePower|float64[]|Returns an array of the power in the upper (positive) offset channel relative to the total aggregated power. This value is expressed in dB. |
|lowerAbsolutePower|float64[]|Returns an array of the lower offset channel power. TThe carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
|upperAbsolutePower|float64[]|Returns an array of the upper offset channel power. The carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ACPFetchSpectrum**
int32 \_\_stdcall RFmxNR\_ACPFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the spectrum used for ACP measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency of the channel. This value is expressed in Hz. |
|dx|float64\*|Returns the frequency bin spacing. This value is expressed in Hz. |
|spectrum|float32[]|Returns the array of averaged power measured at each frequency bin. The carrier power is reported in dBm when you set the [RFMXNR_ATTR_ACP_POWER_UNITS](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'RFMXNR_ATTR_ACP_POWER_UNITS.html'\)) attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ACPFetchRelativePowersTrace**
int32 \_\_stdcall RFmxNR\_ACPFetchRelativePowersTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 traceIndex, float64\* x0, float64\* dx, float32 relativePowersTrace[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the relative powers trace for ACP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|traceIndex|int32|Specifies the index of the trace to fetch. The traceIndex can range from 0 to (Number of carriers + 2\*Number of offsets).|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency of the channel. This value is expressed in Hz. |
|dx|float64\*|Returns the frequency bin spacing. This value is expressed in Hz. |
|relativePowersTrace|float32[]|Returns the trace of relative powers measured relative to total aggregated power in the channel specified by the **traceIndex** parameter. This value is expressed in dB.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_ACPFetchAbsolutePowersTrace**
int32 \_\_stdcall RFmxNR\_ACPFetchAbsolutePowersTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 traceIndex, float64\* x0, float64\* dx, float32 absolutePowersTrace[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the absolute powers trace for ACP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|traceIndex|int32|Specifies the index of the trace to fetch. The traceIndex can range from 0 to (Number of carriers + 2\*Number of offsets).|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency of the channel. This value is expressed in Hz. |
|dx|float64\*|Returns the frequency bin spacing. This value is expressed in Hz. |
|absolutePowersTrace|float32[]|Returns the trace of the measured integrated power in the channel specified by the **traceIndex** parameter. This value is expressed in dBm.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# CHP

# **RFmxNR\_CHPFetchTotalAggregatedPower**
int32 \_\_stdcall RFmxNR\_CHPFetchTotalAggregatedPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalAggregatedPower);
## **Purpose**
Returns the sum of powers in all the subblocks.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalAggregatedPower|float64\*|Returns the total power of all the subblocks. The power in each subblock is the sum of powers of all the frequency bins over the integration bandwidth of the subblocks. This value includes the power in the inter-carrier gaps within a subblock, but it does not include the power within the subblock gaps. This value is expressed in dBm. |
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

# **RFmxNR\_CHPFetchSubblockPower**
int32 \_\_stdcall RFmxNR\_CHPFetchSubblockPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* subblockPower);
## **Purpose**
Returns the power of subblock.
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|subblockPower|float64\*|Returns the sum of powers of all the frequency bins over the integration bandwidth of the subblock. This includes the power in inter-carrier gaps within a subblock. This value is expressed in dBm. |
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

# **RFmxNR\_CHPFetchComponentCarrierMeasurement**
int32 \_\_stdcall RFmxNR\_CHPFetchComponentCarrierMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* absolutePower, float64\* relativePower);
## **Purpose**
Returns the absolute and relative powers measured in the component carriers.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64\*|Returns the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm. |
|relativePower|float64\*|Returns the component carrier power relative to its subblock power. This value is expressed in dB. |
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

# **RFmxNR\_CHPFetchComponentCarrierMeasurementArray**
int32 \_\_stdcall RFmxNR\_CHPFetchComponentCarrierMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 absolutePower[], float64 relativePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of the absolute and relative powers measured in the component carriers.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64[]|Returns an array of the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm. |
|relativePower|float64[]|Returns an array of the component carrier power relative to its subblock power. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_CHPFetchSpectrum**
int32 \_\_stdcall RFmxNR\_CHPFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the spectrum used for CHP measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency of the channel. This value is expressed in Hz. |
|dx|float64\*|Returns the frequency bin spacing. This value is expressed in Hz. |
|spectrum|float32[]|Returns the array of averaged power measured at each frequency bin. This value is expressed in dBm. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_OBWFetchMeasurement**
int32 \_\_stdcall RFmxNR\_OBWFetchMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* occupiedBandwidth, float64\* absolutePower, float64\* startFrequency, float64\* stopFrequency);
## **Purpose**
Returns the occupied bandwidth, absolute power, start frequency, and stop frequency of a component carrier or subblock.
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|occupiedBandwidth|float64\*|Returns the bandwidthÂ that occupies the specified percentage of the total power of the signal. This value is expressed in Hz. The occupied bandwidth is calculated using the following equation:<br>*Occupied bandwidth* = *Stop frequency* - *Start frequency*|
|absolutePower|float64\*|Returns the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm. |
|startFrequency|float64\*|Returns the start frequency of the occupied bandwidth of carrier/subblock. This value is expressed in Hz. |
|stopFrequency|float64\*|Returns the stop frequency of the occupied bandwidth of carrier/subblock. This value is expressed in Hz. |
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

# **RFmxNR\_OBWFetchSpectrum**
int32 \_\_stdcall RFmxNR\_OBWFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the spectrum used for OBW measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency of the channel. This value is expressed in Hz. |
|dx|float64\*|Returns the frequency bin spacing. This value is expressed in Hz. |
|spectrum|float32[]|Returns the array of averaged power measured at each frequency bin. This value is expressed in dBm. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_SEMFetchTotalAggregatedPower**
int32 \_\_stdcall RFmxNR\_SEMFetchTotalAggregatedPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalAggregatedPower);
## **Purpose**
Returns the sum of powers in all the subblocks.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalAggregatedPower|float64\*|Returns the total power of all the subblocks. The power in each subblock is the sum of powers of all the frequency bins over the integration bandwidth of the subblocks. This value includes the power in the inter-carrier gaps within a subblock, but it does not include the power within the subblock gaps. This value is expressed in dBm. |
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

# **RFmxNR\_SEMFetchMeasurementStatus**
int32 \_\_stdcall RFmxNR\_SEMFetchMeasurementStatus (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* measurementStatus);
## **Purpose**
Returns the overall measurement status based on the standard mask type that you configure.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32\*|Returns the measurement status indicating whether the power before and after the burst is within the standard defined limit. |

|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0) |Indicates that the measurement has failed.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1) |Indicates that the measurement has passed.|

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

# **RFmxNR\_SEMFetchSubblockMeasurement**
int32 \_\_stdcall RFmxNR\_SEMFetchSubblockMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* subblockPower, float64\* integrationBandwidth, float64\* frequency);
## **Purpose**
Fetches the power, integration bandwidth, and center frequency of the subblock.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|subblockPower|float64\*|Returns the sum of powers of all the frequency bins over the integration bandwidth of the subblock. This includes the power in inter-carrier gaps within a subblock. This value is expressed in dBm. |
|integrationBandwidth|float64\*|Returns the integration bandwidth used in calculating the power of the subblock. Integration bandwidth is the span from left edge of the leftmost carrier to the right edge of the rightmost carrier within a subblock. This value is expressed in Hz. |
|frequency|float64\*|Returns the absolute center frequency of the subblock. This value is the center of the subblock integration bandwidth. This value is expressed in Hz. |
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

# **RFmxNR\_SEMFetchComponentCarrierMeasurement**
int32 \_\_stdcall RFmxNR\_SEMFetchComponentCarrierMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* absolutePower, float64\* peakAbsolutePower, float64\* peakFrequency, float64\* relativePower);
## **Purpose**
Returns the absolute and relative powers measured in the component carriers.
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64\*|Returns the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm. |
|peakAbsolutePower|float64\*|Returns the peak power in the component carrier. This value is expressed in dBm. |
|peakFrequency|float64\*|Returns the frequency at which peak power occurs in the component carrier. This value is expressed in Hz. |
|relativePower|float64\*|Returns the component carrier power relative to its subblock power. This value is expressed in dB. |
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

# **RFmxNR\_SEMFetchLowerOffsetMargin**
int32 \_\_stdcall RFmxNR\_SEMFetchLowerOffsetMargin (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* measurementStatus, float64\* margin, float64\* marginFrequency, float64\* marginAbsolutePower, float64\* marginRelativePower);
## **Purpose**
Returns the measurement status, margin, frequency at margin, absolute, and relative powers at the margin for lower offset segments. The relative power is relative to the total aggregated power. 
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, carrier number, and offset number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>"signal::sig1/result::r1/subblock0/offset0"<br>"result::r1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32\*|Returns the measurement status indicating whether the power before and after the burst is within the standard defined limit. |

|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0) |Indicates that the measurement has failed.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1) |Indicates that the measurement has passed.|

| :- | :- | :- |
|margin|float64\*|Returns the margin from the absolute limit mask for lower (negative) offset. Margin is defined as the minimum difference between the spectrum and the limit mask. This value is expressed in dB. |
|marginFrequency|float64\*|Returns the frequency at which the margin occurs in the lower offset. This value is expressed in Hz. |
|marginAbsolutePower|float64\*|Returns the power at which the margin occurs in the lower offset segment. This value is expressed in dBm. |
|marginRelativePower|float64\*|Returns the power at which the margin occurs in the lower offset segment. This value is expressed in dB. |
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

# **RFmxNR\_SEMFetchLowerOffsetPower**
int32 \_\_stdcall RFmxNR\_SEMFetchLowerOffsetPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalAbsolutePower, float64\* totalRelativePower, float64\* peakAbsolutePower, float64\* peakFrequency, float64\* peakRelativePower);
## **Purpose**
Returns the total absolute and relative powers, peak, absolute, and relative powers, and the frequency at the peak absolute power of the lower offset segment. The relative power is relative to the total aggregated power.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, carrier number, and offset number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>"signal::sig1/result::r1/subblock0/offset0"<br>"result::r1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64\*|Returns the lower (negative) offset segment power. This value is expressed in dBm. |
|totalRelativePower|float64\*|Returns the power in the lower offset segment relative to total aggregated power. This value is expressed in dB. |
|peakAbsolutePower|float64\*|Returns the peak power in the lower offset segment. This value is expressed in dBm. |
|peakFrequency|float64\*|Returns the frequency at which the peak power occurs in the lower offset segment. This value is expressed in Hz. |
|peakRelativePower|float64\*|Returns the peak power in the lower offset segment relative to total aggregated power. This value is expressed in dB. |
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

# **RFmxNR\_SEMFetchUpperOffsetMargin**
int32 \_\_stdcall RFmxNR\_SEMFetchUpperOffsetMargin (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* measurementStatus, float64\* margin, float64\* marginFrequency, float64\* marginAbsolutePower, float64\* marginRelativePower);
## **Purpose**
Returns the measurement status, margin, frequency at margin, absolute, and relative powers at the margin for upper offset segments. The relative power is relative to the total aggregated power. 
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, carrier number, and offset number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>"signal::sig1/result::r1/subblock0/offset0"<br>"result::r1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32\*|Returns the measurement status indicating whether the power before and after the burst is within the standard defined limit. |

|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0) |Indicates that the measurement has failed.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1) |Indicates that the measurement has passed.|

| :- | :- | :- |
|margin|float64\*|Returns the margin from the absolute limit mask for upper (positive) offset. Margin is defined as the minimum difference between the spectrum and the limit mask. This value is expressed in dB. |
|marginFrequency|float64\*|Returns the frequency at which the margin occurs in the upper offset. This value is expressed in Hz. |
|marginAbsolutePower|float64\*|Returns the power at which the margin occurs in the upper offset segment. This value is expressed in dBm. |
|marginRelativePower|float64\*|Returns the power at which the margin occurs in the upper offset segment. This value is expressed in dB. |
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

# **RFmxNR\_SEMFetchUpperOffsetPower**
int32 \_\_stdcall RFmxNR\_SEMFetchUpperOffsetPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalAbsolutePower, float64\* totalRelativePower, float64\* peakAbsolutePower, float64\* peakFrequency, float64\* peakRelativePower);
## **Purpose**
Returns the total absolute and relative powers, peak, absolute, and relative powers, and the frequency at the peak absolute power of the upper offset segment. The relative power is relative to the total aggregated power.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, carrier number, and offset number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>"signal::sig1/result::r1/subblock0/offset0"<br>"result::r1/subblock0/offset0"<br>You can use the [RFmxNR_BuildOffsetString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildOffsetString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64\*|Returns the upper (positive) offset segment power. This value is expressed in dBm. |
|totalRelativePower|float64\*|Returns the power in the upper offset segment relative to total aggregated power. This value is expressed in dB. |
|peakAbsolutePower|float64\*|Returns the peak power in the upper offset segment. This value is expressed in dBm. |
|peakFrequency|float64\*|Returns the frequency at which the peak power occurs in the upper offset segment. This value is expressed in Hz. |
|peakRelativePower|float64\*|Returns the peak power in the upper offset segment relative to total aggregated power. This value is expressed in dB. |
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

# **RFmxNR\_SEMFetchComponentCarrierMeasurementArray**
int32 \_\_stdcall RFmxNR\_SEMFetchComponentCarrierMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 absolutePower[], float64 peakAbsolutePower[], float64 peakFrequency[], float64 relativePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of the absolute and relative powers measured in the component carriers.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64[]|Returns an array of the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm. |
|peakAbsolutePower|float64[]|Returns an array of the peak power in the component carrier. This value is expressed in dBm. |
|peakFrequency|float64[]|Returns an array of the frequency at which peak power occurs in the component carrier. This value is expressed in Hz. |
|relativePower|float64[]|Returns an array of the component carrier power relative to its subblock power. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_SEMFetchLowerOffsetMarginArray**
int32 \_\_stdcall RFmxNR\_SEMFetchLowerOffsetMarginArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 measurementStatus[], float64 margin[], float64 marginFrequency[], float64 marginAbsolutePower[], float64 marginRelativePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of measurement status, margin, frequency at margin, absolute, and relative power at margin for lower offset segments. The relative power is relative to the total aggregated power.
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32[]|Returns an array of the measurement status indicating whether the power before and after the burst is within the standard defined limit. |

|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0) |Indicates that the measurement has failed.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1) |Indicates that the measurement has passed.|

| :- | :- | :- |
|margin|float64[]|Returns an array of the margin from the absolute limit mask for lower (negative) offset. Margin is defined as the minimum difference between the spectrum and the limit mask. This value is expressed in dB. |
|marginFrequency|float64[]|Returns an array of the frequency at which the margin occurs in the lower offset. This value is expressed in Hz. |
|marginAbsolutePower|float64[]|Returns an array of the power at which the margin occurs in the lower offset segment. This value is expressed in dBm. |
|marginRelativePower|float64[]|Returns an array of the power at which the margin occurs in the lower offset segment. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_SEMFetchLowerOffsetPowerArray**
int32 \_\_stdcall RFmxNR\_SEMFetchLowerOffsetPowerArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 totalAbsolutePower[], float64 totalRelativePower[], float64 peakAbsolutePower[], float64 peakFrequency[], float64 peakRelativePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of total absolute and relative powers, peak, absolute, and relative powers, and frequencies at peak absolute powers of lower offset segments. The relative power is relative to total aggregated power. 
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64[]|Returns an array of the lower (negative) segment power. This value is expressed in dBm. |
|totalRelativePower|float64[]|Returns an array of the power in the lower offset segment relative to total aggregated power. This value is expressed in dB. |
|peakAbsolutePower|float64[]|Returns an array of the peak power in the lower offset segment. This value is expressed in dBm. |
|peakFrequency|float64[]|Returns an array of the frequency at which the peak power occurs in the lower offset segment. This value is expressed in Hz. |
|peakRelativePower|float64[]|Returns an array of the peak power in the lower offset segment relative to total aggregated power. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_SEMFetchUpperOffsetMarginArray**
int32 \_\_stdcall RFmxNR\_SEMFetchUpperOffsetMarginArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 measurementStatus[], float64 margin[], float64 marginFrequency[], float64 marginAbsolutePower[], float64 marginRelativePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of measurement status, margin, frequency at margin, absolute, and relative power at margin for upper offset segments. The relative power is relative to the total aggregated power.
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32[]|Returns an array of the measurement status indicating whether the power before and after the burst is within the standard defined limit. |

|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0) |Indicates that the measurement has failed.|
| :- | :- |
|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1) |Indicates that the measurement has passed.|

| :- | :- | :- |
|margin|float64[]|Returns an array of the margin from the absolute limit mask for upper (positive) offset. Margin is defined as the minimum difference between the spectrum and the limit mask. This value is expressed in dB. |
|marginFrequency|float64[]|Returns an array of the frequency at which the margin occurs in the upper offset. This value is expressed in Hz. |
|marginAbsolutePower|float64[]|Returns an array of the power at which the margin occurs in the upper offset segment. This value is expressed in dBm. |
|marginRelativePower|float64[]|Returns an array of the power at which the margin occurs in the upper (positive) offset segment. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_SEMFetchUpperOffsetPowerArray**
int32 \_\_stdcall RFmxNR\_SEMFetchUpperOffsetPowerArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 totalAbsolutePower[], float64 totalRelativePower[], float64 peakAbsolutePower[], float64 peakFrequency[], float64 peakRelativePower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Returns an array of total absolute and relative powers, peak, absolute, and relative powers, and frequencies at peak absolute powers of upper offset segments. The relative power is relative to total aggregated power. 
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64[]|Returns an array of the upper segment power. This value is expressed in dBm. |
|totalRelativePower|float64[]|Returns an array of the power in the upper offset segment relative to total aggregated power. This value is expressed in dB. |
|peakAbsolutePower|float64[]|Returns an array of the peak power in the upper offset segment. This value is expressed in dBm. |
|peakFrequency|float64[]|Returns an array of the frequency at which the peak power occurs in the upper offset segment. This value is expressed in Hz. |
|peakRelativePower|float64[]|Returns an array of the peak power in the upper offset segment relative to total aggregated power. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_SEMFetchSpectrum**
int32 \_\_stdcall RFmxNR\_SEMFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], float32 compositeMask[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the spectrum used for SEM measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency of the channel. This value is expressed in Hz. |
|dx|float64\*|Returns the frequency bin spacing. This value is expressed in Hz. |
|spectrum|float32[]|Returns the array of averaged power measured at each frequency bin. This value is expressed in dBm. |
|compositeMask|float32[]|Returns the array of composite mask used for the channel. This value is expressed in dBm. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# TXP

# **RFmxNR\_TXPFetchMeasurement**
int32 \_\_stdcall RFmxNR\_TXPFetchMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* averagePowerMean, float64\* peakPowerMaximum); 
## **Purpose**
Fetches the average power and peak power of the the signal over which power measurments are performed. 
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|averagePowerMean|float64\*|Returns the average power of the the signal over which power measurments are performed. This value is expressed in dBm.|
|peakPowerMaximum|float64\*|Returns the peak power of the the signal over which power measurments are performed. This value is expressed in dBm.|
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

# **RFmxNR\_TXPFetchPowerTrace**
int32 \_\_stdcall RFmxNR\_TXPFetchPowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 power[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches power versus time trace. 
Use "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|power|float32[]|Returns power versus time trace. This value is expressed in dBm. |
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# Pvt

# **RFmxNR\_PVTFetchMeasurement**
int32 \_\_stdcall RFmxNR\_PVTFetchMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* measurementStatus, float64\* absoluteOFFPowerBefore, float64\* absoluteOFFPowerAfter, float64\* absoluteONPower, float64\* burstWidth);
## **Purpose**
Fetches PVT ON and OFF powers along with measurement status and burst width.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32\*|Returns the measurement status indicating whether the off power before and after is within the standard defined limit. |

|RFMXNR\_VAL\_PVT\_MEASUREMENT\_STATUS\_FAIL (0) |Indicates that the measurement has failed.|
| :- | :- |
|RFMXNR\_VAL\_PVT\_MEASUREMENT\_STATUS\_PASS (1) |Indicates that the measurement has passed.|

| :- | :- | :- |
|absoluteOFFPowerBefore|float64\*|Returns the OFF power in the segment before the captured burst. The segment is defined as one slot prior to a short transient segment and the burst. This value is expressed in dBm. |
|absoluteOFFPowerAfter|float64\*|Returns the OFF power in the segment after the captured burst. The segment is defined as one slot after the burst and a short transient segment. This value is expressed in dBm. |
|absoluteONPower|float64\*|Returns the power of the subframes within the captured burst. This value is expressed in dBm. |
|burstWidth|float64\*|Returns the width of the captured burst. This value is expressed in seconds. |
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

# **RFmxNR\_PVTFetchMeasurementArray**
int32 \_\_stdcall RFmxNR\_PVTFetchMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 measurementStatus[], float64 absoluteOFFPowerBefore[], float64 absoluteOFFPowerAfter[], float64 absoluteONPower[], float64 burstWidth[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches an array of PVT ON and OFF powers along with measurement status and burst width.
Use "subblock<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32[]|Returns the measurement status indicating whether the off power before and after is within the standard defined limit. |

|RFMXNR\_VAL\_PVT\_MEASUREMENT\_STATUS\_FAIL (0) |Indicates that the measurement has failed.|
| :- | :- |
|RFMXNR\_VAL\_PVT\_MEASUREMENT\_STATUS\_PASS (1) |Indicates that the measurement has passed.|

| :- | :- | :- |
|absoluteOFFPowerBefore|float64[]|Returns the OFF power in the segment before the captured burst. The segment is defined as one slot prior to a short transient segment and the burst. This value is expressed in dBm. |
|absoluteOFFPowerAfter|float64[]|Returns the OFF power in the segment after the captured burst. The segment is defined as one slot after the burst and a short transient segment. This value is expressed in dBm. |
|absoluteONPower|float64[]|Returns the power of the subframes within the captured burst. This value is expressed in dBm. |
|burstWidth|float64[]|Returns the width of the captured burst. This value is expressed in seconds. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_PVTFetchSignalPowerTrace**
int32 \_\_stdcall RFmxNR\_PVTFetchSignalPowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 signalPower[], float32 absoluteLimit[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches an instantanous signal power trace along with the absolute limit for each segment in the trace. For uplink, the power unit of the returned traces is dBm, while for downlink, the power unit of the returned traces is dBm/MHz.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read this result.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns start time of the signal. This value is expressed in seconds.|
|dx|float64\*|Returns the time bin spacing. This value is expressed in seconds.|
|signalPower|float32[]|Returns the instantaneous signal power trace. This value is expressed in dBm.|
|absoluteLimit|float32[]|Returns an array of the absolute limit for each segment in the trace. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# **RFmxNR\_PVTFetchWindowedSignalPowerTrace**
int32 \_\_stdcall RFmxNR\_PVTFetchWindowedSignalPowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 windowedSignalPower[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the 70/N us windowed power trace in dBm/MHz for Downlink, while an empty trace is returned for Uplink.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to read this result.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns start time of the signal. This value is expressed in seconds.|
|dx|float64\*|Returns the time bin spacing. This value is expressed in seconds.|
|windowedSignalPower|float32[]|Returns the 70/N us windowed power trace in dBm/MHz for Downlink, while an empty trace is returned for Uplink.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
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

# Build String

# **RFmxNR\_BuildSignalString**
int32 \_\_stdcall RFmxNR\_BuildSignalString (char signalName[], char resultName[], int32 selectorStringLength, char selectorString[]);
## **Purpose**
Creates selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|signalName|char[]|Specifies the signal name for building the selector string. This input accepts the signal name with or without the "signal::" prefix. <br>Example:<br>"signal::sig1"<br>"sig1"|
|resultName|char[]|Specifies the name to be associated with measurement results. Provide a unique name, such as "r1" to enable fetching of multiple measurement results and traces. This input accepts the result name with or without the "result::" prefix. <br>Example:<br>"result::r1"<br>"r1"|
|selectorStringLength|int32|Specifies the length of the selector string. Set this parameter to 0 to get the minimum buffer size required to build the selector string.|
|selectorString|char[]|Returns the selector string. |
## **Return Value**

|Name|Type|Description|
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

# **RFmxNR\_BuildCarrierString**
int32 \_\_stdcall RFmxNR\_BuildCarrierString (char selectorString[], int32 carrierNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the carrier string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|carrierNumber|int32|Specifies the carrier number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildBandwidthPartString**
int32 \_\_stdcall RFmxNR\_BuildBandwidthPartString (char selectorString[], int32 bandwidthPartNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the bandwidth part string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|bandwidthPartNumber|int32|Specifies the bandwidth part number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildUserString**
int32 \_\_stdcall RFmxNR\_BuildUserString (char selectorString[], int32 userNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the user number string. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and bandwidth part number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0"<br>"signal::sig1/subblock0/carrier0/bwp0"<br>"result::r1/subblock0/carrier0/bwp0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp0"<br>You can use the [RFmxNR_BuildBandwidthPartString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildBandwidthPartString.html'\)) function to build the selector string.|
|userNumber|int32|Specifies the user number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPUSCHString**
int32 \_\_stdcall RFmxNR\_BuildPUSCHString (char selectorString[], int32 PUSCHNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the PUSCH string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0"<br>"result::r1/subblock0/carrier0/bwp0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|PUSCHNumber|int32|Specifies the PUSCH number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPUSCHClusterString**
int32 \_\_stdcall RFmxNR\_BuildPUSCHClusterString (char selectorString[], int32 PUSCHClusterNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a PUSCH Cluster string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, user number, and pusch number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0/pusch0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0/pusch0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0/pusch0"<br>"result::r1/subblock0/carrier0/bwp0/user0/pusch0"<br>You can use the [RFmxNR_BuildPUSCHString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildPUSCHString.html'\)) function to build the selector string.|
|PUSCHClusterNumber|int32|Specifies the PUSCH cluster number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPDSCHString**
int32 \_\_stdcall RFmxNR\_BuildPDSCHString (char selectorString[], int32 PDSCHNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the PDSCH string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0"<br>"result::r1/subblock0/carrier0/bwp0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|PDSCHNumber|int32|Specifies the PDSCH number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPDSCHClusterString**
int32 \_\_stdcall RFmxNR\_BuildPDSCHClusterString (char selectorString[], int32 PDSCHClusterNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a PDSCH Cluster string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, user number, and pdsch number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0/pdsch0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0/pdsch0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0/pdsch0"<br>"result::r1/subblock0/carrier0/bwp0/user0/pdsch0"<br>You can use the [RFmxNR_BuildPDSCHString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildPDSCHString.html'\)) function to build the selector string.|
|PDSCHClusterNumber|int32|Specifies the PDSCH cluster number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

