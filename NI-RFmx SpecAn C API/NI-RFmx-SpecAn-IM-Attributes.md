# IM Attributes
  - [**RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_IM_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_IM\_FREQUENCY\_DEFINITION**](#RFMXSPECAN_ATTR_IM_FREQUENCY_DEFINITION)
  - [**Fundamental**](#im-fundamental)
    - [**RFMXSPECAN\_ATTR\_IM\_FUNDAMENTAL\_LOWER\_TONE\_FREQUENCY**](#RFMXSPECAN_ATTR_IM_FUNDAMENTAL_LOWER_TONE_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_IM\_FUNDAMENTAL\_UPPER\_TONE\_FREQUENCY**](#RFMXSPECAN_ATTR_IM_FUNDAMENTAL_UPPER_TONE_FREQUENCY)
  - [**RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED**](#RFMXSPECAN_ATTR_IM_AUTO_INTERMODS_SETUP_ENABLED)
  - [**RFMXSPECAN\_ATTR\_IM\_MAXIMUM\_INTERMOD\_ORDER**](#RFMXSPECAN_ATTR_IM_MAXIMUM_INTERMOD_ORDER)
  - [**Intermod**](#im-intermod)
    - [**RFMXSPECAN\_ATTR\_IM\_NUMBER\_OF\_INTERMODS**](#RFMXSPECAN_ATTR_IM_NUMBER_OF_INTERMODS)
    - [**RFMXSPECAN\_ATTR\_IM\_INTERMOD\_ENABLED**](#RFMXSPECAN_ATTR_IM_INTERMOD_ENABLED)
    - [**RFMXSPECAN\_ATTR\_IM\_INTERMOD\_ORDER**](#RFMXSPECAN_ATTR_IM_INTERMOD_ORDER)
    - [**RFMXSPECAN\_ATTR\_IM\_INTERMOD\_SIDE**](#RFMXSPECAN_ATTR_IM_INTERMOD_SIDE)
    - [**RFMXSPECAN\_ATTR\_IM\_LOWER\_INTERMOD\_FREQUENCY**](#RFMXSPECAN_ATTR_IM_LOWER_INTERMOD_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_IM\_UPPER\_INTERMOD\_FREQUENCY**](#RFMXSPECAN_ATTR_IM_UPPER_INTERMOD_FREQUENCY)
  - [**RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_METHOD**](#RFMXSPECAN_ATTR_IM_MEASUREMENT_METHOD)
  - [**RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED**](#RFMXSPECAN_ATTR_IM_LOCAL_PEAK_SEARCH_ENABLED)
  - [**RBW Filter**](#im-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_IM_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_IM_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_IM_RBW_FILTER_TYPE)
  - [**Sweep Time**](#im-sweep-time)
    - [**RFMXSPECAN\_ATTR\_IM\_SWEEP\_TIME\_AUTO**](#RFMXSPECAN_ATTR_IM_SWEEP_TIME_AUTO)
    - [**RFMXSPECAN\_ATTR\_IM\_SWEEP\_TIME\_INTERVAL**](#RFMXSPECAN_ATTR_IM_SWEEP_TIME_INTERVAL)
  - [**Averaging**](#im-averaging)
    - [**RFMXSPECAN\_ATTR\_IM\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_IM_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_IM\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_IM_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_IM\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_IM_AVERAGING_TYPE)
  - [**FFT**](#im-fft)
    - [**RFMXSPECAN\_ATTR\_IM\_FFT\_WINDOW**](#RFMXSPECAN_ATTR_IM_FFT_WINDOW)
    - [**RFMXSPECAN\_ATTR\_IM\_FFT\_PADDING**](#RFMXSPECAN_ATTR_IM_FFT_PADDING)
  - [**Advanced**](#im-advanced)
    - [**RFMXSPECAN\_ATTR\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**](#RFMXSPECAN_ATTR_IM_IF_OUTPUT_POWER_OFFSET_AUTO)
    - [**RFMXSPECAN\_ATTR\_IM\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXSPECAN_ATTR_IM_NEAR_IF_OUTPUT_POWER_OFFSET)
    - [**RFMXSPECAN\_ATTR\_IM\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXSPECAN_ATTR_IM_FAR_IF_OUTPUT_POWER_OFFSET)
  - [**RFMXSPECAN\_ATTR\_IM\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_IM_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_IM\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_IM_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXSPECAN\_ATTR\_IM\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_IM_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#im-results)
    - [**Fundamental**](#im-results-fundamental)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_LOWER\_TONE\_POWER**](#RFMXSPECAN_ATTR_IM_RESULTS_LOWER_TONE_POWER)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_UPPER\_TONE\_POWER**](#RFMXSPECAN_ATTR_IM_RESULTS_UPPER_TONE_POWER)
    - [**Intermod**](#im-results-intermod)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_INTERMOD\_ORDER**](#RFMXSPECAN_ATTR_IM_RESULTS_INTERMOD_ORDER)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_LOWER\_INTERMOD\_POWER**](#RFMXSPECAN_ATTR_IM_RESULTS_LOWER_INTERMOD_POWER)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_UPPER\_INTERMOD\_POWER**](#RFMXSPECAN_ATTR_IM_RESULTS_UPPER_INTERMOD_POWER)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_LOWER\_OUTPUT\_INTERCEPT\_POWER**](#RFMXSPECAN_ATTR_IM_RESULTS_LOWER_OUTPUT_INTERCEPT_POWER)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_UPPER\_OUTPUT\_INTERCEPT\_POWER**](#RFMXSPECAN_ATTR_IM_RESULTS_UPPER_OUTPUT_INTERCEPT_POWER)
      - [**RFMXSPECAN\_ATTR\_IM\_RESULTS\_WORST\_CASE\_OUTPUT\_INTERCEPT\_POWER**](#RFMXSPECAN_ATTR_IM_RESULTS_WORST_CASE_OUTPUT_INTERCEPT_POWER)
# **RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the IM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_IMGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_IMSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_IM\_FREQUENCY\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the tones and intermod frequencies are relative to the RF center frequency, or are absolute frequencies.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_FREQUENCY\_DEFINITION\_RELATIVE.<br><br>Get Function: RFmxSpecAn\_IMGetFrequencyDefinition<br>Set Function: RFmxSpecAn\_IMSetFrequencyDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_FREQUENCY\_DEFINITION\_RELATIVE (0)|The tone and intermod frequencies are relative to the RF center frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_FREQUENCY\_DEFINITION\_ABSOLUTE (1)|The tone and intermod frequencies are absolute frequencies. The measurement ignores the RF center frequency. |

|||
| :- | :- |

# IM Fundamental

# **RFMXSPECAN\_ATTR\_IM\_FUNDAMENTAL\_LOWER\_TONE\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency of the tone that has a lower frequency among the two tones in the input signal. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1 MHz.<br><br>Get Function: RFmxSpecAn\_IMGetFundamentalLowerToneFrequency<br>Set Function: RFmxSpecAn\_IMSetFundamentalLowerToneFrequency|

# **RFMXSPECAN\_ATTR\_IM\_FUNDAMENTAL\_UPPER\_TONE\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency of the tone that has a higher frequency among the two tones in the input signal. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_IMGetFundamentalUpperToneFrequency<br>Set Function: RFmxSpecAn\_IMSetFundamentalUpperToneFrequency|

# **RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the intermod frequencies or uses user-specified frequencies.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_IMGetAutoIntermodsSetupEnabled<br>Set Function: RFmxSpecAn\_IMSetAutoIntermodsSetupEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_FALSE (0)|The measurement uses the values that you specify for the RFMXSPECAN\_ATTR\_IM\_LOWER\_INTERMOD\_FREQUENCY and RFMXSPECAN\_ATTR\_IM\_UPPER\_INTERMOD\_FREQUENCY attributes. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE (1)|The measurement computes the intermod frequencies. The maximum number of intermods that you can measure is based on the value of the RFMXSPECAN\_ATTR\_IM\_MAXIMUM\_INTERMOD\_ORDER attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_MAXIMUM\_INTERMOD\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the order up to which the RFmx driver measures odd order intermodulation products when you set the Auto Intermods Setup Enabled attribute to True. The lower and upper intermodulation products are measured for each order.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 3.<br><br>Get Function: RFmxSpecAn\_IMGetMaximumIntermodOrder<br>Set Function: RFmxSpecAn\_IMSetMaximumIntermodOrder|

# IM Intermod

# **RFMXSPECAN\_ATTR\_IM\_NUMBER\_OF\_INTERMODS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of intermods to measure when you set the RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_IMGetNumberOfIntermods<br>Set Function: RFmxSpecAn\_IMSetNumberOfIntermods|

# **RFMXSPECAN\_ATTR\_IM\_INTERMOD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable an intermod for the IM measurement. This attribute is not used when you set the RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE.<br><br>Use 'intermod(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_INTERMOD\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_IMGetIntermodEnabled<br>Set Function: RFmxSpecAn\_IMSetIntermodEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_INTERMOD\_ENABLED\_FALSE (0)|Disables an intermod for the IM measurement. The results for the disabled intermods are displayed as NaN. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_ENABLED\_TRUE (1)|Enables an intermod for the IM measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_INTERMOD\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the order of the intermod. This attribute is not used when you set the RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE.<br><br>Use 'intermod(n)' as the selector string to configure or read this attribute.<br><br>The default value is 3.<br><br>Get Function: RFmxSpecAn\_IMGetIntermodOrder<br>Set Function: RFmxSpecAn\_IMSetIntermodOrder|

# **RFMXSPECAN\_ATTR\_IM\_INTERMOD\_SIDE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to measure intermodulation products corresponding to both lower and upper intermod frequencies or either one of them. This attribute is not used when you set the RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE.<br><br>Use 'intermod(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_BOTH.<br><br>Get Function: RFmxSpecAn\_IMGetIntermodSide<br>Set Function: RFmxSpecAn\_IMSetIntermodSide|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_LOWER (0)|Measures the intermodulation product corresponding to the RFMXSPECAN\_ATTR\_IM\_LOWER\_INTERMOD\_FREQUENCY attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_UPPER (1)|Measures the intermodulation product corresponding to the RFMXSPECAN\_ATTR\_IM\_UPPER\_INTERMOD\_FREQUENCY attribute. |
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_BOTH (2)|Measures the intermodulation product corresponding to both RFMXSPECAN\_ATTR\_IM\_LOWER\_INTERMOD\_FREQUENCY and RFMXSPECAN\_ATTR\_IM\_UPPER\_INTERMOD\_FREQUENCY attributes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_LOWER\_INTERMOD\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency of the lower intermodulation product. This value is expressed in Hz. This attribute is not used when you set the RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE.<br><br>Use 'intermod(n)' as the selector string to configure or read this attribute.<br><br>The default value is -3 MHz.<br><br>Get Function: RFmxSpecAn\_IMGetLowerIntermodFrequency<br>Set Function: RFmxSpecAn\_IMSetLowerIntermodFrequency|

# **RFMXSPECAN\_ATTR\_IM\_UPPER\_INTERMOD\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency of the upper intermodulation product. This value is expressed in Hz. This attribute is not used when you set the RFMXSPECAN\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE.<br><br>Use 'intermod(n)' as the selector string to configure or read this attribute.<br><br>The default value is 3 MHz.<br><br>Get Function: RFmxSpecAn\_IMGetUpperIntermodFrequency<br>Set Function: RFmxSpecAn\_IMSetUpperIntermodFrequency|

# **RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the method used to perform the IM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_NORMAL.<br><br>Get Function: RFmxSpecAn\_IMGetMeasurementMethod<br>Set Function: RFmxSpecAn\_IMSetMeasurementMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_NORMAL (0)|The IM measurement acquires the spectrum using the same signal analyzer settings across frequency bands. Use this method when the fundamental tone separation is not large. Supported devices: PXIe-5644/5645/5646/5840/5841/5830/5831/5832, PXIe-5663/5665/5668. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1)|The IM measurement acquires a segmented spectrum using the signal analyzer specific optimizations for different frequency bands. The spectrum is acquired in segments, one per tone or intermod frequency to be measured. The span of each acquired spectral segment is equal to the frequency separation between the two input tones, or 1 MHz, whichever is smaller. Use this method to configure the IM measurement and the signal analyzer for maximum dynamic range instead of measurement speed. Supported devices: PXIe-5665/5668. |
|RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_SEGMENTED (2)|Similar to the Dynamic Range method, this method also acquires a segmented spectrum, except that signal analyzer is not explicitly configured to provide maximum dynamic range. Use this method when the frequency separation of the two input tones is large and the measurement accuracy can be traded off for measurement speed. Supported devices: PXIe-5644/5645/5646/5840/5841/5830/5831/5832, PXIe-5663/5665/5668. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable a local peak search around the tone or intermod frequencies to account for small frequency offsets.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_IMGetLocalPeakSearchEnabled<br>Set Function: RFmxSpecAn\_IMSetLocalPeakSearchEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE (0)|The measurement returns the power at the tone and intermod frequencies. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE (1)|The measurement performs a local peak search around the tone and intermod frequencies to return the peak power. |

|||
| :- | :- |

# IM RBW Filter

# **RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the RBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxSpecAn\_IMGetRBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_IMSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the RBW filter used to sweep the acquired signal, when you set the RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 kHz.<br><br>Get Function: RFmxSpecAn\_IMGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_IMSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the response of the digital RBW filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxSpecAn\_IMGetRBWFilterType<br>Set Function: RFmxSpecAn\_IMSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# IM Sweep Time

# **RFMXSPECAN\_ATTR\_IM\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_IMGetSweepTimeAuto<br>Set Function: RFmxSpecAn\_IMSetSweepTimeAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN\_ATTR\_IM\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement computes the sweep time based on the value of the RFMXSPECAN\_ATTR\_IM\_RBW\_FILTER\_BANDWIDTH attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXSPECAN\_ATTR\_IM\_SWEEP\_TIME\_AUTO attribute to RFMXSPECAN\_VAL\_IM\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_IMGetSweepTimeInterval<br>Set Function: RFmxSpecAn\_IMSetSweepTimeInterval|

# IM Averaging

# **RFMXSPECAN\_ATTR\_IM\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the IM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_IMGetAveragingEnabled<br>Set Function: RFmxSpecAn\_IMSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_ENABLED\_TRUE (1)|The IM measurement uses the RFMXSPECAN\_ATTR\_IM\_AVERAGING\_COUNT attribute as the number of acquisitions over which the IM measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_IM\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_IMGetAveragingCount<br>Set Function: RFmxSpecAn\_IMSetAveragingCount|

# **RFMXSPECAN\_ATTR\_IM\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the IM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxSpecAn\_IMGetAveragingType<br>Set Function: RFmxSpecAn\_IMSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# IM FFT

# **RFMXSPECAN\_ATTR\_IM\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to use to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxSpecAn\_IMGetFFTWindow<br>Set Function: RFmxSpecAn\_IMSetFFTWindow|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. This windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_FFT\_PADDING**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the factor by which the time-domain waveform is zero-padded before an FFT. The FFT size is given by the following formula: <br><br>FFT size = waveform size \* padding <br><br>This attribute is used only when the acquisition span is less than the device instantaneous bandwidth.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxSpecAn\_IMGetFFTPadding<br>Set Function: RFmxSpecAn\_IMSetFFTPadding|

# IM Advanced

# **RFMXSPECAN\_ATTR\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes an IF output power level offset for the intermods to maximize the dynamic range of the signal analyzer. This attribute is used only if you set the RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_IMGetIFOutputPowerOffsetAuto<br>Set Function: RFmxSpecAn\_IMSetIFOutputPowerOffsetAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE (0)|The measurement sets the IF output power level offset using the values of the RFMXSPECAN\_ATTR\_IM\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET and RFMXSPECAN\_ATTR\_IM\_FAR\_IF\_OUTPUT\_POWER\_OFFSET attributes. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE (1)|The measurement computes an IF output power level offset for the intermods to improve the dynamic range of the IM measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the offset by which to adjust the IF output power level for the intermods near the carrier channel to improve the dynamic range of the signal analyzer. This value is expressed in dB. This attribute is used only if you set the RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE and the RFMXSPECAN\_ATTR\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXSPECAN\_VAL\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 dB.<br><br>Get Function: RFmxSpecAn\_IMGetNearIFOutputPowerOffset<br>Set Function: RFmxSpecAn\_IMSetNearIFOutputPowerOffset|

# **RFMXSPECAN\_ATTR\_IM\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the offset by which to adjust the IF output power level for the intermods that are far from the carrier channel to improve the dynamic range of the signal analyzer. This value is expressed in dB. This attribute is used only if you set the RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE and the RFMXSPECAN\_ATTR\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXSPECAN\_VAL\_IM\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 20 dB.<br><br>Get Function: RFmxSpecAn\_IMGetFarIFOutputPowerOffset<br>Set Function: RFmxSpecAn\_IMSetFarIFOutputPowerOffset|

# **RFMXSPECAN\_ATTR\_IM\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the IM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_IMGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_IMSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_IM\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in the measurement, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxSpecAn\_IMGetAmplitudeCorrectionType<br>Set Function: RFmxSpecAn\_IMSetAmplitudeCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_IM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An Individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IM\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the IM measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_IMGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_IMSetNumberOfAnalysisThreads|

# IM Results

# IM Results Fundamental

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_LOWER\_TONE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak power measured around the lower tone frequency when you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the lower tone frequency.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_IMGetResultsFundamentalLowerTonePower|

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_UPPER\_TONE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak power measured around the upper tone frequency when you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the upper tone frequency.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_IMGetResultsFundamentalUpperTonePower|

# IM Results Intermod

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_INTERMOD\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Returns the order of the intermod.<br><br>Use 'intermod(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_IMGetResultsIntermodOrder|

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_LOWER\_INTERMOD\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak power measured around the lower intermod frequency when you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the lower intermod frequency.<br><br>Use 'intermod(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_IMGetResultsLowerIntermodPower|

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_UPPER\_INTERMOD\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak power measured around the upper intermod frequency when you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the upper intermod frequency.<br><br>Use 'intermod(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_IMGetResultsUpperIntermodPower|

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_LOWER\_OUTPUT\_INTERCEPT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the lower output intercept power. This value is expressed in dBm. Refer to the IM topic for more information about this result.<br><br>Use 'intermod(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_IMGetResultsLowerOutputInterceptPower|

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_UPPER\_OUTPUT\_INTERCEPT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the upper output intercept power. This value is expressed in dBm. Refer to the IM topic for more information about this result.<br><br>Use 'intermod(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_IMGetResultsUpperOutputInterceptPower|

# **RFMXSPECAN\_ATTR\_IM\_RESULTS\_WORST\_CASE\_OUTPUT\_INTERCEPT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the worst case output intercept power which is equal to the minimum of the values of the IM Results Upper Output Intercept Power and IM Results Lower Output Intercept Power results. This value is expressed in dBm.<br><br>Use 'intermod(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_IMGetResultsWorstCaseOutputInterceptPower|

