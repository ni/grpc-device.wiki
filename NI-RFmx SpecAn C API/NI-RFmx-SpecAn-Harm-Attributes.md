# Harm Attributes
  - [**RFMXSPECAN\_ATTR\_HARM\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_HARM_MEASUREMENT_ENABLED)
  - [**Fundamental**](#harm-fundamental)
    - [**RBW Filter**](#harm-rbw-filter)
      - [**RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_HARM_FUNDAMENTAL_RBW_FILTER_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_HARM_FUNDAMENTAL_RBW_FILTER_TYPE)
      - [**RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_RBW\_FILTER\_ALPHA**](#RFMXSPECAN_ATTR_HARM_FUNDAMENTAL_RBW_FILTER_ALPHA)
    - [**RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_HARM_FUNDAMENTAL_MEASUREMENT_INTERVAL)
  - [**RFMXSPECAN\_ATTR\_HARM\_NUMBER\_OF\_HARMONICS**](#RFMXSPECAN_ATTR_HARM_NUMBER_OF_HARMONICS)
  - [**RFMXSPECAN\_ATTR\_HARM\_AUTO\_SETUP\_ENABLED**](#RFMXSPECAN_ATTR_HARM_AUTO_SETUP_ENABLED)
  - [**Harmonic**](#harm-harmonic)
    - [**RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_ENABLED**](#RFMXSPECAN_ATTR_HARM_HARMONIC_ENABLED)
    - [**RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_ORDER**](#RFMXSPECAN_ATTR_HARM_HARMONIC_ORDER)
    - [**RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_BANDWIDTH**](#RFMXSPECAN_ATTR_HARM_HARMONIC_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_HARM_HARMONIC_MEASUREMENT_INTERVAL)
  - [**RFMXSPECAN\_ATTR\_HARM\_MEASUREMENT\_METHOD**](#RFMXSPECAN_ATTR_HARM_MEASUREMENT_METHOD)
  - [**RFMXSPECAN\_ATTR\_HARM\_NOISE\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_HARM_NOISE_COMPENSATION_ENABLED)
  - [**Averaging**](#harm-averaging)
    - [**RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_HARM_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_HARM_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_HARM_AVERAGING_TYPE)
  - [**RFMXSPECAN\_ATTR\_HARM\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_HARM_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_HARM\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_HARM_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#harm-results)
    - [**RFMXSPECAN\_ATTR\_HARM\_RESULTS\_TOTAL\_HARMONIC\_DISTORTION**](#RFMXSPECAN_ATTR_HARM_RESULTS_TOTAL_HARMONIC_DISTORTION)
    - [**RFMXSPECAN\_ATTR\_HARM\_RESULTS\_AVERAGE\_FUNDAMENTAL\_POWER**](#RFMXSPECAN_ATTR_HARM_RESULTS_AVERAGE_FUNDAMENTAL_POWER)
    - [**RFMXSPECAN\_ATTR\_HARM\_RESULTS\_FUNDAMENTAL\_FREQUENCY**](#RFMXSPECAN_ATTR_HARM_RESULTS_FUNDAMENTAL_FREQUENCY)
    - [**Harmonics**](#harm-results-harmonics)
      - [**RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_AVERAGE\_ABSOLUTE\_POWER**](#RFMXSPECAN_ATTR_HARM_RESULTS_HARMONIC_AVERAGE_ABSOLUTE_POWER)
      - [**RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_AVERAGE\_RELATIVE\_POWER**](#RFMXSPECAN_ATTR_HARM_RESULTS_HARMONIC_AVERAGE_RELATIVE_POWER)
      - [**RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_FREQUENCY**](#RFMXSPECAN_ATTR_HARM_RESULTS_HARMONIC_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_RBW**](#RFMXSPECAN_ATTR_HARM_RESULTS_HARMONIC_RBW)
# **RFMXSPECAN\_ATTR\_HARM\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the Harmonics measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_HarmSetMeasurementEnabled|

# Harm Fundamental

# Harm RBW Filter

# **RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to measure the fundamental signal. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 100 kHz. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetFundamentalRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_HarmSetFundamentalRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_GAUSSIAN. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetFundamentalRBWFilterType<br>Set Function: RFmxSpecAn\_HarmSetFundamentalRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by the RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_RBW\_FILTER\_ALPHA attribute is used as the RBW filter. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_RBW\_FILTER\_ALPHA**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the roll-off factor for the root-raised-cosine (RRC) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.1. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetFundamentalRBWFilterAlpha<br>Set Function: RFmxSpecAn\_HarmSetFundamentalRBWFilterAlpha|

# **RFMXSPECAN\_ATTR\_HARM\_FUNDAMENTAL\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition time for the Harmonics measurement of the fundamental signal. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetFundamentalMeasurementInterval<br>Set Function: RFmxSpecAn\_HarmSetFundamentalMeasurementInterval|

# **RFMXSPECAN\_ATTR\_HARM\_NUMBER\_OF\_HARMONICS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of harmonics, including fundamental, to measure.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 3. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetNumberOfHarmonics<br>Set Function: RFmxSpecAn\_HarmSetNumberOfHarmonics|

# **RFMXSPECAN\_ATTR\_HARM\_AUTO\_SETUP\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable auto configuration of successive harmonics.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetAutoSetupEnabled<br>Set Function: RFmxSpecAn\_HarmSetAutoSetupEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE (0)|The measurement uses manual configuration for the harmonic order, harmonic bandwidth, and harmonic measurement interval. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE (1)|The measurement uses the RFMXSPECAN\_ATTR\_HARM\_NUMBER\_OF\_HARMONICS attribute and configuration of the fundamental to configure successive harmonics. Bandwidth of Nth order harmonic = N \* (Bandwidth of fundamental). Measurement interval of Nth order harmonics = (Measurement interval of fundamental)/N |

|||
| :- | :- |

# Harm Harmonic

# **RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable a particular harmonic for measurement. Only the enabled harmonics are used to measure the total harmonic distortion (THD). This attribute is not used if you set the RFMXSPECAN\_ATTR\_HARM\_AUTO\_SETUP\_ENABLED to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE. <br><br>Use 'harmonic(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetHarmonicEnabled<br>Set Function: RFmxSpecAn\_HarmSetHarmonicEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_FALSE (0)|Disables the harmonic for measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE (1)|Enables the harmonic for measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the order of the harmonic. This attribute is not used if you set the RFMXSPECAN\_ATTR\_HARM\_AUTO\_SETUP\_ENABLED to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE. <br><br>Frequency of Nth order harmonic = N \* (Frequency of fundamental) <br><br>Use 'harmonic(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetHarmonicOrder<br>Set Function: RFmxSpecAn\_HarmSetHarmonicOrder|

# **RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the resolution bandwidth for the harmonic. This attribute is not used if you set the RFMXSPECAN\_ATTR\_HARM\_AUTO\_SETUP\_ENABLED to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE. This value is expressed in Hz. <br><br>Use 'harmonic(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 100 kHz. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetHarmonicBandwidth<br>Set Function: RFmxSpecAn\_HarmSetHarmonicBandwidth|

# **RFMXSPECAN\_ATTR\_HARM\_HARMONIC\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition time for the harmonic. This value is expressed in seconds. This attribute is not used if you set the RFMXSPECAN\_ATTR\_HARM\_AUTO\_SETUP\_ENABLED to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE. <br><br>Use 'harmonic(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1 ms. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetHarmonicMeasurementInterval<br>Set Function: RFmxSpecAn\_HarmSetHarmonicMeasurementInterval|

# **RFMXSPECAN\_ATTR\_HARM\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the method used to perform the harmonics measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_HARM\_MEASUREMENT\_METHOD\_TIME\_DOMAIN.<br><br>Get Function: RFmxSpecAn\_HarmGetMeasurementMethod<br>Set Function: RFmxSpecAn\_HarmSetMeasurementMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_HARM\_MEASUREMENT\_METHOD\_TIME\_DOMAIN (0)|The harmonics measurement acquires the signal using the same signal analyzer setting across frequency bands. Use this method when the measurement speed is desirable over higher dynamic range. Supported devices: PXIe-5644/5645/5646, PXIe-5663/5665/5668 |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (2)|The harmonics measurement acquires the signal using the hardware-specific features, such as the IF filter and IF gain, for different frequency bands. Use this method to get the best dynamic range. Supported devices: PXIe-5665/5668 |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_HARM\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable compensation of the average harmonic powers for inherent noise floor of the signal analyzer.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_HARM\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_HarmGetNoiseCompensationEnabled<br>Set Function: RFmxSpecAn\_HarmSetNoiseCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_HARM\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables compensation of the average harmonic powers for the noise floor of the signal analyzer. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables compensation of the average harmonic powers for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the harmonics measurement and cached for future use. If the signal analyzer or measurement parameters change, noise floors are measured again. Supported devices: PXIe-5663/5665/5668 |

|||
| :- | :- |

# Harm Averaging

# **RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the Harmonics measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_FALSE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetAveragingEnabled<br>Set Function: RFmxSpecAn\_HarmSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE (1)|The Harmonics measurement uses the RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_COUNT attribute as the number of acquisitions over which the Harmonics measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10. <br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetAveragingCount<br>Set Function: RFmxSpecAn\_HarmSetAveragingCount|

# **RFMXSPECAN\_ATTR\_HARM\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for the Harmonics measurement. The averaged power trace is used for the measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_RMS. <br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetAveragingType<br>Set Function: RFmxSpecAn\_HarmSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_RMS (0)|The power trace is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_LOG (1)|The power trace is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power trace is averaged. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MAXIMUM (3)|The maximum instantaneous power in the power trace is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MINIMUM (4)|The minimum instantaneous power in the power trace is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_HARM\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the Harmonics measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_HarmSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_HARM\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for Harmonics measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_HarmGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_HarmSetNumberOfAnalysisThreads|

# Harm Results

# **RFMXSPECAN\_ATTR\_HARM\_RESULTS\_TOTAL\_HARMONIC\_DISTORTION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the total harmonics distortion (THD), measured as a percentage of the power in the fundamental signal.<br><br>THD (%) = SQRT (Total power of all enabled harmonics - Power in fundamental) \* 100 / Power in fundamental <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_HarmGetResultsTotalHarmonicDistortion|

# **RFMXSPECAN\_ATTR\_HARM\_RESULTS\_AVERAGE\_FUNDAMENTAL\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the average power measured at the fundamental frequency. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_HarmGetResultsAverageFundamentalPower|

# **RFMXSPECAN\_ATTR\_HARM\_RESULTS\_FUNDAMENTAL\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency used as the fundamental frequency. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_HarmGetResultsFundamentalFrequency|

# Harm Results Harmonics

# **RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_AVERAGE\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the average absolute power measured at the harmonic specified by the selector string. This value is expressed in dBm. <br><br>Use 'harmonic(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_HarmGetResultsHarmonicAverageAbsolutePower|

# **RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_AVERAGE\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the average power relative to the fundamental power measured at the harmonic specified by the selector string. This value is expressed in dB. <br><br>Use 'harmonic(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_HarmGetResultsHarmonicAverageRelativePower|

# **RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the RF frequency of the harmonic. This value is expressed in Hz. <br><br>Use 'harmonic(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_HarmGetResultsHarmonicFrequency|

# **RFMXSPECAN\_ATTR\_HARM\_RESULTS\_HARMONIC\_RBW**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the resolution bandwidth (RBW) which is used by the harmonic measurement, for the harmonic specified by the selector string. This value is expressed in Hz. <br><br>Use 'harmonic(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_HarmGetResultsHarmonicRBW|

