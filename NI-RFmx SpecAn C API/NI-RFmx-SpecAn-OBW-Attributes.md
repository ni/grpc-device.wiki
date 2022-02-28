# OBW Attributes
  - [**RFMXSPECAN\_ATTR\_OBW\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_OBW_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_OBW\_SPAN**](#RFMXSPECAN_ATTR_OBW_SPAN)
  - [**RFMXSPECAN\_ATTR\_OBW\_BANDWIDTH\_PERCENTAGE**](#RFMXSPECAN_ATTR_OBW_BANDWIDTH_PERCENTAGE)
  - [**RFMXSPECAN\_ATTR\_OBW\_POWER\_UNITS**](#RFMXSPECAN_ATTR_OBW_POWER_UNITS)
  - [**RBW Filter**](#obw-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_OBW_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_OBW_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_OBW_RBW_FILTER_TYPE)
    - [**RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**](#RFMXSPECAN_ATTR_OBW_RBW_FILTER_BANDWIDTH_DEFINITION)
  - [**Sweep Time**](#obw-sweep-time)
    - [**RFMXSPECAN\_ATTR\_OBW\_SWEEP\_TIME\_AUTO**](#RFMXSPECAN_ATTR_OBW_SWEEP_TIME_AUTO)
    - [**RFMXSPECAN\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL**](#RFMXSPECAN_ATTR_OBW_SWEEP_TIME_INTERVAL)
  - [**Averaging**](#obw-averaging)
    - [**RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_OBW_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_OBW_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_OBW_AVERAGING_TYPE)
  - [**FFT**](#obw-fft)
    - [**RFMXSPECAN\_ATTR\_OBW\_FFT\_WINDOW**](#RFMXSPECAN_ATTR_OBW_FFT_WINDOW)
    - [**RFMXSPECAN\_ATTR\_OBW\_FFT\_PADDING**](#RFMXSPECAN_ATTR_OBW_FFT_PADDING)
  - [**RFMXSPECAN\_ATTR\_OBW\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_OBW_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXSPECAN\_ATTR\_OBW\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_OBW_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_OBW\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_OBW_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#obw-results)
    - [**RFMXSPECAN\_ATTR\_OBW\_RESULTS\_OCCUPIED\_BANDWIDTH**](#RFMXSPECAN_ATTR_OBW_RESULTS_OCCUPIED_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_OBW\_RESULTS\_AVERAGE\_POWER**](#RFMXSPECAN_ATTR_OBW_RESULTS_AVERAGE_POWER)
    - [**RFMXSPECAN\_ATTR\_OBW\_RESULTS\_START\_FREQUENCY**](#RFMXSPECAN_ATTR_OBW_RESULTS_START_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_OBW\_RESULTS\_STOP\_FREQUENCY**](#RFMXSPECAN_ATTR_OBW_RESULTS_STOP_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_OBW\_RESULTS\_FREQUENCY\_RESOLUTION**](#RFMXSPECAN_ATTR_OBW_RESULTS_FREQUENCY_RESOLUTION)
# **RFMXSPECAN\_ATTR\_OBW\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_OBWGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_OBWSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_OBW\_SPAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency range around the center frequency, to acquire for the measurement. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_OBWGetSpan<br>Set Function: RFmxSpecAn\_OBWSetSpan|

# **RFMXSPECAN\_ATTR\_OBW\_BANDWIDTH\_PERCENTAGE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the percentage of the total power that is contained in the OBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 99%.<br><br>Get Function: RFmxSpecAn\_OBWGetBandwidthPercentage<br>Set Function: RFmxSpecAn\_OBWSetBandwidthPercentage|

# **RFMXSPECAN\_ATTR\_OBW\_POWER\_UNITS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the units for the absolute power.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM\_PER\_HZ.<br><br>Get Function: RFmxSpecAn\_OBWGetPowerUnits<br>Set Function: RFmxSpecAn\_OBWSetPowerUnits|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |

|||
| :- | :- |

# OBW RBW Filter

# **RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the resolution bandwidth (RBW).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_OBWGetRBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_OBWSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to sweep the acquired signal, when you set the RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 kHz.<br><br>Get Function: RFmxSpecAn\_OBWGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_OBWSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxSpecAn\_OBWGetRBWFilterType<br>Set Function: RFmxSpecAn\_OBWSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the bandwidth definition that you use to specify the value of the RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB.<br><br>Get Function: RFmxSpecAn\_OBWGetRBWFilterBandwidthDefinition<br>Set Function: RFmxSpecAn\_OBWSetRBWFilterBandwidthDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB (0)|Defines the RBW in terms of the 3 dB bandwidth of the RBW filter. When you set the RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_TYPE attribute to RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED, RBW is the 3 dB bandwidth of the window specified by the RFMXSPECAN\_ATTR\_OBW\_FFT\_WINDOW attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_BIN\_WIDTH (2)|Defines the RBW in terms of the spectrum bin width computed using an FFT when you set the RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_TYPE attribute to FFT Based. |

|||
| :- | :- |

# OBW Sweep Time

# **RFMXSPECAN\_ATTR\_OBW\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_OBWGetSweepTimeAuto<br>Set Function: RFmxSpecAn\_OBWSetSweepTimeAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXSPECAN\_ATTR\_OBW\_SWEEP\_TIME\_AUTO attribute to RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_OBWGetSweepTimeInterval<br>Set Function: RFmxSpecAn\_OBWSetSweepTimeInterval|

# OBW Averaging

# **RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_OBWGetAveragingEnabled<br>Set Function: RFmxSpecAn\_OBWSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE (1)|The OBW measurement uses the RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_COUNT attribute as the number of acquisitions over which the OBW measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_OBWGetAveragingCount<br>Set Function: RFmxSpecAn\_OBWSetAveragingCount|

# **RFMXSPECAN\_ATTR\_OBW\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxSpecAn\_OBWGetAveragingType<br>Set Function: RFmxSpecAn\_OBWSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# OBW FFT

# **RFMXSPECAN\_ATTR\_OBW\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to use to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxSpecAn\_OBWGetFFTWindow<br>Set Function: RFmxSpecAn\_OBWSetFFTWindow|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_OBW\_FFT\_PADDING**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the factor by which the time-domain waveform is zero-padded before fast Fourier transform (FFT). The FFT size is given by the following formula: <br><br>waveform size \* padding <br><br>This attribute is used only when the acquisition span is less than the device instantaneous bandwidth of the device.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxSpecAn\_OBWGetFFTPadding<br>Set Function: RFmxSpecAn\_OBWSetFFTPadding|

# **RFMXSPECAN\_ATTR\_OBW\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in the measurement, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxSpecAn\_OBWGetAmplitudeCorrectionType<br>Set Function: RFmxSpecAn\_OBWSetAmplitudeCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_OBW\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the OBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_OBWGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_OBWSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_OBW\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the OBW measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_OBWGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_OBWSetNumberOfAnalysisThreads|

# OBW Results

# **RFMXSPECAN\_ATTR\_OBW\_RESULTS\_OCCUPIED\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the bandwidthÂ that occupies the percentage of the total power of the signal that you specify in the RFMXSPECAN\_ATTR\_OBW\_BANDWIDTH\_PERCENTAGE attribute. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_OBWGetResultsOccupiedBandwidth|

# **RFMXSPECAN\_ATTR\_OBW\_RESULTS\_AVERAGE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the total integrated power, in dBm, of the averaged spectrum acquired by the OBW measurement when you set the RFMXSPECAN\_ATTR\_OBW\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM. The RFMXSPECAN\_ATTR\_OBW\_RESULTS\_AVERAGE\_POWER attribute returns the power spectral density, in dBm/Hz, when you set the RFMXSPECAN\_ATTR\_OBW\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM\_PER\_HZ.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_OBWGetResultsAveragePower|

# **RFMXSPECAN\_ATTR\_OBW\_RESULTS\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the start frequency of the OBW. This value is expressed in Hz.<br><br>The OBW is calculated using the following formula: OBW = stop frequency - start frequency <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_OBWGetResultsStartFrequency|

# **RFMXSPECAN\_ATTR\_OBW\_RESULTS\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the stop frequency of the OBW. This value is expressed in Hz.<br><br>The OBW is calculated using the following formula: OBW = stop frequency - start frequency <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_OBWGetResultsStopFrequency|

# **RFMXSPECAN\_ATTR\_OBW\_RESULTS\_FREQUENCY\_RESOLUTION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency bin spacing of the spectrum acquired by the OBW measurement. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_OBWGetResultsFrequencyResolution|

