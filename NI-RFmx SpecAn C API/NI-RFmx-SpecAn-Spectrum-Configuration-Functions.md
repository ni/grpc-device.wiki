# Spectrum Configuration Functions
  - [**RFmxSpecAn\_SpectrumCfgSpan**](#RFmxSpecAn_SpectrumCfgSpan)
  - [**RFmxSpecAn\_SpectrumCfgFrequencyStartStop**](#RFmxSpecAn_SpectrumCfgFrequencyStartStop)
  - [**RFmxSpecAn\_SpectrumCfgPowerUnits**](#RFmxSpecAn_SpectrumCfgPowerUnits)
  - [**RFmxSpecAn\_SpectrumCfgRBWFilter**](#RFmxSpecAn_SpectrumCfgRBWFilter)
  - [**RFmxSpecAn\_SpectrumCfgSweepTime**](#RFmxSpecAn_SpectrumCfgSweepTime)
  - [**RFmxSpecAn\_SpectrumCfgAveraging**](#RFmxSpecAn_SpectrumCfgAveraging)
  - [**RFmxSpecAn\_SpectrumCfgFFT**](#RFmxSpecAn_SpectrumCfgFFT)
  - [**RFmxSpecAn\_SpectrumCfgNoiseCompensationEnabled**](#RFmxSpecAn_SpectrumCfgNoiseCompensationEnabled)
  - [**RFmxSpecAn\_SpectrumCfgDetector**](#RFmxSpecAn_SpectrumCfgDetector)
  - [**RFmxSpecAn\_SpectrumCfgVBWFilter**](#RFmxSpecAn_SpectrumCfgVBWFilter)
  - [**RFmxSpecAn\_SpectrumValidateNoiseCalibrationData**](#RFmxSpecAn_SpectrumValidateNoiseCalibrationData)
# **RFmxSpecAn\_SpectrumCfgSpan**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgSpan (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 span); 
## **Purpose**
Configures the frequency range, in hertz (Hz), around the center frequency, to acquire for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|span|float64|Specifies the frequency range, in hertz (Hz), around the center frequency, to acquire for the measurement.|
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

# **RFmxSpecAn\_SpectrumCfgFrequencyStartStop**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgFrequencyStartStop (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency, float64 stopFrequency); 
## **Purpose**
Configures the start frequency and stop frequency for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|startFrequency|float64|Specifies the start frequency, in hertz (Hz), for the spectrum measurement.|
|stopFrequency|float64|Specifies the stop frequency, in Hz, for the spectrum measurement.|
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

# **RFmxSpecAn\_SpectrumCfgPowerUnits**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 spectrumPowerUnits); 
## **Purpose**
Configures the units for the absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|spectrumPowerUnits|int32|Specifies the units for the absolute power. |

|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBW (2)|The absolute powers are reported in dBW. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBV (3)|The absolute powers are reported in dBV. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBMV (4)|The absolute powers are reported in dBmV. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBUV (5)|The absolute powers are reported in dBuV. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_WATTS (6)|The absolute powers are reported in W. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_VOLTS (7)|The absolute powers are reported in volts. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_VOLTS\_SQUARED (8)|The absolute powers are reported in volts2. |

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

# **RFmxSpecAn\_SpectrumCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the Spectrum) topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in hertz (Hz), of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_FALSE. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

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

# **RFmxSpecAn\_SpectrumCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_SPECTRUM_RBW_FILTER_BANDWIDTH) attribute. |

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_FALSE.|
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

# **RFmxSpecAn\_SpectrumCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum) topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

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

# **RFmxSpecAn\_SpectrumCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures window and FFT to obtain a spectrum for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum) topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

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

# **RFmxSpecAn\_SpectrumCfgNoiseCompensationEnabled**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgNoiseCompensationEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseCompensationEnabled);
## **Purpose**
Configures compensation of the spectrum for the inherent noise floor of the signal analyzer. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|noiseCompensationEnabled|int32|<p>Specifies whether to enable compensation of the channel powers for the inherent noise floor of the signal analyzer. </p><p>**Supported Devices:** PXIe-5663/5665/5668, PXIe-5830/5831/5832</p>|

|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables compensation of the spectrum for the noise floor of the signal analyzer. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables compensation of the spectrum for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the Spectrum measurement and cached for future use. If signal analyzer or measurement parameters change, noise floors are measured again. |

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

# **RFmxSpecAn\_SpectrumCfgDetector**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgDetector (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 detectorType, int32 detectorPoints);
## **Purpose**
Configures the detector settings, including detector type and the number of points to be detected.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|detectorType|int32|Specifies the type of detector to be used. |

|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NONE (0) |The detector is disabled.|
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_SAMPLE (1) |The central point in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NORMAL (2) |The maximum and minimum values of the samples are detected in alternate buckets.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_PEAK (3) |The maximum value of the samples in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NEGATIVE\_PEAK (4) |The minimum value of the samples in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_RMS (5) |The average RMS of all the samples in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_VOLTAGE (6) |The average voltage of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_LOG (7) |The average log of all the samples in the bucket is detected.|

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

# **RFmxSpecAn\_SpectrumCfgVBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgVBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 VBWAuto, float64 VBW, float64 VBWToRBWRatio);
## **Purpose**
Configures the VBW settings including VBW Auto, VBW(Hz) and VBW to RBW ratio.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|VBWAuto|int32|Specifies whether the VBW is expressed directly or computed based on VBW to RBW ratio. This value is expressed in Hz. |

|RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_False (0) |Specify the video bandwidth in the **VBW** parameter. The **VBWToRBWRatio** parameter is disregarded in this mode.|
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_True (1) |Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute. The value of the **VBW** parameter is disregarded in this mode.|

||||
| :- | :- | :- |
|VBW|float64|Specifies the video bandwidth when you set the **VBWAuto** parameter RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_False. This value is expressed in Hz. |
|VBWToRBWRatio|float64|Specifies the VBW to RBW Ratio when you set the **VBWAuto** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_True. |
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

# **RFmxSpecAn\_SpectrumValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxSpecAn\_SpectrumValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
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

