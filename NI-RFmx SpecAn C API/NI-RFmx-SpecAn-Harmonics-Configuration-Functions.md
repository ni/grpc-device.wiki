# Harmonics Configuration Functions
  - [**RFmxSpecAn\_HarmCfgFundamentalRBW**](#RFmxSpecAn_HarmCfgFundamentalRBW)
  - [**RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval**](#RFmxSpecAn_HarmCfgFundamentalMeasurementInterval)
  - [**RFmxSpecAn\_HarmCfgNumberOfHarmonics**](#RFmxSpecAn_HarmCfgNumberOfHarmonics)
  - [**RFmxSpecAn\_HarmCfgAutoHarmonics**](#RFmxSpecAn_HarmCfgAutoHarmonics)
  - [**RFmxSpecAn\_HarmCfgHarmonic**](#RFmxSpecAn_HarmCfgHarmonic)
  - [**RFmxSpecAn\_HarmCfgAveraging**](#RFmxSpecAn_HarmCfgAveraging)
  - [**RFmxSpecAn\_HarmCfgHarmonicArray**](#RFmxSpecAn_HarmCfgHarmonicArray)
# **RFmxSpecAn\_HarmCfgFundamentalRBW**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgFundamentalRBW (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to be applied on the acquired signal. The bandwidth of the filter specified is applied on the fundamental signal.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to acquire the fundamental signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter.|

|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_RRC (6)|The measurement uses RRC FIR coefficients for filtering. |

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

# **RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for acquiring the fundamental signal.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement.|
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

# **RFmxSpecAn\_HarmCfgNumberOfHarmonics**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgNumberOfHarmonics (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfHarmonics); 
## **Purpose**
Configures the number of harmonics, including fundamental, to measure.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|numberOfHarmonics|int32|Specifies the number of harmonics, including fundamental, to measure.|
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

# **RFmxSpecAn\_HarmCfgAutoHarmonics**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgAutoHarmonics (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoHarmonicsSetupEnabled); 
## **Purpose**
Configures auto configuration of successive harmonics.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|autoHarmonicsSetupEnabled|int32|Specifies whether to enable auto configuration of successive harmonics. |

|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE (0)|The measurement uses manual configuration for the harmonic order, harmonic bandwidth, and harmonic measurement interval. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE (1)|The measurement uses the RFMXSPECAN_ATTR_HARM_NUMBER_OF_HARMONICS) attribute and configuration of the fundamental to configure successive harmonics.<br><br>Bandwidth of Nth order harmonic = N \* (Bandwidth of fundamental).<br><br>Measurement interval of Nth order harmonics = (Measurement interval of fundamental)/N |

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

# **RFmxSpecAn\_HarmCfgHarmonic**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgHarmonic (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 harmonicOrder, float64 harmonicBandwidth, int32 harmonicEnabled, float64 harmonicMeasurementInterval); 
## **Purpose**
Configures the harmonic frequency, acquisition bandwidth, and acquisition time for the harmonic, when you set the RFMXSPECAN_ATTR_HARM_AUTO_SETUP_ENABLED) attribute to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE.

Use "harmonic<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and harmonic number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"harmonic0"<br><br>"signal::sig1/harmonic0"<br><br>You can use the RFmxSpecAn_BuildHarmonicString2) function to build the selector string).|
|harmonicOrder|int32|Specifies the order of the harmonic.<br><br>Frequency of Nth order harmonic = N \* (Frequency of fundamental) |
|harmonicBandwidth|float64|Specifies the resolution bandwidth, in Hz, for the harmonic.|
|harmonicEnabled|int32|Specifies whether to enable a particular harmonic for measurement. Only the enabled harmonics are used to measure the total harmonic distortion (THD).|

|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_FALSE (0)|Disables the harmonic for measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE (1)|Enables the harmonic for measurement. |

||||
| :- | :- | :- |
|harmonicMeasurementInterval|float64|Specifies the acquisition time, in seconds, for the harmonic.|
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

# **RFmxSpecAn\_HarmCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the harmonics measurement.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum) topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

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

# **RFmxSpecAn\_HarmCfgHarmonicArray**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgHarmonicArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 harmonicOrder[], float64 harmonicBandwidth[], int32 harmonicEnabled[], float64 harmonicMeasurementInterval[], int32 numberOfElements); 
## **Purpose**
Configures the harmonic frequency, acquisition bandwidth, and acquisition time for the harmonic, when you set the RFMXSPECAN_ATTR_HARM_AUTO_SETUP_ENABLED) attribute to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|harmonicOrder|int32[]|Specifies the order of the harmonic.<br><br>Frequency of Nth order harmonic = N \* (Frequency of fundamental) |
|harmonicBandwidth|float64[]|Specifies the array of resolution bandwidths, in Hz, for the harmonic.|
|harmonicEnabled|int32[]|Specifies whether to enable a particular harmonic for measurement. Only the enabled harmonics are used to measure the total harmonic distortion (THD). |

|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_FALSE (0)|Disables the harmonic for measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE (1)|Enables the harmonic for measurement. |

||||
| :- | :- | :- |
|harmonicMeasurementInterval|float64[]|Specifies the array of acquisition times, in seconds, for the harmonic. |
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

