# ACP Configuration Functions
  - [**RFmxSpecAn\_ACPCfgCarrierAndOffsets**](#RFmxSpecAn_ACPCfgCarrierAndOffsets)
  - [**RFmxSpecAn\_ACPCfgNumberOfCarriers**](#RFmxSpecAn_ACPCfgNumberOfCarriers)
  - [**RFmxSpecAn\_ACPCfgCarrierMode**](#RFmxSpecAn_ACPCfgCarrierMode)
  - [**RFmxSpecAn\_ACPCfgCarrierFrequency**](#RFmxSpecAn_ACPCfgCarrierFrequency)
  - [**RFmxSpecAn\_ACPCfgCarrierIntegrationBandwidth**](#RFmxSpecAn_ACPCfgCarrierIntegrationBandwidth)
  - [**RFmxSpecAn\_ACPCfgCarrierRRCFilter**](#RFmxSpecAn_ACPCfgCarrierRRCFilter)
  - [**RFmxSpecAn\_ACPCfgNumberOfOffsets**](#RFmxSpecAn_ACPCfgNumberOfOffsets)
  - [**RFmxSpecAn\_ACPCfgOffset**](#RFmxSpecAn_ACPCfgOffset)
  - [**RFmxSpecAn\_ACPCfgOffsetIntegrationBandwidth**](#RFmxSpecAn_ACPCfgOffsetIntegrationBandwidth)
  - [**RFmxSpecAn\_ACPCfgOffsetPowerReference**](#RFmxSpecAn_ACPCfgOffsetPowerReference)
  - [**RFmxSpecAn\_ACPCfgOffsetRelativeAttenuation**](#RFmxSpecAn_ACPCfgOffsetRelativeAttenuation)
  - [**RFmxSpecAn\_ACPCfgOffsetRRCFilter**](#RFmxSpecAn_ACPCfgOffsetRRCFilter)
  - [**RFmxSpecAn\_ACPCfgPowerUnits**](#RFmxSpecAn_ACPCfgPowerUnits)
  - [**RFmxSpecAn\_ACPCfgMeasurementMethod**](#RFmxSpecAn_ACPCfgMeasurementMethod)
  - [**RFmxSpecAn\_ACPCfgNoiseCompensationEnabled**](#RFmxSpecAn_ACPCfgNoiseCompensationEnabled)
  - [**RFmxSpecAn\_ACPValidateNoiseCalibrationData**](#RFmxSpecAn_ACPValidateNoiseCalibrationData)
  - [**RFmxSpecAn\_ACPCfgRBWFilter**](#RFmxSpecAn_ACPCfgRBWFilter)
  - [**RFmxSpecAn\_ACPCfgSweepTime**](#RFmxSpecAn_ACPCfgSweepTime)
  - [**RFmxSpecAn\_ACPCfgAveraging**](#RFmxSpecAn_ACPCfgAveraging)
  - [**RFmxSpecAn\_ACPCfgFFT**](#RFmxSpecAn_ACPCfgFFT)
  - [**RFmxSpecAn\_ACPCfgOffsetFrequencyDefinition**](#RFmxSpecAn_ACPCfgOffsetFrequencyDefinition)
  - [**Array Apis**](#acp-array-apis)
    - [**RFmxSpecAn\_ACPCfgOffsetArray**](#RFmxSpecAn_ACPCfgOffsetArray)
    - [**RFmxSpecAn\_ACPCfgOffsetPowerReferenceArray**](#RFmxSpecAn_ACPCfgOffsetPowerReferenceArray)
    - [**RFmxSpecAn\_ACPCfgOffsetRelativeAttenuationArray**](#RFmxSpecAn_ACPCfgOffsetRelativeAttenuationArray)
    - [**RFmxSpecAn\_ACPCfgOffsetRRCFilterArray**](#RFmxSpecAn_ACPCfgOffsetRRCFilterArray)
# **RFmxSpecAn\_ACPCfgCarrierAndOffsets**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgCarrierAndOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 integrationBandwidth, int32 numberOfOffsets, float64 channelSpacing); 
## **Purpose**
Configures a carrier channel with offset channels on both sides of the carrier as specified by the number of offsets. The offset channels are separated by +/- n\*channel spacing from the center of the carrier. Power is measured over the integration bandwidth for each channel.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|integrationBandwidth|float64|Specifies the frequency range, in Hz, over which the measurement integrates the carrier power.|
|numberOfOffsets|int32|Specifies the number of offset channels. |
|channelSpacing|float64|Specifies the spacing between offset channels. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgNumberOfCarriers**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgNumberOfCarriers (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfCarriers); 
## **Purpose**
Configures the number of carriers for the adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|numberOfCarriers|int32|Specifies the number of carriers. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgCarrierMode**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgCarrierMode (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 carrierMode); 
## **Purpose**
Configures whether to consider the carrier power as part of total carrier power measurement.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|carrierMode|int32|Specifies whether to consider the carrier power as part of total carrier power measurement. |

|RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_PASSIVE (0)|The carrier power is not considered as part of total carrier power. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_ACTIVE (1)|The carrier power is considered as part of total carrier power. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgCarrierFrequency**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgCarrierFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 carrierFrequency); 
## **Purpose**
Configures the center frequency of the carrier, relative to the RF center frequency.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|carrierFrequency|float64|Specifies the center frequency, in Hz, of the carrier, relative to the RF center frequency). |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgCarrierIntegrationBandwidth**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgCarrierIntegrationBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 integrationBandwidth); 
## **Purpose**
Configures the frequency range, in Hz, over which the measurement integrates the carrier power.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|integrationBandwidth|float64|Specifies the frequency range, in Hz, over which the measurement integrates the carrier power.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgCarrierRRCFilter**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgCarrierRRCFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RRCFilterEnabled, float64 RRCAlpha); 
## **Purpose**
Configures the root-raised-cosine (RRC) filter to apply on the carrier channel before measuring the carrier channel power.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|RRCFilterEnabled|int32|Specifies whether to apply the root-raised-cosine (RRC) filter on the acquired carrier channel before measuring the carrier channel power. |

|RFMXSPECAN\_VAL\_ACP\_RRC\_FILTER\_ENABLED\_FALSE (0)|The channel power of the acquired carrier channel is measured directly. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RRC\_FILTER\_ENABLED\_TRUE (1)|The RRC filter is applied on the acquired carrier channel before measuring the carrier channel power. |

||||
| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgNumberOfOffsets**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgNumberOfOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfOffsets); 
## **Purpose**
Configures the number of offsets for the adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|numberOfOffsets|int32|Specifies the number of offset channels. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffset**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffset (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetFrequency, int32 offsetSideband, int32 offsetEnabled); 
## **Purpose**
Configures an offset channel on one or both sides of the carrier with center-to-center spacing as specified by the offset frequency and offset frequency definition. In case of multiple carriers, offset frequency is relative to the closest carrier.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|offsetFrequency|float64|Specifies the center or edge frequency, in Hz, of the offset channel, relative to the center frequency of the closest carrier as determined by the RFMXSPECAN_ATTR_ACP_OFFSET_FREQUENCY_DEFINITION) attribute. The sign of offset frequency is ignored and the **offsetSideband** parameter determines whether the upper, lower, or both offsets are measured.|
|offsetSideband|int32|Specifies whether the offset segment is present on one side, or on both sides of the carriers. |

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment, which is an offset segment with negative offset frequency, relative to the lowest center frequency of the carrier. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures an upper offset segment, which is an offset segment with positive offset frequency, relative to the highest center frequency of the carrier. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_SIDEBAND\_BOTH (2)|Specifies that both negative and positive offset segments are configured. |

||||
| :- | :- | :- |
|offsetEnabled|int32|Specifies whether to enable the offset channel for ACP measurement. |

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_ENABLED\_FALSE (0)|Disables the offset channel for ACP measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_ENABLED\_TRUE (1)|Enables the offset channel for ACP measurement. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetIntegrationBandwidth**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetIntegrationBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 integrationBandwidth); 
## **Purpose**
Configures the frequency range, in Hz, over which the measurement integrates the offset channel power.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|integrationBandwidth|float64|Specifies the frequency range, in Hz, over which the measurement integrates the carrier power.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetPowerReference**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetPowerReference (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 offsetReferenceCarrier, int32 offsetReferenceSpecific); 
## **Purpose**
Configures the power reference to use for measuring the relative power of the offset channel.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|offsetReferenceCarrier|int32|Specifies the carrier to be used as power reference to measure offset channel relative power. The offset channel power is measured only if you set the RFMXSPECAN_ATTR_ACP_CARRIER_MODE) attribute of the reference carrier to RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_ACTIVE. |

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_CLOSEST (0)|The measurement uses the power measured in the carrier closest to the offset channel center frequency, as the power reference. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_HIGHEST (1)|The measurement uses the highest power measured among all the active carriers as the power reference. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_COMPOSITE (2)|The measurement uses the sum of powers measured in all the active carriers as the power reference. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_SPECIFIC (3)|The measurement uses the power measured in the carrier that has an index specified by the RFMXSPECAN_ATTR_ACP_OFFSET_POWER_REFERENCE_SPECIFIC) attribute, as the power reference. |

||||
| :- | :- | :- |
|offsetReferenceSpecific|int32|Specifies the index of the carrier to be used as the reference carrier. The power measured in this carrier is used as the power reference for measuring the offset channel relative power, when you set the **offsetReferenceCarrier** parameter to RFMXSPECAN\_VAL\_ACP\_OFFSET\_REFERENCE\_CARRIER\_SPECIFIC.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetRelativeAttenuation**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetRelativeAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeAttenuation); 
## **Purpose**
Configures the attenuation, in dB, relative to the external attenuation.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|relativeAttenuation|float64|Specifies the attenuation, in dB, relative to the external attenuation. Use this parameter to compensate for variations in external attenuation when the offset channels are spread wide in frequency. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetRRCFilter**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetRRCFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RRCFilterEnabled, float64 RRCAlpha); 
## **Purpose**
Configures the root raised cosine (RRC) channel filter to be applied on the offset channel before measuring channel power.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|RRCFilterEnabled|int32|Specifies whether to apply the root-raised-cosine (RRC) filter on the acquired carrier channel before measuring the carrier channel power. |

|RFMXSPECAN\_VAL\_ACP\_RRC\_FILTER\_ENABLED\_FALSE (0)|The channel power of the acquired carrier channel is measured directly. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RRC\_FILTER\_ENABLED\_TRUE (1)|The RRC filter is applied on the acquired carrier channel before measuring the carrier channel power. |

||||
| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgPowerUnits**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 powerUnits); 
## **Purpose**
Configures the units for the absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|powerUnits|int32|Specifies the units for the absolute power. |

|RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgMeasurementMethod**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgMeasurementMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMethod); 
## **Purpose**
Configures the method for performing the adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|measurementMethod|int32|Specifies the method for performing the ACP measurement. |

|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL (0) |The ACP measurement acquires the spectrum using the same signal analyzer setting across frequency bands. Use this method when measurement speed is desirable over higher dynamic range.|
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1) |The ACP measurement acquires the spectrum using the hardware-specific optimizations for different frequency bands. Use this method to get the best dynamic range.<br>**supportedDevices:** PXIe-5665, PXIe-5668.|
|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT (2) |<p>The ACP measurement acquires I/Q samples for a duration specified by the RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL attribute. These samples are divided into smaller chunks. The size of each chunk is defined by the RFMXSPECAN\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute. The overlap between the chunks is defined by the RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP\_MODE attribute. FFT is computed on each of these chunks. The resultant FFTs are averaged to get the spectrum and is used to compute ACP. If the total acquired samples is not an integer multiple of the FFT size, the remaining samples at the end of acquisition are not used for the measurement. Sequential FFT method should be used for the following scenarios. </p><p>1. While performing fast ACP measurements by utilizing smaller FFT sizes. However, accuracy of the results may be reduced.</p><p>2. When measuring signals with time-varying spectral characteristics, sequential FFT with overlap mode set to Automatic should be used.</p><p>The following attributes have limited support when you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT. </p><p> The RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute will only support RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_TRUE value.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_TYPE attribute will only support RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED value.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_AUTO attribute will only support RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE value.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_FFT\_WINDOW attribute will only support RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_NONE value.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_COUNT attribute will only support a value of 1.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED attribute will only support RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE value.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS attribute will only support a value of 1.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_AMPLITUDE\_CORRECTION\_TYPE attribute will only support a value of RFMXSPECAN\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.</p><p>&emsp;&emsp; The RFMXSPECAN\_ATTR\_ACP\_OFFSET\_RELATIVE\_ATTENUATION attribute will only support a value of 0.</p><p></p>|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgNoiseCompensationEnabled**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgNoiseCompensationEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseCompensationEnabled); 
## **Purpose**
Configures compensation of the channel powers for the inherent noise floor of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|noiseCompensationEnabled|int32|Specifies whether to enable compensation of the channel powers for the inherent noise floor of the signal analyzer. |

|RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables compensation of the channel powers for the noise floor of the signal analyzer. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|<p>Enables compensation of the channel powers for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the ACP measurement and cached for future use. If signal analyzer or measurement parameters change, noise floors are measured again. </p><p>**Supported Devices:** PXIe-5663/5665/5668, PXIe-5830/5831/5832</p>|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxSpecAn\_ACPValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
## **Purpose**
Indicates whether calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|*Output*|||
|Name|Type|Description|
|noiseCalibrationDataValid|int32\*|Returns whether the calibration data is valid.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the ACP) topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_FALSE. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_ACP_RBW_FILTER_BANDWIDTH) attribute. Refer to the ACP) topic for more information about RBW. |

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the spectrum is averaged. |

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum) topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures window and FFT to obtain a spectrum for the adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum) topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

||||
| :- | :- | :- |
|FFTPadding|float64|Specifies the factor by which the time-domain waveform is zero-padded before FFT. The FFT size is given by the following formula: waveform size \* padding. This parameter is used only when the acquisition span is less than the device instantaneous bandwidth of the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetFrequencyDefinition**
int32 \_\_stdcall ACPCfgOffsetFrequencyDefinition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 offsetFrequencyDefinition); 
## **Purpose**
Configures the offset frequency definition for the ACP measurement.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|offsetFrequencyDefinition|int32|Specifies the offset frequency definition. The default value is RFMXSPECAN\_VAL\_ACP\_CARRIER\_CENTER\_TO\_OFFSET\_CENTER.|

|RFMXSPECAN\_VAL\_ACP\_CARRIER\_CENTER\_TO\_OFFSET\_CENTER (0)|The offset frequency is defined from the center of the closest carrier to the center of the offset channel.|
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_CARRIER\_CENTER\_TO\_OFFSET\_EDGE (1)|The offset frequency is defined from the center of the closest carrier to the nearest edge of the offset channel.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# ACP Array Apis

# **RFmxSpecAn\_ACPCfgOffsetArray**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetFrequency[], int32 offsetSideband[], int32 offsetEnabled[], int32 numberOfElements); 
## **Purpose**
Configures an offset channel on one or both sides of carrier with center-to-center spacing as specified by the offset frequency and offset frequency definition. In case of multiple carriers, offset frequency is relative to the closest carrier.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|offsetFrequency|float64[]|Specifies an array of center or edge frequencies, in Hz, of the offset channel, relative to the center frequency of the closest carrier as determined by the RFMXSPECAN_ATTR_ACP_OFFSET_FREQUENCY_DEFINITION) attribute. The sign of offset frequency is ignored and the RFMXSPECAN_ATTR_ACP_OFFSET_SIDEBAND) attribute determines whether the upper, lower, or both offsets are measured.|
|offsetSideband|int32[]|Specifies whether the offset segment is present on one side, or on both sides of the carriers. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_FREQUENCY\_SIDEBAND\_NEG (0)|Configures a lower offset segment, which is an offset segment with negative offset frequency, relative to the lowest center frequency of the carrier. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_FREQUENCY\_SIDEBAND\_POS (1)|Configures an upper offset segment, which is an offset segment with positive offset frequency, relative to the highest center frequency of the carrier. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_FREQUENCY\_SIDEBAND\_BOTH (2)|Specifies that both negative and positive offset segments are configured. |

||||
| :- | :- | :- |
|offsetEnabled|int32[]|Specifies whether to enable the offset channel for ACP measurement. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_ENABLED\_FALSE (0)|Disables the offset channel for ACP measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_ENABLED\_TRUE (1)|Enables the offset channel for ACP measurement. |

||||
| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetPowerReferenceArray**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetPowerReferenceArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 offsetPowerReferenceCarrier[], int32 offsetPowerReferenceSpecific[], int32 numberOfElements); 
## **Purpose**
Configures the power reference to use for measuring the relative power of the offset channel.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|offsetPowerReferenceCarrier|int32[]|Specifies the array of carriers to be used as power reference to measure offset channel relative power. The offset channel power is measured only if you set the RFMXSPECAN_ATTR_ACP_CARRIER_MODE) attribute of the reference carrier to RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_ACTIVE. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_CLOSEST (0)|The measurement uses the power measured in the carrier closest to the offset channel center frequency, as the power reference. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_HIGHEST (1)|The measurement uses the highest power measured among all the active carriers as the power reference. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_COMPOSITE (2)|The measurement uses the sum of powers measured in all the active carriers as the power reference. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_SPECIFIC (3)|The measurement uses the power measured in the carrier that has an index specified by the RFMXSPECAN_ATTR_ACP_OFFSET_POWER_REFERENCE_SPECIFIC) attribute, as the power reference. |

