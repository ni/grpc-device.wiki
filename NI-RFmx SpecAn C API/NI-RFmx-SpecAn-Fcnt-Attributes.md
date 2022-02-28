# Fcnt Attributes
  - [**RFMXSPECAN\_ATTR\_FCNT\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_FCNT_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_FCNT\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_FCNT_MEASUREMENT_INTERVAL)
  - [**RBW Filter**](#fcnt-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_FCNT\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_FCNT_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_FCNT\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_FCNT_RBW_FILTER_TYPE)
    - [**RFMXSPECAN\_ATTR\_FCNT\_RBW\_FILTER\_RRC\_ALPHA**](#RFMXSPECAN_ATTR_FCNT_RBW_FILTER_RRC_ALPHA)
  - [**Threshold**](#fcnt-threshold)
    - [**RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_ENABLED**](#RFMXSPECAN_ATTR_FCNT_THRESHOLD_ENABLED)
    - [**RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_TYPE**](#RFMXSPECAN_ATTR_FCNT_THRESHOLD_TYPE)
    - [**RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_LEVEL**](#RFMXSPECAN_ATTR_FCNT_THRESHOLD_LEVEL)
  - [**Averaging**](#fcnt-averaging)
    - [**RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_FCNT_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_FCNT_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_FCNT_AVERAGING_TYPE)
  - [**RFMXSPECAN\_ATTR\_FCNT\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_FCNT_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_FCNT\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_FCNT_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#fcnt-results)
    - [**RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_AVERAGE\_RELATIVE\_FREQUENCY**](#RFMXSPECAN_ATTR_FCNT_RESULTS_AVERAGE_RELATIVE_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_AVERAGE\_ABSOLUTE\_FREQUENCY**](#RFMXSPECAN_ATTR_FCNT_RESULTS_AVERAGE_ABSOLUTE_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_MEAN\_PHASE**](#RFMXSPECAN_ATTR_FCNT_RESULTS_MEAN_PHASE)
    - [**RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_ALLAN\_DEVIATION**](#RFMXSPECAN_ATTR_FCNT_RESULTS_ALLAN_DEVIATION)
# **RFMXSPECAN\_ATTR\_FCNT\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the FCnt measurement.<br><br>You do not need to use a selector string to read this result for default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_FCntGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_FCntSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_FCNT\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition time for the FCnt measurement. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_FCntGetMeasurementInterval<br>Set Function: RFmxSpecAn\_FCntSetMeasurementInterval|

# Fcnt RBW Filter

# **RFMXSPECAN\_ATTR\_FCNT\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to measure the signal. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 100 kHz.<br><br>Get Function: RFmxSpecAn\_FCntGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_FCntSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_FCNT\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_NONE.<br><br>Get Function: RFmxSpecAn\_FCntGetRBWFilterType<br>Set Function: RFmxSpecAn\_FCntSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by RFMXSPECAN\_ATTR\_FCNT\_RBW\_FILTER\_RRC\_ALPHA attribute is used as the RBW filter. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_FCNT\_RBW\_FILTER\_RRC\_ALPHA**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the roll-off factor for the root-raised-cosine (RRC) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.1.<br><br>Get Function: RFmxSpecAn\_FCntGetRBWFilterRRCAlpha<br>Set Function: RFmxSpecAn\_FCntSetRBWFilterRRCAlpha|

# Fcnt Threshold

# **RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable thresholding of the acquired samples to be used for the FCnt measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_FCntGetThresholdEnabled<br>Set Function: RFmxSpecAn\_FCntSetThresholdEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the FCnt measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_LEVEL attribute are considered for the FCnt measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the reference for the power level used for thresholding.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_TYPE\_RELATIVE.<br><br>Get Function: RFmxSpecAn\_FCntGetThresholdType<br>Set Function: RFmxSpecAn\_FCntSetThresholdType|
|**Values:**||

|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies either the relative or absolute threshold power level based on the value of the RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_TYPE attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -20.<br><br>Get Function: RFmxSpecAn\_FCntGetThresholdLevel<br>Set Function: RFmxSpecAn\_FCntSetThresholdLevel|

# Fcnt Averaging

# **RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the FCnt measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_FCntGetAveragingEnabled<br>Set Function: RFmxSpecAn\_FCntSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_TRUE (1)|The FCnt measurement uses the RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_COUNT attribute as the number of acquisitions over which the FCnt measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_FCntGetAveragingCount<br>Set Function: RFmxSpecAn\_FCntSetAveragingCount|

# **RFMXSPECAN\_ATTR\_FCNT\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for the FCnt measurement. The averaged instantaneous signal phase difference is used for the measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MEAN.<br><br>Get Function: RFmxSpecAn\_FCntGetAveragingType<br>Set Function: RFmxSpecAn\_FCntSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MEAN (6)|The mean of the instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MAXIMUM (3)|The maximum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MINIMUM (4)|The minimum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MINMAX (7)|The maximum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. The sign of the phase difference is ignored to find the maximum instantaneous value. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_FCNT\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the FCnt measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_FCntGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_FCntSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_FCNT\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for FCnt measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_FCntGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_FCntSetNumberOfAnalysisThreads|

# Fcnt Results

# **RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_AVERAGE\_RELATIVE\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the signal frequency relative to the RF center frequency. Only samples above the threshold are used when you set the RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_FCntGetResultsAverageRelativeFrequency|

# **RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_AVERAGE\_ABSOLUTE\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the RF signal frequency. Only samples above the threshold are used when you set the RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_FCntGetResultsAverageAbsoluteFrequency|

# **RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_MEAN\_PHASE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the net phase of the vector sum of the I/Q samples used for frequency measurement.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_FCntGetResultsMeanPhase|

# **RFMXSPECAN\_ATTR\_FCNT\_RESULTS\_ALLAN\_DEVIATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the two-sample deviation of the measured frequency.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_FCntGetResultsAllanDeviation|

