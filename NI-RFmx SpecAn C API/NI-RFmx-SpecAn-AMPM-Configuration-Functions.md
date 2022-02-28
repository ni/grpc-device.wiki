# AMPM Configuration Functions
  - [**RFmxSpecAn\_AMPMCfgMeasurementInterval**](#RFmxSpecAn_AMPMCfgMeasurementInterval)
  - [**RFmxSpecAn\_AMPMCfgMeasurementSampleRate**](#RFmxSpecAn_AMPMCfgMeasurementSampleRate)
  - [**RFmxSpecAn\_AMPMCfgSynchronizationMethod**](#RFmxSpecAn_AMPMCfgSynchronizationMethod)
  - [**RFmxSpecAn\_AMPMCfgDUTAverageInputPower**](#RFmxSpecAn_AMPMCfgDUTAverageInputPower)
  - [**RFmxSpecAn\_AMPMCfgReferenceWaveform**](#RFmxSpecAn_AMPMCfgReferenceWaveform)
  - [**RFmxSpecAn\_AMPMCfgReferenceWaveformSplit**](#RFmxSpecAn_AMPMCfgReferenceWaveformSplit)
  - [**RFmxSpecAn\_AMPMCfgReferencePowerType**](#RFmxSpecAn_AMPMCfgReferencePowerType)
  - [**RFmxSpecAn\_AMPMCfgAMToAMCurveFit**](#RFmxSpecAn_AMPMCfgAMToAMCurveFit)
  - [**RFmxSpecAn\_AMPMCfgAMToPMCurveFit**](#RFmxSpecAn_AMPMCfgAMToPMCurveFit)
  - [**RFmxSpecAn\_AMPMCfgThreshold**](#RFmxSpecAn_AMPMCfgThreshold)
  - [**RFmxSpecAn\_AMPMCfgAveraging**](#RFmxSpecAn_AMPMCfgAveraging)
  - [**RFmxSpecAn\_AMPMCfgCompressionPoints**](#RFmxSpecAn_AMPMCfgCompressionPoints)
# **RFmxSpecAn\_AMPMCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|measurementInterval|float64|Specifies the duration, in seconds, of the reference waveform considered for the AMPM measurement. When the reference waveform contains an idle duration, the AMPM measurement neglects the idle samples in the reference waveform leading up to the start of the first active portion of the reference waveform.|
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

# **RFmxSpecAn\_AMPMCfgMeasurementSampleRate**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgMeasurementSampleRate (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sampleRateMode, float64 sampleRate); 
## **Purpose**
Configures the acquisition sample rate, in samples per second (S/s), for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|sampleRateMode|int32|Specifies whether the acquisition sample rate is based on the reference waveform.|

|RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER (0)|The acquisition sample rate is defined by the value of the **sampleRate** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM (1)|The acquisition sample rate is set to match the sample rate of the reference waveform. |

||||
| :- | :- | :- |
|sampleRate|float64|Specifies the acquisition sample rate, in S/s, when you set the **sampleRateMode** parameter to RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER.|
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

# **RFmxSpecAn\_AMPMCfgSynchronizationMethod**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgSynchronizationMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 synchronizationMethod); 
## **Purpose**
Configures the synchronization method used to synchronize the reference waveform and acquired waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|synchronizationMethod|int32|Specifies the method used for synchronization of acquired waveform with reference waveform.|

|RFMXSPECAN\_VAL\_AMPM\_SYNCHRONIZATION\_METHOD\_DIRECT (0)|Synchronizes the acquired and reference waveforms assuming that sample rate is sufficient to prevent aliasing in intermediate operations. This method is recommended when the measurement sampling rate is high. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SYNCHRONIZATION\_METHOD\_ALIAS\_PROTECTED (1)|Synchronizes the acquired and reference waveforms while ascertaining that intermediate operations are not impacted by aliasing. This method is recommended for non-contiguous carriers separated by a large gap, and/or when the measurement sampling rate is low. Refer to AMPM concept help for more information. |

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

# **RFmxSpecAn\_AMPMCfgDUTAverageInputPower**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgDUTAverageInputPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 DUTAverageInputPower); 
## **Purpose**
Configures the average power, in dBm, of the signal at the device under test (DUT) input port.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|DUTAverageInputPower|float64|Specifies the average power, in dBm, of the signal at the DUT input port.|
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

# **RFmxSpecAn\_AMPMCfgReferenceWaveform**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgReferenceWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, NIComplexSingle referenceWaveform[], int32 arraySize, int32 idleDurationPresent, int32 signalType); 
## **Purpose**
Configures the reference waveform and its properties for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|x0|float64|Specifies the start time, in seconds.|
|dx|float64|Specifies the sample duration, in seconds.|
|referenceWaveform|NIComplexSingle[]|Specifies the complex baseband samples, in volts.|
|arraySize|int32|Specifies the size of the **referenceWaveform** array.|
|idleDurationPresent|int32|Specifies whether the reference waveform contains an idle duration. |

|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The reference waveform does not contain an idle duration. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The reference waveform contains an idle duration. |

||||
| :- | :- | :- |
|signalType|int32|Specifies whether the reference waveform is a modulated signal or tones. |

|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal of one or more tones. |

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

# **RFmxSpecAn\_AMPMCfgReferenceWaveformSplit**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgReferenceWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, float32 I[], float32 Q[], int32 arraySize, int32 idleDurationPresent, int32 signalType);
## **Purpose**
Configures the reference waveform and its attributes for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|x0|float64|Specifies the start time, in seconds.|
|dx|float64|Specifies the sample duration, in seconds.|
|I|float32[]|Specifies the real part of complex baseband samples, in volts.|
|Q|float32[]|Specifies the imaginary part of complex baseband samples, in volts.|
|arraySize|int32|Specifies the size of I and Q array. |
|idleDurationPresent|int32|Specifies whether the reference waveform contains an idle duration. |

|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The reference waveform does not contain an idle duration. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The reference waveform contains an idle duration. |

||||
| :- | :- | :- |
|signalType|int32|Specifies whether the reference waveform is a modulated signal or tones. |

|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal of one or more tones. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgReferencePowerType**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgReferencePowerType" (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 referencePowerType); 
## **Purpose**
Configures reference power used for AM to AM and AM to PM traces.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies the reference power used for AM to AM and AM to PM traces. The default value is **Input**.|

|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_POWER\_TYPE\_INPUT (0)|The instantaneous powers at the input port of device under test (DUT) forms the x-axis of AM to AM and AM to PM traces. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_POWER\_TYPE\_OUTPUT (1)|The instantaneous powers at the output port of DUT forms the x-axis of AM to AM and AM to PM traces. |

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

# **RFmxSpecAn\_AMPMCfgAMToAMCurveFit**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgAMToAMCurveFit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 AMToAMCurveFitOrder, int32 AMToAMCurveFitType); 
## **Purpose**
Configures the degree of the polynomial and the cost-function for approximating the measured AM-to-AM response of the device under test (DUT). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|AMToAMCurveFitOrder|int32|Specifies the degree of the polynomial used to approximate the AM-to-AM characteristic of the device under test. |
|AMToAMCurveFitType|int32|Specifies the polynomial approximation cost-function of the device under test AM-to-AM characteristic. |

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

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

# **RFmxSpecAn\_AMPMCfgAMToPMCurveFit**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgAMToPMCurveFit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 AMToPMCurveFitOrder, int32 AMToPMCurveFitType); 
## **Purpose**
Configures the degree of the polynomial and the cost-function, for approximating the measured AM-to-PM response of the device under test (DUT). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|AMToPMCurveFitOrder|int32|Specifies the degree of the polynomial used to approximate the AM-to-PM characteristic of the device under test. |
|AMToPMCurveFitType|int32|Specifies the polynomial approximation cost-function of the device under test AM-to-PM characteristic. |

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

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

# **RFmxSpecAn\_AMPMCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the AMPM measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to use for the measurement. |

|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

||||
| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold of the acquired samples is relative to the peak power, in dB. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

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

# **RFmxSpecAn\_AMPMCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount); 
## **Purpose**
Configures averaging for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement.|

|RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_TRUE.|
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

# **RFmxSpecAn\_AMPMCfgCompressionPoints**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgCompressionPoints( niRFmxInstrHandle instrumentHandle, char selectorString[], int32 compressionPointEnabled, float64 compressionLevel[], int32 arraySize ); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the AMPM measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|compressionPointEnabled|int32|Enables computation of compression points corresponding to the compression levels specified by the **Compression Level** parameter.|
|compressionLevel|float64[]|Specifies the compression levels for which the compression points are computed when the **Compression Point Enabled** parameter is set to **True**. This value is expressed in dB. |
|arraySize|int32|Specifies the size of the array. |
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