||||
| :- | :- | :- |
|offsetPowerReferenceSpecific|int32[]|Specifies the array of carrier indexes to use as the reference carrier for each offset channel. The power measured in this carrier is used as the power reference for measuring the offset channel relative power, when you set the **offsetPowerReferenceCarrier** parameter to RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_SPECIFIC. Specify NULL if you do not want to set a value for this array. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetRelativeAttenuationArray**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetRelativeAttenuationArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeAttenuation[], int32 numberOfElements); 
## **Purpose**
Configures the attenuation, in dB, relative to the external attenuation.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|relativeAttenuation|float64[]|Specifies an array of attenuation values, in dB, relative to the external attenuation. Use this parameter to compensate for the variations in external attenuation when offset channels are spread wide in frequency. Specify NULL if you do not want to set a value for this array.|
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPCfgOffsetRRCFilterArray**
int32 \_\_stdcall RFmxSpecAn\_ACPCfgOffsetRRCFilterArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RRCFilterEnabled[], float64 RRCAlpha[], int32 numberOfElements); 
## **Purpose**
Configures the RRC channel filter to be applied on the offset channel before measuring channel power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|RRCFilterEnabled|int32[]|Specifies whether to apply the RRC filter on the acquired offset channel before measuring the offset channel power. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_ACP\_RRC\_FILTER\_ENABLED\_FALSE (0)|The channel power of the acquired offset channel is measured directly. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RRC\_FILTER\_ENABLED\_TRUE (1)|The measurement applies the RRC filter on the acquired offset channel before measuring the offset channel power. |

||||
| :- | :- | :- |
|RRCAlpha|float64[]|Specifies an array of roll-off factors of the RRC filter to apply on the acquired offset channel before measuring the offset channel power. Specify NULL if you do not want to set a value for this array. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

