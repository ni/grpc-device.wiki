# CHP Configuration Functions
  - [**RFmxSpecAn\_CHPCfgSpan**](#RFmxSpecAn_CHPCfgSpan)
  - [**RFmxSpecAn\_CHPCfgIntegrationBandwidth**](#RFmxSpecAn_CHPCfgIntegrationBandwidth)
  - [**RFmxSpecAn\_CHPCfgRRCFilter**](#RFmxSpecAn_CHPCfgRRCFilter)
  - [**RFmxSpecAn\_CHPCfgNumberOfCarriers**](#RFmxSpecAn_CHPCfgNumberOfCarriers)
  - [**RFmxSpecAn\_CHPCfgCarrierOffset**](#RFmxSpecAn_CHPCfgCarrierOffset)
  - [**RFmxSpecAn\_CHPValidateNoiseCalibrationData**](#RFmxSpecAn_CHPValidateNoiseCalibrationData)
  - [**RFmxSpecAn\_CHPCfgRBWFilter**](#RFmxSpecAn_CHPCfgRBWFilter)
  - [**RFmxSpecAn\_CHPCfgSweepTime**](#RFmxSpecAn_CHPCfgSweepTime)
  - [**RFmxSpecAn\_CHPCfgAveraging**](#RFmxSpecAn_CHPCfgAveraging)
  - [**RFmxSpecAn\_CHPCfgFFT**](#RFmxSpecAn_CHPCfgFFT)
# **RFmxSpecAn\_CHPCfgSpan**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgSpan (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 span); 
## **Purpose**
Configures the frequency range, in Hz, around the center frequency, to acquire for the CHP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|span|float64|Specifies the frequency range, in Hz, around the center frequency, to acquire for the measurement. |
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

# **RFmxSpecAn\_CHPCfgIntegrationBandwidth**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgIntegrationBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 integrationBandwidth); 
## **Purpose**
Configures the frequency range, in Hz, over which the measurement integrates the power. 

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string). |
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

# **RFmxSpecAn\_CHPCfgRRCFilter**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgRRCFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RRCFilterEnabled, float64 RRCAlpha); 
## **Purpose**
Configures the root raised cosine (RRC) filter to apply on the channel before measuring the channel power.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string). |
|RRCFilterEnabled|int32|Specifies whether to apply the root-raised-cosine (RRC) filter on the acquired carrier channel before measuring the carrier channel power. |

|RFMXSPECAN\_VAL\_CHP\_RRC\_FILTER\_ENABLED\_FALSE (0)|The measurement measures the channel power directly on the acquired channel. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RRC\_FILTER\_ENABLED\_TRUE (1)|The measurement applies the RRC filter on the acquired channel before measuring the channel power. |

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

# **RFmxSpecAn\_CHPCfgNumberOfCarriers**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgNumberOfCarriers (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfCarriers); 
## **Purpose**
Configures the number of carriers for a channel power (CHP) measurement.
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

# **RFmxSpecAn\_CHPCfgCarrierOffset**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgCarrierOffset (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 carrierFrequency); 
## **Purpose**
Configures the center frequency of the carrier, relative to the RF center frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|carrierFrequency|float64|Specifies the center frequency, in Hz, of the carrier, relative to the RF center frequency. |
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

# **RFmxSpecAn\_CHPValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxSpecAn\_CHPValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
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

# **RFmxSpecAn\_CHPCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the CHP) topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_FALSE. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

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

# **RFmxSpecAn\_CHPCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_CHP_RBW_FILTER_BANDWIDTH) attribute. |

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE. |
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

# **RFmxSpecAn\_CHPCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the channel power (CHP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum) topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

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

# **RFmxSpecAn\_CHPCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures window and FFT to obtain a spectrum for the channel power (CHP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum) topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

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

