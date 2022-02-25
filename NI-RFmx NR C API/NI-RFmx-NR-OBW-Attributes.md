# OBW Attributes
  - [**RFMXNR\_ATTR\_OBW\_MEASUREMENT\_ENABLED**](#RFMXNR_ATTR_OBW_MEASUREMENT_ENABLED)
  - [**Span**](#span)
    - [**RFMXNR\_ATTR\_OBW\_SPAN\_AUTO**](#RFMXNR_ATTR_OBW_SPAN_AUTO)
    - [**RFMXNR\_ATTR\_OBW\_SPAN**](#RFMXNR_ATTR_OBW_SPAN)
  - [**RBW Filter**](#rbw-filter)
    - [**RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXNR_ATTR_OBW_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH**](#RFMXNR_ATTR_OBW_RBW_FILTER_BANDWIDTH)
    - [**RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_TYPE**](#RFMXNR_ATTR_OBW_RBW_FILTER_TYPE)
  - [**Sweep Time**](#sweep-time)
    - [**RFMXNR\_ATTR\_OBW\_SWEEP\_TIME\_AUTO**](#RFMXNR_ATTR_OBW_SWEEP_TIME_AUTO)
    - [**RFMXNR\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL**](#RFMXNR_ATTR_OBW_SWEEP_TIME_INTERVAL)
  - [**Averaging**](#obw-averaging)
    - [**RFMXNR\_ATTR\_OBW\_AVERAGING\_ENABLED**](#RFMXNR_ATTR_OBW_AVERAGING_ENABLED)
    - [**RFMXNR\_ATTR\_OBW\_AVERAGING\_COUNT**](#RFMXNR_ATTR_OBW_AVERAGING_COUNT)
    - [**RFMXNR\_ATTR\_OBW\_AVERAGING\_TYPE**](#RFMXNR_ATTR_OBW_AVERAGING_TYPE)
  - [**FFT**](#fft)
    - [**RFMXNR\_ATTR\_OBW\_FFT\_WINDOW**](#RFMXNR_ATTR_OBW_FFT_WINDOW)
  - [**RFMXNR\_ATTR\_OBW\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXNR_ATTR_OBW_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXNR\_ATTR\_OBW\_ALL\_TRACES\_ENABLED**](#RFMXNR_ATTR_OBW_ALL_TRACES_ENABLED)
  - [**RFMXNR\_ATTR\_OBW\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXNR_ATTR_OBW_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#results)
    - [**Subblock**](#subblock)
      - [**RFMXNR\_ATTR\_OBW\_RESULTS\_OCCUPIED\_BANDWIDTH**](#RFMXNR_ATTR_OBW_RESULTS_OCCUPIED_BANDWIDTH)
      - [**RFMXNR\_ATTR\_OBW\_RESULTS\_ABSOLUTE\_POWER**](#RFMXNR_ATTR_OBW_RESULTS_ABSOLUTE_POWER)
      - [**RFMXNR\_ATTR\_OBW\_RESULTS\_START\_FREQUENCY**](#RFMXNR_ATTR_OBW_RESULTS_START_FREQUENCY)
      - [**RFMXNR\_ATTR\_OBW\_RESULTS\_STOP\_FREQUENCY**](#RFMXNR_ATTR_OBW_RESULTS_STOP_FREQUENCY)
# **RFMXNR\_ATTR\_OBW\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_OBWGetMeasurementEnabled<br>Set Function: RFmxNR\_OBWSetMeasurementEnabled|

# Span

# **RFMXNR\_ATTR\_OBW\_SPAN\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the frequency range of the spectrum used for the OBW measurement is auto computed or configured by the user.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_SPAN\_AUTO\_TRUE.<br><br>Get Function: RFmxNR\_OBWGetSpanAuto<br>Set Function: RFmxNR\_OBWSetSpanAuto|
|**Values:**||

|RFMXNR\_VAL\_OBW\_SPAN\_AUTO\_FALSE (0)|Indicates that the user-configured span is used. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_SPAN\_AUTO\_TRUE (1)|Indicates that the measurement will auto compute the span based on the configuration. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_OBW\_SPAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the frequency range around the subblock center frequency, which is used to find the Subblock Occupied Bandwidth. When RFMXNR\_ATTR\_OBW\_SPAN\_AUTO is set to RFMXNR\_VAL\_OBW\_SPAN\_AUTO\_FALSE, the configured span value is used by the measurement. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is 20 MHz.<br><br>Get Function: RFmxNR\_OBWGetSpan<br>Set Function: RFmxNR\_OBWSetSpan|

# RBW Filter

# **RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the RBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxNR\_OBWGetRBWFilterAutoBandwidth<br>Set Function: RFmxNR\_OBWSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the RBW filter used to sweep the acquired signal, when you set the RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXNR\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 kHz.<br><br>Get Function: RFmxNR\_OBWGetRBWFilterBandwidth<br>Set Function: RFmxNR\_OBWSetRBWFilterBandwidth|

# **RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital RBW filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxNR\_OBWGetRBWFilterType<br>Set Function: RFmxNR\_OBWSetRBWFilterType|
|**Values:**||

|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXNR\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# Sweep Time

# **RFMXNR\_ATTR\_OBW\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement sets the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxNR\_OBWGetSweepTimeAuto<br>Set Function: RFmxNR\_OBWSetSweepTimeAuto|
|**Values:**||

|RFMXNR\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXNR\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time internally. For DL, the sweep time is calculated based on the value of the RFMXNR\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH attribute, and for UL, it uses a sweep time of 1 ms. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXNR\_ATTR\_OBW\_SWEEP\_TIME\_AUTO attribute to RFMXNR\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxNR\_OBWGetSweepTimeInterval<br>Set Function: RFmxNR\_OBWSetSweepTimeInterval|

# OBW Averaging

# **RFMXNR\_ATTR\_OBW\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_OBWGetAveragingEnabled<br>Set Function: RFmxNR\_OBWSetAveragingEnabled|
|**Values:**||

|RFMXNR\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE (1)|The OBW measurement uses the value of the RFMXNR\_ATTR\_OBW\_AVERAGING\_COUNT attribute as the number of acquisitions over which the OBW measurement is averaged. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_OBW\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXNR\_ATTR\_OBW\_AVERAGING\_ENABLED attribute to RFMXNR\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_OBWGetAveragingCount<br>Set Function: RFmxNR\_OBWSetAveragingCount|

# **RFMXNR\_ATTR\_OBW\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxNR\_OBWGetAveragingType<br>Set Function: RFmxNR\_OBWSetAveragingType|
|**Values:**||

|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXNR\_VAL\_OBW\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# FFT

# **RFMXNR\_ATTR\_OBW\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to be used to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxNR\_OBWGetFFTWindow<br>Set Function: RFmxNR\_OBWSetFFTWindow|
|**Values:**||

|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_NONE (0)|No spectral leakage. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_FLAT\_TOP (1)|Spectral leakage is reduced using flat top window type. |
|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_HANNING (2)|Spectral leakage is reduced using Hanning window type. |
|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_HAMMING (3)|Spectral leakage is reduced using Hamming window type. |
|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_GAUSSIAN (4)|Spectral leakage is reduced using Gaussian window type. |
|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN (5)|Spectral leakage is reduced using Blackman window type. |
|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Spectral leakage is reduced using Blackman-Harris window type. |
|RFMXNR\_VAL\_OBW\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Spectral leakage is reduced using Kaiser-Bessel window type. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_OBW\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of frequency bins in the spectrum used by the measurement is corrected for external attenuation at RF center frequency or corrected for external attenuation at individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxNR\_OBWGetAmplitudeCorrectionType<br>Set Function: RFmxNR\_OBWSetAmplitudeCorrectionType|
|**Values:**||

|RFMXNR\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXNR\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_OBW\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_OBWGetAllTracesEnabled<br>Set Function: RFmxNR\_OBWSetAllTracesEnabled|

# **RFMXNR\_ATTR\_OBW\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the OBW measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_OBWGetNumberOfAnalysisThreads<br>Set Function: RFmxNR\_OBWSetNumberOfAnalysisThreads|

# Results

# Subblock

# **RFMXNR\_ATTR\_OBW\_RESULTS\_OCCUPIED\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the bandwidthÂ that occupies the specified percentage of the total power of the signal. This value is expressed in Hz. The occupied bandwidth is calculated using the following equation:<br><br>Occupied bandwidth = Stop frequency - Start frequency<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_OBWGetResultsOccupiedBandwidth|

# **RFMXNR\_ATTR\_OBW\_RESULTS\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the total power measured in the spectrum acquired by the measurement. This value is expressed in dBm.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_OBWGetResultsAbsolutePower|

# **RFMXNR\_ATTR\_OBW\_RESULTS\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the start frequency of the occupied bandwidth of carrier/subblock. This value is expressed in Hz. The occupied bandwidth is calculated using the following equation:<br><br>Occupied bandwidth = Stop frequency - Start frequency<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_OBWGetResultsStartFrequency|

# **RFMXNR\_ATTR\_OBW\_RESULTS\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the stop frequency of the occupied bandwidth of carrier/subblock. This value is expressed in Hz. Occupied bandwidth is calculated using the following equation:<br><br>Occupied bandwidth = Stop frequency - Start frequency<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_OBWGetResultsStopFrequency|

