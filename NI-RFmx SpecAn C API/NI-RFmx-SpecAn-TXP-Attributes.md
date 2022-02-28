# TXP Attributes
  - [**RFMXSPECAN\_ATTR\_TXP\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_TXP_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_TXP\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_TXP_MEASUREMENT_INTERVAL)
  - [**RBW Filter**](#txp-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_TXP_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_TXP_RBW_FILTER_TYPE)
    - [**RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_ALPHA**](#RFMXSPECAN_ATTR_TXP_RBW_FILTER_ALPHA)
  - [**VBW Filter**](#txp-vbw-filter)
    - [**RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_TXP_VBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_TXP_VBW_FILTER_BANDWIDTH)
  - [**RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO**](#RFMXSPECAN_ATTR_TXP_VBW_FILTER_VBW_TO_RBW_RATIO)
  - [**Threshold**](#txp-threshold)
    - [**RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_ENABLED**](#RFMXSPECAN_ATTR_TXP_THRESHOLD_ENABLED)
    - [**RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_TYPE**](#RFMXSPECAN_ATTR_TXP_THRESHOLD_TYPE)
    - [**RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_LEVEL**](#RFMXSPECAN_ATTR_TXP_THRESHOLD_LEVEL)
  - [**Averaging**](#txp-averaging)
    - [**RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_TXP_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_TXP_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_TXP_AVERAGING_TYPE)
  - [**RFMXSPECAN\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_TXP_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_TXP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#txp-results)
    - [**RFMXSPECAN\_ATTR\_TXP\_RESULTS\_AVERAGE\_MEAN\_POWER**](#RFMXSPECAN_ATTR_TXP_RESULTS_AVERAGE_MEAN_POWER)
    - [**RFMXSPECAN\_ATTR\_TXP\_RESULTS\_PEAK\_TO\_AVERAGE\_RATIO**](#RFMXSPECAN_ATTR_TXP_RESULTS_PEAK_TO_AVERAGE_RATIO)
    - [**RFMXSPECAN\_ATTR\_TXP\_RESULTS\_MAXIMUM\_POWER**](#RFMXSPECAN_ATTR_TXP_RESULTS_MAXIMUM_POWER)
    - [**RFMXSPECAN\_ATTR\_TXP\_RESULTS\_MINIMUM\_POWER**](#RFMXSPECAN_ATTR_TXP_RESULTS_MINIMUM_POWER)
# **RFMXSPECAN\_ATTR\_TXP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_TXPGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_TXPSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_TXP\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition time for the TXP measurement. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_TXPGetMeasurementInterval<br>Set Function: RFmxSpecAn\_TXPSetMeasurementInterval|

# TXP RBW Filter

# **RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to measure the signal. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 100 kHz.<br><br>Get Function: RFmxSpecAn\_TXPGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_TXPSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxSpecAn\_TXPGetRBWFilterType<br>Set Function: RFmxSpecAn\_TXPSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_NONE (1)|The RBW filter has a Gaussian response. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_GAUSSIAN (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_FLAT (5)|The measurement does not use any RBW filtering. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by the RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_ALPHA attribute is used as the RBW filter. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_ALPHA**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the roll-off factor for the root-raised-cosine (RRC) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.1.<br><br>Get Function: RFmxSpecAn\_TXPGetRBWFilterAlpha<br>Set Function: RFmxSpecAn\_TXPSetRBWFilterAlpha|

# TXP VBW Filter

# **RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the video bandwidth (VBW) is expressed directly or computed based on the VBW to RBW ratio.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxSpecAn\_TXPGetVBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_TXPSetVBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|Specify the video bandwidth in the RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_BANDWIDTH attribute. The RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute is disregarded in this mode. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the RFMXSPECAN\_ATTR\_TXP\_RBW\_FILTER\_BANDWIDTH attribute. The value of the RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_BANDWIDTH attribute is disregarded in this mode. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the video bandwidth when you set the RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 30000.<br><br>Get Function: RFmxSpecAn\_TXPGetVBWFilterBandwidth<br>Set Function: RFmxSpecAn\_TXPSetVBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the VBW to RBW Ratio when you set the RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 3.<br><br>Get Function: RFmxSpecAn\_TXPGetVBWFilterVBWToRBWRatio<br>Set Function: RFmxSpecAn\_TXPSetVBWFilterVBWToRBWRatio|

# TXP Threshold

# **RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable thresholding of the acquired samples to be used for the TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_TXPGetThresholdEnabled<br>Set Function: RFmxSpecAn\_TXPSetThresholdEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_FALSE (0)|All the acquired samples are considered for the TXP measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_LEVEL attribute are considered for the TXP measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the reference for the power level used for thresholding.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_TYPE\_RELATIVE.<br><br>Get Function: RFmxSpecAn\_TXPGetThresholdType<br>Set Function: RFmxSpecAn\_TXPSetThresholdType|
|**Values:**||

|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies either the relative or absolute threshold power level based on the value of the RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_TYPE attribute.<br><br><br><br>The default value is -20.<br><br>Get Function: RFmxSpecAn\_TXPGetThresholdLevel<br>Set Function: RFmxSpecAn\_TXPSetThresholdLevel|

# TXP Averaging

# **RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_TXPGetAveragingEnabled<br>Set Function: RFmxSpecAn\_TXPSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE (1)|The TXP measurement uses the RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the TXP measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_TXPGetAveragingCount<br>Set Function: RFmxSpecAn\_TXPSetAveragingCount|

# **RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for the TXP measurement. The averaged power trace is used for the measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxSpecAn\_TXPGetAveragingType<br>Set Function: RFmxSpecAn\_TXPSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_RMS (0)|The power trace is linearly averaged. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_LOG (1)|The power trace is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power trace is averaged. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_MAXIMUM (3)|The maximum instantaneous power in the power trace is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_MINIMUM (4)|The minimum instantaneous power in the power trace is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_TXPGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_TXPSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for TXP measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_TXPGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_TXPSetNumberOfAnalysisThreads|

# TXP Results

# **RFMXSPECAN\_ATTR\_TXP\_RESULTS\_AVERAGE\_MEAN\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the mean power of the signal. This value is expressed in dBm. Only the samples above the threshold are used by the measurement when you set the RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE. When you set the RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE, the mean power is measured using the power trace averaged over multiple acquisitions.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_TXPGetResultsAverageMeanPower|

# **RFMXSPECAN\_ATTR\_TXP\_RESULTS\_PEAK\_TO\_AVERAGE\_RATIO**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the ratio of the peak power of the signal to the mean power. Only the samples above the threshold are used by the measurement when you set the RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE. When you set the RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE, the peak and mean powers are measured using the power trace averaged over multiple acquisitions.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_TXPGetResultsPeaktoAverageRatio|

# **RFMXSPECAN\_ATTR\_TXP\_RESULTS\_MAXIMUM\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the maximum power of the averaged power trace. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_TXPGetResultsMaximumPower|

# **RFMXSPECAN\_ATTR\_TXP\_RESULTS\_MINIMUM\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the minimum power of the averaged power trace. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_TXPGetResultsMinimumPower|

