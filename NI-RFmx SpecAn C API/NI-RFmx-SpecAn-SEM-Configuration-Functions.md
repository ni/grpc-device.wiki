# SEM Configuration Functions
  - [**RFmxSpecAn\_SEMCfgNumberOfCarriers**](#RFmxSpecAn_SEMCfgNumberOfCarriers)
  - [**RFmxSpecAn\_SEMCfgCarrierEnabled**](#RFmxSpecAn_SEMCfgCarrierEnabled)
  - [**RFmxSpecAn\_SEMCfgCarrierFrequency**](#RFmxSpecAn_SEMCfgCarrierFrequency)
  - [**RFmxSpecAn\_SEMCfgCarrierChannelBandwidth**](#RFmxSpecAn_SEMCfgCarrierChannelBandwidth)
  - [**RFmxSpecAn\_SEMCfgCarrierIntegrationBandwidth**](#RFmxSpecAn_SEMCfgCarrierIntegrationBandwidth)
  - [**RFmxSpecAn\_SEMCfgCarrierRBWFilter**](#RFmxSpecAn_SEMCfgCarrierRBWFilter)
  - [**RFmxSpecAn\_SEMCfgCarrierRRCFilter**](#RFmxSpecAn_SEMCfgCarrierRRCFilter)
  - [**RFmxSpecAn\_SEMCfgNumberOfOffsets**](#RFmxSpecAn_SEMCfgNumberOfOffsets)
  - [**RFmxSpecAn\_SEMCfgOffsetFrequency**](#RFmxSpecAn_SEMCfgOffsetFrequency)
  - [**RFmxSpecAn\_SEMCfgOffsetRBWFilter**](#RFmxSpecAn_SEMCfgOffsetRBWFilter)
  - [**RFmxSpecAn\_SEMCfgOffsetBandwidthIntegral**](#RFmxSpecAn_SEMCfgOffsetBandwidthIntegral)
  - [**RFmxSpecAn\_SEMCfgOffsetRelativeAttenuation**](#RFmxSpecAn_SEMCfgOffsetRelativeAttenuation)
  - [**RFmxSpecAn\_SEMCfgOffsetLimitFailMask**](#RFmxSpecAn_SEMCfgOffsetLimitFailMask)
  - [**RFmxSpecAn\_SEMCfgOffsetAbsoluteLimit**](#RFmxSpecAn_SEMCfgOffsetAbsoluteLimit)
  - [**RFmxSpecAn\_SEMCfgOffsetFrequencyDefinition**](#RFmxSpecAn_SEMCfgOffsetFrequencyDefinition)
  - [**RFmxSpecAn\_SEMCfgOffsetRelativeLimit**](#RFmxSpecAn_SEMCfgOffsetRelativeLimit)
  - [**RFmxSpecAn\_SEMCfgPowerUnits**](#RFmxSpecAn_SEMCfgPowerUnits)
  - [**RFmxSpecAn\_SEMCfgReferenceType**](#RFmxSpecAn_SEMCfgReferenceType)
  - [**RFmxSpecAn\_SEMCfgSweepTime**](#RFmxSpecAn_SEMCfgSweepTime)
  - [**RFmxSpecAn\_SEMCfgAveraging**](#RFmxSpecAn_SEMCfgAveraging)
  - [**RFmxSpecAn\_SEMCfgFFT**](#RFmxSpecAn_SEMCfgFFT)
  - [**Array Apis**](#sem-array-apis)
    - [**RFmxSpecAn\_SEMCfgOffsetFrequencyArray**](#RFmxSpecAn_SEMCfgOffsetFrequencyArray)
    - [**RFmxSpecAn\_SEMCfgOffsetRBWFilterArray**](#RFmxSpecAn_SEMCfgOffsetRBWFilterArray)
    - [**RFmxSpecAn\_SEMCfgOffsetRelativeAttenuationArray**](#RFmxSpecAn_SEMCfgOffsetRelativeAttenuationArray)
    - [**RFmxSpecAn\_SEMCfgOffsetAbsoluteLimitArray**](#RFmxSpecAn_SEMCfgOffsetAbsoluteLimitArray)
    - [**RFmxSpecAn\_SEMCfgOffsetRelativeLimitArray**](#RFmxSpecAn_SEMCfgOffsetRelativeLimitArray)
# **RFmxSpecAn\_SEMCfgNumberOfCarriers**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgNumberOfCarriers (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfCarriers); 
## **Purpose**
Configures the number of carriers for the spectral emission mask (SEM) measurement.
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

# **RFmxSpecAn\_SEMCfgCarrierEnabled**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgCarrierEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 carrierEnabled); 
## **Purpose**
Configures whether to consider the carrier power as part of total carrier power measurement.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|carrierEnabled|int32|Specifies whether to consider the carrier power as part of total carrier power measurement. |

|RFMXSPECAN\_VAL\_SEM\_ENABLED\_FALSE (0)|The carrier power is not considered as part of the total carrier power. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_ENABLED\_TRUE (1)|The carrier power is considered as part of the total carrier power. |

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

# **RFmxSpecAn\_SEMCfgCarrierFrequency**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgCarrierFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 carrierFrequency); 
## **Purpose**
Configures the center frequency, in hertz (Hz), of the carrier, relative to the RF center frequency.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|carrierFrequency|float64|Specifies the center frequency, in hertz (Hz), of the carrier, relative to the RF center frequency.|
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

# **RFmxSpecAn\_SEMCfgCarrierChannelBandwidth**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgCarrierFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[],float64 carrierChannelBandwidth); 
## **Purpose**
Configures the channel bandwidth of the carrier.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|carrierChannelBandwidth|float64|Specifies the channel bandwidth of the carrier. It is used to calculate the values of the RFMXSPECAN_ATTR_SEM_OFFSET_START_FREQUENCY) and RFMXSPECAN_ATTR_SEM_OFFSET_STOP_FREQUENCY) attributes when you set the RFMXSPECAN_ATTR_SEM_OFFSET_FREQUENCY_DEFINITION) attribute to RFMXSPECAN\_VAL\_SEM\_CARRIER\_EDGE\_TO\_MEASUREMENT\_BANDWIDTH\_CENTER or RFMXSPECAN\_VAL\_SEM\_CARRIER\_EDGE\_TO\_MEASUREMENT\_BANDWIDTH\_EDGE. |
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

# **RFmxSpecAn\_SEMCfgCarrierIntegrationBandwidth**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgCarrierIntegrationBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 integrationBandwidth); 
## **Purpose**
Configures the frequency range, in hertz (Hz), over which the measurement integrates the carrier power.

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

# **RFmxSpecAn\_SEMCfgCarrierRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgCarrierRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter of the carrier signal.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the SEM) topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in hertz (Hz), of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_FALSE.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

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

# **RFmxSpecAn\_SEMCfgCarrierRRCFilter**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgCarrierRRCFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RRCFilterEnabled, float64 RRCAlpha); 
## **Purpose**
Configures the root raised cosine (RRC) channel filter to apply on the acquired carrier channel before measuring the channel power. RRC alpha is the filter roll off.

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

# **RFmxSpecAn\_SEMCfgNumberOfOffsets**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgNumberOfOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfOffsets); 
## **Purpose**
Configures the number of offset segments for the spectral emission mask (SEM) measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|numberOfOffsets|int32|Specifies the number of offset segments.|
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

# **RFmxSpecAn\_SEMCfgOffsetFrequency**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetStartFrequency, float64 offsetStopFrequency, int32 offsetEnabled, int32 offsetSideband); 
## **Purpose**
Configures the offset frequency start and stop values and specifies whether the offset segment is present on one side, or on both sides of the carriers.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|offsetStartFrequency|float64|Specifies the start frequency, in hertz (Hz), of the offset segment relative to the closest configured carrier channel bandwidth center or carrier channel bandwidth edge based on the RFMXSPECAN_ATTR_SEM_OFFSET_FREQUENCY_DEFINITION) attribute.|
|offsetStopFrequency|float64|Specifies the stop frequency, in hertz (Hz), of the offset segment relative to the closest configured carrier channel bandwidth center or carrier channel bandwidth edge based on the RFMXSPECAN\_RANGE\_TABLE\_SEM\_OFFSET\_FREQUENCY\_DEFINITION attribute.|
|offsetEnabled|int32|Specifies whether to enable the offset segment for the SEM measurement. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ENABLED\_FALSE (0)|Disables the offset segment for the SEM measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ENABLED\_TRUE (1)|Enables the offset segment for the SEM measurement. |

||||
| :- | :- | :- |
|offsetSideband|int32|Specifies whether the offset segment is present on one side, or on both sides of the carriers. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment to the left of the leftmost carrier. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures a lower offset segment to the left of the rightmost carrier. |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2)|Configures both negative and positive offset segments. |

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

# **RFmxSpecAn\_SEMCfgOffsetRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter of the offset segment.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the SEM) topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in hertz (Hz), of the RBW filter used to sweep the acquired offset segment, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_FALSE.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied. |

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

# **RFmxSpecAn\_SEMCfgOffsetBandwidthIntegral**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetBandwidthIntegral (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 bandwidthIntegral); 
## **Purpose**
Configures the resolution of the spectrum to compare with spectral mask limits as an integer multiple of the resolution bandwidth (RBW).

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|bandwidthIntegral|int32|Specifies the resolution of the spectrum to compare with spectral mask limits as an integer multiple of the RBW. If you set this parameter to a value greater than 1, the measurement acquires the spectrum with a narrow resolution and then processes it digitally to get a wider resolution that is equal to the product of the bandwidth integral and the RBW.|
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

# **RFmxSpecAn\_SEMCfgOffsetRelativeAttenuation**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetRelativeAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeAttenuation); 
## **Purpose**
Configures the attenuation, in dB, relative to the external attenuation.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|relativeAttenuation|float64|Specifies the attenuation, in dB, relative to the external attenuation. Use this parameter to compensate for variations in external attenuation when the offset channels are spread wide in frequency.|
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

# **RFmxSpecAn\_SEMCfgOffsetLimitFailMask**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetLimitFailMask (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 limitFailMask); 
## **Purpose**
Specifies the criteria to determine the measurement fail status.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|limitFailMask|int32|Specifies the criteria to determine the measurement fail status. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABSOLUTE\_AND\_RELATIVE (0)|The measurement fails if the power in the segment exceeds both the absolute and relative masks. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABSOLUTE\_OR\_RELATIVE (1)|The measurement fails if the power in the segment exceeds either the absolute or relative mask. |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABSOLUTE (2)|The measurement fails if the power in the segment exceeds the absolute mask. |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_RELATIVE (3)|The measurement fails if the power in the segment exceeds the relative mask. |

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

# **RFmxSpecAn\_SEMCfgOffsetAbsoluteLimit**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetAbsoluteLimit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 absoluteLimitMode, float64 absoluteLimitStart, float64 absoluteLimitStop); 
## **Purpose**
Configures the absolute limit mode and specifies the absolute power limits corresponding to the beginning and end of the offset segment.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|absoluteLimitMode|int32|Specifies whether the absolute limit mask is a flat line or a line with a slope. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_MANUAL (0)|The line specified by the RFMXSPECAN_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START) and RFMXSPECAN_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP) attribute values as the two ends is considered as the mask. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_COUPLE (1)|The two ends of the line are coupled to the value of the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START attribute. |

||||
| :- | :- | :- |
|absoluteLimitStart|float64|Specifies the absolute power limit, in dBm, corresponding to the beginning of the offset segment. The value of this parameter is also set as the stop limit for the offset segment when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_COUPLE.|
|absoluteLimitStop|float64|Specifies the absolute power limit, in dBm, corresponding to the end of the offset segment. This parameter is ignored when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_COUPLE.|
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

# **RFmxSpecAn\_SEMCfgOffsetFrequencyDefinition**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetFrequencyDefinition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 offsetFrequencyDefinition); 
## **Purpose**
Configures the offset frequency definition for the SEM measurement.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|offsetFrequencyDefinition|int32|Specifies the definition of the start frequency and stop frequency of the offset segments from the nearest carrier channels. |

|RFMXSPECAN\_VAL\_SEM\_CARRIER\_CENTER\_TO\_MEASUREMENT\_BANDWIDTH\_CENTER (0)|The start frequency and stop frequency are defined from the center of the closest carrier channel bandwidth to the center of the offset segment measurement bandwidth. Measurement Bandwidth = Resolution Bandwidth \* Bandwidth Integral. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_CARRIER\_CENTER\_TO\_MEASUREMENT\_BANDWIDTH\_EDGE (1)|The start frequency and stop frequency are defined from the center of the closest carrier channel bandwidth to the nearest edge of the offset segment measurement bandwidth. |
|RFMXSPECAN\_VAL\_SEM\_CARRIER\_EDGE\_TO\_MEASUREMENT\_BANDWIDTH\_CENTER (2)|The start frequency and stop frequency are defined from the nearest edge of the closest carrier channel bandwidth to the center of the nearest offset segment measurement bandwidth.|
|RFMXSPECAN\_VAL\_SEM\_CARRIER\_EDGE\_TO\_MEASUREMENT\_BANDWIDTH\_EDGE (3)|The start frequency and stop frequency are defined from the nearest edge of the closest carrier channel bandwidth to the edge of the nearest offset segment measurement bandwidth.|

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

# **RFmxSpecAn\_SEMCfgOffsetRelativeLimit**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetRelativeLimit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 relativeLimitMode, float64 relativeLimitStart, float64 relativeLimitStop); 
## **Purpose**
Configures the relative limit mode and specifies the relative power limits corresponding to the beginning and end of the offset segment.

Use "offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and offset number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|relativeLimitMode|int32|Specifies whether the relative limit mask is a flat line or a line with a slope. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_RELATIVE\_LIMIT\_MODE\_MANUAL (0)|The line specified by the RFMXSPECAN_ATTR_SEM_OFFSET_RELATIVE_LIMIT_START) and RFMXSPECAN_ATTR_SEM_OFFSET_RELATIVE_LIMIT_STOP) attribute values as the two ends is considered as the mask. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_RELATIVE\_LIMIT\_MODE\_COUPLE (1)|The two ends of the line are coupled to the value of the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START attribute. |

||||
| :- | :- | :- |
|relativeLimitStart|float64|Specifies the relative power limit, in dB, corresponding to the beginning of the offset segment. The value of this parameter is also set as the stop limit for the offset segment when you set the **relativeLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_RELATIVE\_LIMIT\_MODE\_COUPLE. |
|relativeLimitStop|float64|Specifies the relative power limit, in dB, corresponding to the end of the offset segment. This parameter is ignored if you set the **relativeLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_RELATIVE\_LIMIT\_MODE\_COUPLE.|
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

# **RFmxSpecAn\_SEMCfgPowerUnits**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 powerUnits); 
## **Purpose**
Configures the units for the absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|powerUnits|int32|Specifies the units for the absolute power. |

|RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |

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

# **RFmxSpecAn\_SEMCfgReferenceType**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgReferenceType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 referenceType); 
## **Purpose**
Configures whether the power reference is the integrated power or the peak power in the closest carrier channel.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|referenceType|int32|Specifies whether the power reference is the integrated power or the peak power in the closest carrier channel. The leftmost carrier is the carrier closest to all the lower (negative) offset segments. The rightmost carrier offset is the carrier closest to all the upper (positive) offset segments. |

|RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION (0)|The power reference is the integrated power of the closest carrier. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK (1)|The power reference is the peak power of the closest carrier. |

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

# **RFmxSpecAn\_SEMCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_SEM_OFFSET_RBW_FILTER_BANDWIDTH) and RFMXSPECAN_ATTR_SEM_CARRIER_RBW_FILTER_BANDWIDTH) attributes. |

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE.|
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

# **RFmxSpecAn\_SEMCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the spectral emission mask (SEM) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum) topic for more information about averaging types.|

|RFMXSPECAN\_VAL\_SEM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_SEM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_SEM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_SEM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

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

# **RFmxSpecAn\_SEMCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures the FFT window and padding to obtain a spectrum for the spectral emission mask (SEM) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum) topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_SEM\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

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

# SEM Array Apis

# **RFmxSpecAn\_SEMCfgOffsetFrequencyArray**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetFrequencyArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetStartFrequency[], float64 offsetStopFrequency[], int32 offsetEnabled[], int32 offsetSideband[], int32 numberOfElements); 
## **Purpose**
Configures the offset frequency start and stop values and specifies whether the offset segment is present on one side, or on both sides of the carriers. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|offsetStartFrequency|float64[]|Specifies the array of start frequencies, in hertz (Hz), of each offset segment relative to the closest configured carrier channel bandwidth center or carrier channel bandwidth edge based on the RFMXSPECAN_ATTR_SEM_OFFSET_FREQUENCY_DEFINITION) attribute. Specify NULL if you do not want to set a value for this array.|
|offsetStopFrequency|float64[]|Specifies the array of stop frequencies, in hertz (Hz), of each offset segment relative to the closest configured carrier channel bandwidth center or carrier channel bandwidth edge based on the RFMXSPECAN\_RANGE\_TABLE\_SEM\_OFFSET\_FREQUENCY\_DEFINITION attribute. Specify NULL if you do not want to set a value for this array.|
|offsetEnabled|int32[]|Specifies whether to enable the offset segment for the SEM measurement. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ENABLED\_FALSE (0)|Disables the offset segment for the SEM measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ENABLED\_TRUE (1)|Enables the offset segment for the SEM measurement. |

||||
| :- | :- | :- |
|offsetSideband|int32[]|Specifies whether the offset segment is present on one side, or on both sides of the carriers. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment to the left of the leftmost carrier.|
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures an upper offset segment to the right of the rightmost carrier.|
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2)|Configures both negative and positive offset segments.|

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

# **RFmxSpecAn\_SEMCfgOffsetRBWFilterArray**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetRBWFilterArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto[], float64 RBW[], int32 RBWFilterType[], int32 numberOfElements); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter of the offset segment.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|RBWAuto|int32[]|Specifies the array of RBWAuto which determines whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the SEM) topic for more information about RBW and sweep time. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64[]|Specifies the array of bandwidths, in hertz (Hz), of the RBW filter used to sweep the acquired offset segment, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_SEM\_RBW\_AUTO\_FALSE. Specify NULL if you do not want to set a value for this array. |
|RBWFilterType|int32[]|Specifies the array of shapes of the digital RBW filter. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_FFTBASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_SYNCHTUNED4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_SEM\_RBW\_FILTER\_TYPE\_SYNCHTUNED5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied. |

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

# **RFmxSpecAn\_SEMCfgOffsetRelativeAttenuationArray**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetRelativeAttenuationArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeAttenuation[], int32 numberOfElements); 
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

# **RFmxSpecAn\_SEMCfgOffsetAbsoluteLimitArray**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetAbsoluteLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 absoluteLimitMode[], float64 absoluteLimitStart[], float64 absoluteLimitStop[], int32 numberOfElements); 
## **Purpose**
Configures the absolute limit mode and specifies the absolute power limits corresponding to the beginning and end of the offset segment.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|absoluteLimitMode|int32[]|Specifies whether the absolute limit mask is a flat line or a line with a slope. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_MANUAL (0)|The line specified by the RFMXSPECAN_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START) and RFMXSPECAN_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP) attribute values as the two ends is considered as the mask. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_COUPLE (1)|The two ends of the line are coupled to the value of the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START attribute. |

||||
| :- | :- | :- |
|absoluteLimitStart|float64[]|Specifies the absolute power limit, in dBm, corresponding to the beginning of the offset segment. The value of this parameter is also set as the stop limit for the offset segment when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_COUPLE. Specify NULL if you do not want to set a value for this array.|
|absoluteLimitStop|float64[]|Specifies the absolute power limit, in dBm, corresponding to the end of the offset segment. This parameter is ignored when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_MODE\_COUPLE. Specify NULL if you do not want to set a value for this array.|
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

# **RFmxSpecAn\_SEMCfgOffsetRelativeLimitArray**
int32 \_\_stdcall RFmxSpecAn\_SEMCfgOffsetRelativeLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 relativeLimitMode[], float64 relativeLimitStart[], float64 relativeLimitStop[], int32 numberOfElements); 
## **Purpose**
Configures the relative limit mode and specifies the relative power limits corresponding to the beginning and end of the offset segment. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|relativeLimitMode|int32[]|Specifies whether the relative limit mask is a flat line or a line with a slope. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SEM\_RELATIVE\_LIMIT\_MODE\_MANUAL (0)|The line specified by the RFMXSPECAN_ATTR_SEM_OFFSET_RELATIVE_LIMIT_START) and RFMXSPECAN_ATTR_SEM_OFFSET_RELATIVE_LIMIT_STOP) attribute values as the two ends is considered as the mask. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_RELATIVE\_LIMIT\_MODE\_COUPLE (1)|The two ends of the line are coupled to the value of the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START attribute. |

||||
| :- | :- | :- |
|relativeLimitStart|float64[]|Specifies the array of relative power limits, in dB, corresponding to the beginning of the offset segment. The value of this parameter is also set as the stop limit for the offset segment when you set the **relativeLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_RELATIVE\_LIMIT\_MODE\_COUPLE. Specify NULL if you do not want to set a value for this array.|
|relativeLimitStop|float64[]|Specifies the array of relative power limits, in dB, corresponding to the end of the offset segment. This parameter is ignored if you set the **relativeLimitMode** parameter to RFMXSPECAN\_VAL\_SEM\_RELATIVE\_LIMIT\_MODE\_COUPLE. Specify NULL if you do not want to set a value for this array.|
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

