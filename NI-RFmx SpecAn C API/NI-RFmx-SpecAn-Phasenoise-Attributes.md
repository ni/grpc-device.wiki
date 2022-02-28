# Phasenoise Attributes
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_PHASENOISE_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION**](#RFMXSPECAN_ATTR_PHASENOISE_RANGE_DEFINITION)
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_START\_FREQUENCY**](#RFMXSPECAN_ATTR_PHASENOISE_START_FREQUENCY)
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_STOP\_FREQUENCY**](#RFMXSPECAN_ATTR_PHASENOISE_STOP_FREQUENCY)
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RBW\_PERCENTAGE**](#RFMXSPECAN_ATTR_PHASENOISE_RBW_PERCENTAGE)
  - [**Range**](#phasenoise-range)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_NUMBER\_OF\_RANGES**](#RFMXSPECAN_ATTR_PHASENOISE_NUMBER_OF_RANGES)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_START\_FREQUENCY**](#RFMXSPECAN_ATTR_PHASENOISE_RANGE_START_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_STOP\_FREQUENCY**](#RFMXSPECAN_ATTR_PHASENOISE_RANGE_STOP_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_RBW\_PERCENTAGE**](#RFMXSPECAN_ATTR_PHASENOISE_RANGE_RBW_PERCENTAGE)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_PHASENOISE_RANGE_AVERAGING_COUNT)
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_AVERAGING\_MULTIPLIER**](#RFMXSPECAN_ATTR_PHASENOISE_AVERAGING_MULTIPLIER)
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_FFT\_WINDOW**](#RFMXSPECAN_ATTR_PHASENOISE_FFT_WINDOW)
  - [**Smoothing**](#phasenoise-smoothing)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_SMOOTHING\_TYPE**](#RFMXSPECAN_ATTR_PHASENOISE_SMOOTHING_TYPE)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_SMOOTHING\_PERCENTAGE**](#RFMXSPECAN_ATTR_PHASENOISE_SMOOTHING_PERCENTAGE)
  - [**Spot Noise**](#phasenoise-spot-noise)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_SPOT\_NOISE\_FREQUENCY\_LIST**](#RFMXSPECAN_ATTR_PHASENOISE_SPOT_NOISE_FREQUENCY_LIST)
  - [**Integrated Noise**](#phasenoise-integrated-noise)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION**](#RFMXSPECAN_ATTR_PHASENOISE_INTEGRATED_NOISE_RANGE_DEFINITION)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_START\_FREQUENCY**](#RFMXSPECAN_ATTR_PHASENOISE_INTEGRATED_NOISE_START_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_STOP\_FREQUENCY**](#RFMXSPECAN_ATTR_PHASENOISE_INTEGRATED_NOISE_STOP_FREQUENCY)
  - [**Spur Removal**](#phasenoise-spur-removal)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED**](#RFMXSPECAN_ATTR_PHASENOISE_SPUR_REMOVAL_ENABLED)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_SPUR\_REMOVAL\_PEAK\_EXCURSION**](#RFMXSPECAN_ATTR_PHASENOISE_SPUR_REMOVAL_PEAK_EXCURSION)
  - [**Cancellation**](#cancellation)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_CANCELLATION\_ENABLED**](#RFMXSPECAN_ATTR_PHASENOISE_CANCELLATION_ENABLED)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_CANCELLATION\_THRESHOLD**](#RFMXSPECAN_ATTR_PHASENOISE_CANCELLATION_THRESHOLD)
  - [**RFMXSPECAN\_ATTR\_PHASENOISE\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_PHASENOISE_ALL_TRACES_ENABLED)
  - [**Results**](#phasenoise-results)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_CARRIER\_POWER**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_CARRIER_POWER)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_CARRIER\_FREQUENCY**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_CARRIER_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_SPOT\_PHASE\_NOISE**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_SPOT_PHASE_NOISE)
    - [**Integrated Noise**](#phasenoise-results-integrated-noise)
      - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_PHASE\_NOISE**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_INTEGRATED_PHASE_NOISE)
      - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_RESIDUAL\_PM\_IN\_RADIAN**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_INTEGRATED_NOISE_RESIDUAL_PM_IN_RADIAN)
      - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_RESIDUAL\_PM\_IN\_DEGREE**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_INTEGRATED_NOISE_RESIDUAL_PM_IN_DEGREE)
      - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_RESIDUAL\_FM**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_INTEGRATED_NOISE_RESIDUAL_FM)
      - [**RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_JITTER**](#RFMXSPECAN_ATTR_PHASENOISE_RESULTS_INTEGRATED_NOISE_JITTER)
# **RFMXSPECAN\_ATTR\_PHASENOISE\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the phase noise measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_PhaseNoiseSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies how the measurement computes offset subranges.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetRangeDefinition<br>Set Function: RFmxSpecAn\_PhaseNoiseSetRangeDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL (0)|Specify the offset sub-ranges used for the measurement. Use the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_START\_FREQUENCY attribute and the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_STOP\_FREQUENCY attribute to configure single or multiple range start and range stop frequencies. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO (1)|Measurement computes offset sub-ranges by dividing the user configured offset range into multiple decade sub-ranges. The range is specified by the RFMXSPECAN\_ATTR\_PHASENOISE\_START\_FREQUENCY and the RFMXSPECAN\_ATTR\_PHASENOISE\_STOP\_FREQUENCY attributes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PHASENOISE\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the start frequency of the offset frequency range when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1000.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetStartFrequency<br>Set Function: RFmxSpecAn\_PhaseNoiseSetStartFrequency|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the stop frequency of the offset frequency range when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1E+06.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetStopFrequency<br>Set Function: RFmxSpecAn\_PhaseNoiseSetStopFrequency|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RBW\_PERCENTAGE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the RBW as a percentage of the start frequency of each subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetRBWPercentage<br>Set Function: RFmxSpecAn\_PhaseNoiseSetRBWPercentage|

# Phasenoise Range

# **RFMXSPECAN\_ATTR\_PHASENOISE\_NUMBER\_OF\_RANGES**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of manual ranges.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetNumberOfRanges<br>Set Function: RFmxSpecAn\_PhaseNoiseSetNumberOfRanges|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the start frequency for the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL.<br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1000.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetRangeStartFrequency<br>Set Function: RFmxSpecAn\_PhaseNoiseSetRangeStartFrequency|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the stop frequency for the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL.<br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1E+06.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetRangeStopFrequency<br>Set Function: RFmxSpecAn\_PhaseNoiseSetRangeStopFrequency|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_RBW\_PERCENTAGE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the RBW as a percentage of the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_START\_FREQUENCY attribute of the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL.<br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetRangeRBWPercentage<br>Set Function: RFmxSpecAn\_PhaseNoiseSetRangeRBWPercentage|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging count for the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL.<br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetRangeAveragingCount<br>Set Function: RFmxSpecAn\_PhaseNoiseSetRangeAveragingCount|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_AVERAGING\_MULTIPLIER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the factor by which you increase the averaging count for each range. This setting applies to both Auto and Manual range definitions.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetAveragingMultiplier<br>Set Function: RFmxSpecAn\_PhaseNoiseSetAveragingMultiplier|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT window to use.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_HAMMING.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetFFTWindow<br>Set Function: RFmxSpecAn\_PhaseNoiseSetFFTWindow|
|**Values:**||

|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_PHASENOISE\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

|||
| :- | :- |

# Phasenoise Smoothing

# **RFMXSPECAN\_ATTR\_PHASENOISE\_SMOOTHING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the smoothing type used to smoothen the measured log plot trace.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_LOGARITHMIC.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetSmoothingType<br>Set Function: RFmxSpecAn\_PhaseNoiseSetSmoothingType|
|**Values:**||

|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_NONE (0)|Smoothing is disabled. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_LINEAR (1)|Performs linear moving average filtering on the measured phase noise log plot trace. |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_LOGARITHMIC (2)|Performs logarithmic moving average filtering on the measured phase noise log plot trace. |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_MEDIAN (3)|Performs moving median filtering on the measured phase noise log plot trace. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PHASENOISE\_SMOOTHING\_PERCENTAGE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the number of trace points to use in the moving average filter as a percentage of total number of points in the log plot trace.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 2.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetSmoothingPercentage<br>Set Function: RFmxSpecAn\_PhaseNoiseSetSmoothingPercentage|

# Phasenoise Spot Noise

# **RFMXSPECAN\_ATTR\_PHASENOISE\_SPOT\_NOISE\_FREQUENCY\_LIST**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of offset frequencies at which the phase noise is measured using the smoothed log plot trace.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetSpotNoiseFrequencyList<br>Set Function: RFmxSpecAn\_PhaseNoiseSetSpotNoiseFrequencyList|

# Phasenoise Integrated Noise

# **RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the frequency range for integrated noise measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION\_MEASUREMENT.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetIntegratedNoiseRangeDefinition<br>Set Function: RFmxSpecAn\_PhaseNoiseSetIntegratedNoiseRangeDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION\_NONE (0)|Integrated noise measurement is not computed. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION\_MEASUREMENT (1)|The complete log plot frequency range, considered as a single range, is used for computing integrated measurements. |
|RFMXSPECAN\_VAL\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION\_CUSTOM (2)|The measurement range(s) specified by RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_START\_FREQUENCY attribute and the RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_STOP\_FREQUENCY attribute is used for computing integrated measurements. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_START\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the start frequencies for integrated noise measurement when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION\_CUSTOM.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetIntegratedNoiseStartFrequency<br>Set Function: RFmxSpecAn\_PhaseNoiseSetIntegratedNoiseStartFrequency|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_STOP\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the stop frequencies for integrated noise measurement when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_INTEGRATED\_NOISE\_RANGE\_DEFINITION\_CUSTOM.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetIntegratedNoiseStopFrequency<br>Set Function: RFmxSpecAn\_PhaseNoiseSetIntegratedNoiseStopFrequency|

# Phasenoise Spur Removal

# **RFMXSPECAN\_ATTR\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to remove spurs from the log plot trace.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetSpurRemovalEnabled<br>Set Function: RFmxSpecAn\_PhaseNoiseSetSpurRemovalEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED\_FALSE (0)|Disables spur removal on the log plot trace. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED\_TRUE (1)|Enables spur removal on the log plot trace. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PHASENOISE\_SPUR\_REMOVAL\_PEAK\_EXCURSION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the peak excursion to be used when spur detection is performed. <br><br>Refer to the Phase Noise topic for more information on spur removal.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 6.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetSpurRemovalPeakExcursion<br>Set Function: RFmxSpecAn\_PhaseNoiseSetSpurRemovalPeakExcursion|

# Cancellation

# **RFMXSPECAN\_ATTR\_PHASENOISE\_CANCELLATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable or disable the phase noise cancellation. <br><br>Refer to the Phase Noise topic for more information on phase noise cancellation.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PHASENOISE\_CANCELLATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetCancellationEnabled<br>Set Function: RFmxSpecAn\_PhaseNoiseSetCancellationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_PHASENOISE\_CANCELLATION\_ENABLED\_FALSE (0)|Disables phase noise cancellation. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_CANCELLATION\_ENABLED\_TRUE (1)|Enables phase noise cancellation. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PHASENOISE\_CANCELLATION\_THRESHOLD**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the minimum difference between the reference and pre-cancellation traces that must exist before cancellation is performed.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.01.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetCancellationThreshold<br>Set Function: RFmxSpecAn\_PhaseNoiseSetCancellationThreshold|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the Phase Noise measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_PhaseNoiseSetAllTracesEnabled|

# Phasenoise Results

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_CARRIER\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the measured carrier power.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsCarrierPower|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_CARRIER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the measured carrier frequency.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsCarrierFrequency|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_SPOT\_PHASE\_NOISE**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the phase noise corresponding to the PhaseNoise Spot Noise Frequency List attribute by using the smoothed log plot trace.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsSpotPhaseNoise|

# Phasenoise Results Integrated Noise

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_PHASE\_NOISE**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the integrated phase noise.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsIntegratedPhaseNoise|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_RESIDUAL\_PM\_IN\_RADIAN**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the residual PM in radians.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsResidualPMInRadian|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_RESIDUAL\_PM\_IN\_DEGREE**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the residual PM in degrees.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsResidualPMInDegree|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_RESIDUAL\_FM**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the residual FM in Hz.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsResidualFM|

# **RFMXSPECAN\_ATTR\_PHASENOISE\_RESULTS\_INTEGRATED\_NOISE\_JITTER**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the jitter in seconds.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_PhaseNoiseGetResultsJitter|

