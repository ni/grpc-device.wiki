# Spur Configuration Functions
  - [**RFmxSpecAn\_SpurCfgNumberOfRanges**](#RFmxSpecAn_SpurCfgNumberOfRanges)
  - [**RFmxSpecAn\_SpurCfgRangeFrequency**](#RFmxSpecAn_SpurCfgRangeFrequency)
  - [**RFmxSpecAn\_SpurCfgRangeRBWFilter**](#RFmxSpecAn_SpurCfgRangeRBWFilter)
  - [**RFmxSpecAn\_SpurCfgRangeSweepTime**](#RFmxSpecAn_SpurCfgRangeSweepTime)
  - [**RFmxSpecAn\_SpurCfgRangeAbsoluteLimit**](#RFmxSpecAn_SpurCfgRangeAbsoluteLimit)
  - [**RFmxSpecAn\_SpurCfgRangeRelativeAttenuation**](#RFmxSpecAn_SpurCfgRangeRelativeAttenuation)
  - [**RFmxSpecAn\_SpurCfgRangeNumberOfSpursToReport**](#RFmxSpecAn_SpurCfgRangeNumberOfSpursToReport)
  - [**RFmxSpecAn\_SpurCfgTraceRangeIndex**](#RFmxSpecAn_SpurCfgTraceRangeIndex)
  - [**RFmxSpecAn\_SpurCfgAveraging**](#RFmxSpecAn_SpurCfgAveraging)
  - [**RFmxSpecAn\_SpurCfgFFTWindowType**](#RFmxSpecAn_SpurCfgFFTWindowType)
  - [**RFmxSpecAn\_SpurCfgRangePeakCriteria**](#RFmxSpecAn_SpurCfgRangePeakCriteria)
  - [**RFmxSpecAn\_SpurCfgRangeDetector**](#RFmxSpecAn_SpurCfgRangeDetector)
  - [**RFmxSpecAn\_SpurCfgRangeVBWFilter**](#RFmxSpecAn_SpurCfgRangeVBWFilter)
  - [**Array Apis**](#spur-array-apis)
    - [**RFmxSpecAn\_SpurCfgRangeFrequencyArray**](#RFmxSpecAn_SpurCfgRangeFrequencyArray)
    - [**RFmxSpecAn\_SpurCfgRangeRBWArray**](#RFmxSpecAn_SpurCfgRangeRBWArray)
    - [**RFmxSpecAn\_SpurCfgRangeSweepTimeArray**](#RFmxSpecAn_SpurCfgRangeSweepTimeArray)
    - [**RFmxSpecAn\_SpurCfgRangeAbsoluteLimitArray**](#RFmxSpecAn_SpurCfgRangeAbsoluteLimitArray)
    - [**RFmxSpecAn\_SpurCfgRangeRelativeAttenuationArray**](#RFmxSpecAn_SpurCfgRangeRelativeAttenuationArray)
    - [**RFmxSpecAn\_SpurCfgRangeNumberOfSpursToReportArray**](#RFmxSpecAn_SpurCfgRangeNumberOfSpursToReportArray)
    - [**RFmxSpecAn\_SpurCfgRangePeakCriteriaArray**](#RFmxSpecAn_SpurCfgRangePeakCriteriaArray)
    - [**RFmxSpecAn\_SpurCfgRangeDetectorArray**](#RFmxSpecAn_SpurCfgRangeDetectorArray)
    - [**RFmxSpecAn\_SpurCfgRangeVBWFilterArray**](#RFmxSpecAn_SpurCfgRangeVBWFilterArray)
# **RFmxSpecAn\_SpurCfgNumberOfRanges**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgNumberOfRanges (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfRanges); 
## **Purpose**
Configures the number of ranges.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|numberOfRanges|int32|Specifies the number of ranges.|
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

# **RFmxSpecAn\_SpurCfgRangeFrequency**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency, float64 stopFrequency, int32 rangeEnabled); 
## **Purpose**
Configures the frequency start and stop values of the range.

Use "range<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and range number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2) function to build the selector string). |
|startFrequency|float64|Specifies the start of the frequency range, in hertz (Hz), for the measurement.|
|stopFrequency|float64|Specifies the stop of the frequency range, in hertz (Hz), for the measurement.|
|rangeEnabled|int32|Specifies whether to measure the Spurs in the frequency range. |

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_ENABLED\_FALSE (0)|Disables the acquisition of the frequency range. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_ENABLED\_TRUE (1)|Enables measurement of Spurs in the frequency range. |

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

# **RFmxSpecAn\_SpurCfgRangeRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.

Use "range<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and range number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2) function to build the selector string).|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the Spectrum) topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in hertz (Hz), of the RBW filter used to sweep the acquired offset segment, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_FALSE.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied. |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied. |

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

# **RFmxSpecAn\_SpurCfgRangeSweepTime**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.

Use "range<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and range number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2) function to build the selector string).|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN_ATTR_SPUR_RANGE_SWEEP_TIME_INTERVAL) attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_SPUR_RANGE_RBW_FILTER_BANDWIDTH) attribute. |

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_FALSE.|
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

# **RFmxSpecAn\_SpurCfgRangeAbsoluteLimit**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeAbsoluteLimit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 absoluteLimitMode, float64 absoluteLimitStart, float64 absoluteLimitStop); 
## **Purpose**
Configures the absolute power limits corresponding to the beginning and end of the frequency range. 

Use "range<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and range number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2) function to build the selector string).|
|absoluteLimitMode|int32|Specifies whether the absolute limit threshold is a flat line or a line with a slope. |

|RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_MANUAL (0)|The line specified by the RFMXSPECAN_ATTR_SPUR_RANGE_ABSOLUTE_LIMIT_START) and RFMXSPECAN_ATTR_SPUR_RANGE_ABSOLUTE_LIMIT_STOP) attribute values as the two ends is considered as the mask. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE (1)|The two ends of the line are coupled to the value of the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_START attribute. |

||||
| :- | :- | :- |
|absoluteLimitStart|float64|Specifies the absolute power limit, in dBm, corresponding to the beginning of the frequency range. The value of this parameter is also set as the absolute power limit for the range when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE.|
|absoluteLimitStop|float64|Specifies the absolute power limit, in dBm, corresponding to the end of the frequency range. This parameter is ignored when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE.|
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

# **RFmxSpecAn\_SpurCfgRangeRelativeAttenuation**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeRelativeAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeAttenuation); 
## **Purpose**
Specifies the attenuation, in dB, relative to the external attenuation.

Use "range<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and range number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2) function to build the selector string).|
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

# **RFmxSpecAn\_SpurCfgRangeNumberOfSpursToReport**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeNumberOfSpursToReport (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfSpursToReport); 
## **Purpose**
Specifies the number of Spurs that the measurement must report in the frequency range.

Use "range<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and range number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2) function to build the selector string).|
|numberOfSpursToReport|int32|Specifies the number of Spurs that the measurement must report in the frequency range.|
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

# **RFmxSpecAn\_SpurCfgTraceRangeIndex**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgTraceRangeIndex (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 traceRangeIndex); 
## **Purpose**
Specifies the index of the range used to store and retrieve the spurious emission (Spur) trace. 

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|traceRangeIndex|int32|Specifies the index of the range used to store and retrieve spurious emission (Spur) traces. This parameter is not used if you set the RFMXSPECAN_ATTR_SPUR_ALL_TRACES_ENABLED) attribute to RFMXSPECAN\_VAL\_FALSE. When you set this parameter to -1, the measurement stores and retrieves traces for all enabled ranges.|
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

# **RFmxSpecAn\_SpurCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the spurious emission (Spur) measurement.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum) topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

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

# **RFmxSpecAn\_SpurCfgFFTWindowType**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgFFTWindowType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow); 
## **Purpose**
Configures the FFT window to obtain a spectrum for the spurious emission (Spur) measurement.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum) topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a balance of spectral leakage, frequency resolution, and amplitude attenuation. This windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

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

# **RFmxSpecAn\_SpurCfgRangePeakCriteria**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangePeakCriteria (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 threshold, float64 excursion); 
## **Purpose**
Configures the peak threshold and peak excursion criteria which a peak should meet to be classified as a spurious emission (Spur).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and range number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2) function to build the selector string). |
|threshold|float64|Specifies the threshold level, in dBm, above which the measurement detects spurs in the range. |
|excursion|float64|Specifies the peak excursion value, in dB, used to find the spurs in the spectrum. The signal should rise and fall by at least the peak excursion value, above the threshold, to be considered as a spur.|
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

# **RFmxSpecAn\_SpurCfgRangeDetector**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeDetector (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 detectorType, int32 detectorPoints);
## **Purpose**
Configures the detector settings including detector type and the number of points to be detected.
Use "range<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|detectorType|int32|Specifies the type of detector to be used. |

|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_FLAT\_TOP (0)|The detector is disabled. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_NONE (0)|The detector is disabled. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_SAMPLE (1)|The middle sample in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_NORMAL (02|The maximum value of the samples within the bucket is detected if the signal only rises or if the signal only falls. If the signal, within a bucket, both rises and falls, then the maximum and minimum values of the samples are detected in alternate buckets. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_PEAK (3)|The maximum value of the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_NEGATIVE\_PEAK (4)|The minimum value of the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_AVERAGE\_RMS (5)|The average RMS of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_AVERAGE\_VOLTAGE (6)|The average voltage of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_AVERAGE\_LOG (7)|The average log of all the samples in the bucket is detected. |

||||
| :- | :- | :- |
|detectorPoints|int32|Specifies the number of points after the detector is applied. |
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

# **RFmxSpecAn\_SpurCfgRangeVBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeVBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 VBWAuto, float64 VBW, float64 VBWToRBWRatio);
## **Purpose**
Configures the video bandwidth (VBW) settings including VBW Auto, VBW, and VBW to RBW ratio for the specified range.
Use "range<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|VBWAuto|int32|Specifies whether the VBW is expressed directly or computed based on VBW to RBW ratio. This value is expressed in Hz. |

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|Specify the video bandwidth in the **VBW** parameter. The **VBW to RBW Ratio** parameter is disregarded in this mode.|
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the Spur Range RBW attribute. The value of the Spur Range VBW attribute is disregarded in this mode. |

||||
| :- | :- | :- |
|VBW|float64|Specifies the video bandwidth when you set the **VBWAuto** parameter **false**. This value is expressed in Hz.|
|VBWToRBWRatio|float64|Specifies the VBW to RBW Ratio when you set the **VBWAuto** parameter to **True**. |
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

# Spur Array Apis

# **RFmxSpecAn\_SpurCfgRangeFrequencyArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeFrequencyArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency[], float64 stopFrequency[], int32 rangeEnabled[], int32 numberOfElements); 
## **Purpose**
Configures the frequency start and stop values and specifies whether to enable measurement of the spurious emissions (Spur) in the frequency range. 

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|startFrequency|float64[]|Specifies the array of start frequencies of the frequency range, in hertz (Hz), for the measurement. Specify NULL if you do not want to set a value for this array.|
|stopFrequency|float64[]|Specifies the array of stop frequencies of the frequency range, in hertz (Hz), for the measurement. Specify NULL if you do not want to set a value for this array.|
|rangeEnabled|int32[]|Specifies whether to measure the Spurs in the frequency range. |

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_ENABLED\_FALSE (0)|Disables the acquisition of the frequency range. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_ENABLED\_TRUE (1)|Enables measurement of Spurs in the frequency range. |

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

# **RFmxSpecAn\_SpurCfgRangeRBWArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeRBWArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto[], float64 RBW[], int32 RBWFilterType[], int32 numberOfElements); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|RBWAuto|int32[]|Specifies the array of **RBWAuto** which determines whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the Spectrum) topic for more information about RBW and sweep time. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64[]|Specifies the array of bandwidths, in hertz (Hz), of the RBW filter used to sweep the acquired range, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_FALSE. Specify NULL if you do not want to set a value for this array.|
|RBWFilterType|int32[]|Specifies the array of shapes of the digital RBW filter. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_FFTBASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_SYNCHTUNED4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied. |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_SYNCHTUNED5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied. |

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

# **RFmxSpecAn\_SpurCfgRangeSweepTimeArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeSweepTimeArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto[], float64 sweepTimeInterval[], int32 numberOfElements); 
## **Purpose**
Configures the sweep time.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|sweepTimeAuto|int32[]|Specifies whether the measurement computes the sweep time. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN_ATTR_SPUR_RANGE_SWEEP_TIME_INTERVAL) attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_SPUR_RANGE_RBW_FILTER_BANDWIDTH) attribute. |

||||
| :- | :- | :- |
|sweepTimeInterval|float64[]|Specifies the array of sweep times, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_FALSE. Specify NULL if you do not want to set a value for this array.|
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

# **RFmxSpecAn\_SpurCfgRangeAbsoluteLimitArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeAbsoluteLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 absoluteLimitMode[], float64 absoluteLimitStart[], float64 absoluteLimitStop[], int32 numberOfElements); 
## **Purpose**
Configures the absolute power limits corresponding to the beginning and end of the frequency range and specifies whether the absolute limit threshold is a flat line or a line with a slope.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|absoluteLimitMode|int32[]|Specifies whether the absolute limit threshold is a flat line or a line with a slope. Specify NULL if you do not want to set a value for this array. |

|RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_MANUAL (0)|The line specified by the RFMXSPECAN_ATTR_SPUR_RANGE_ABSOLUTE_LIMIT_START) and RFMXSPECAN_ATTR_SPUR_RANGE_ABSOLUTE_LIMIT_STOP) attribute values as the two ends is considered as the mask. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE (1)|The two ends of the line are coupled to the value of the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_START attribute. |

||||
| :- | :- | :- |
|absoluteLimitStart|float64[]|Specifies the array of absolute power limits, in dBm, corresponding to the beginning of the frequency range. The value of this parameter is also set as the absolute power limit for the range when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE. Specify NULL if you do not want to set a value for this array.|
|absoluteLimitStop|float64[]|Specifies the array of absolute power limits, in dBm, corresponding to the end of the frequency range. This parameter is ignored when you set the **absoluteLimitMode** parameter to RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE. Specify NULL if you do not want to set a value for this array.|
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

# **RFmxSpecAn\_SpurCfgRangeRelativeAttenuationArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeRelativeAttenuationArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeAttenuation[], int32 numberOfElements); 
## **Purpose**
Specifies the attenuation, in dB, relative to the external attenuation.

**Supported devices**: PXIe-5665, PXIe-5668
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

# **RFmxSpecAn\_SpurCfgRangeNumberOfSpursToReportArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeNumberOfSpursToReportArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfSpursToReport[], int32 numberOfElements); 
## **Purpose**
Specifies the number of Spurs that the measurement must report in the frequency range.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|numberOfSpursToReport|int32[]|Specifies the array of number of Spurs that the measurement must report in the frequency range. Specify NULL if you do not want to set a value for this array.|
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

# **RFmxSpecAn\_SpurCfgRangePeakCriteriaArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangePeakCriteriaArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 threshold [], float64 excursion [], int32 numberOfElements ); 
## **Purpose**
Configures arrays of peak threshold and peak excursion criteria which a peak should meet to be classified as a spurious emission (Spur).

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|threshold|float64[]|Specifies the array of threshold levels, in dBm, above which the measurement detects spurs in the range.|
|excursion|float64[]|Specifies the array of peak excursion values, in dB, used to find the spurs in the spectrum. The signal should rise and fall by at least the peak excursion value, above the threshold, to be considered as a spur. |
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

# **RFmxSpecAn\_SpurCfgRangeDetectorArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeDetectorArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 detectorType[], int32 detectorPoints[], int32 numberOfElements);
## **Purpose**
Configures an array of the detector settings including detector type and the number of points to be detected.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|detectorType|int32[]|Specifies an array of the type of detector to be used.|
|detectorPoints|int32[]|Specifies an array of the number of points after the detector is applied.|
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

# **RFmxSpecAn\_SpurCfgRangeVBWFilterArray**
int32 \_\_stdcall RFmxSpecAn\_SpurCfgRangeVBWFilterArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 VBWAuto[], float64 VBW[], float64 VBWToRBWRatio[], int32 numberOfElements);
## **Purpose**
Configures an array of the VBW settings, including VBW Auto, VBW, and VBW to RBW ratio for the specified range.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|VBWAuto|int32[]|Specifies whether the VBW is expressed directly or computed based on VBW to RBW ratio. This value is expressed in Hz. |

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|Specify the video bandwidth in the **VBW** parameter. The **VBW to RBW Ratio** parameter is disregarded in this mode.|
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the Spur Range RBW attribute. The value of the Spur Range VBW attribute is disregarded in this mode. |

||||
| :- | :- | :- |
|VBW|float64[]|Specifies the video bandwidth when you set the **VBWAuto** parameter **false**. This value is expressed in Hz. |
|VBWToRBWRatio|float64[]|Specifies the VBW to RBW Ratio when you set the **VBWAuto** parameter to **True**. |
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

