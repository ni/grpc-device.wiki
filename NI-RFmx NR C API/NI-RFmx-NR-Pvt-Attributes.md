# Pvt Attributes
  - [**RFMXNR\_ATTR\_PVT\_MEASUREMENT\_ENABLED**](#RFMXNR_ATTR_PVT_MEASUREMENT_ENABLED)
  - [**RFMXNR\_ATTR\_PVT\_MEASUREMENT\_INTERVAL\_AUTO**](#RFMXNR_ATTR_PVT_MEASUREMENT_INTERVAL_AUTO)
  - [**RFMXNR\_ATTR\_PVT\_MEASUREMENT\_INTERVAL**](#RFMXNR_ATTR_PVT_MEASUREMENT_INTERVAL)
  - [**RFMXNR\_ATTR\_PVT\_MEASUREMENT\_METHOD**](#RFMXNR_ATTR_PVT_MEASUREMENT_METHOD)
  - [**Averaging**](#pvt-averaging)
    - [**RFMXNR\_ATTR\_PVT\_AVERAGING\_ENABLED**](#RFMXNR_ATTR_PVT_AVERAGING_ENABLED)
    - [**RFMXNR\_ATTR\_PVT\_AVERAGING\_COUNT**](#RFMXNR_ATTR_PVT_AVERAGING_COUNT)
    - [**RFMXNR\_ATTR\_PVT\_AVERAGING\_TYPE**](#RFMXNR_ATTR_PVT_AVERAGING_TYPE)
  - [**RFMXNR\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_BEFORE**](#RFMXNR_ATTR_PVT_OFF_POWER_EXCLUSION_BEFORE)
  - [**RFMXNR\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_AFTER**](#RFMXNR_ATTR_PVT_OFF_POWER_EXCLUSION_AFTER)
  - [**RFMXNR\_ATTR\_PVT\_ALL\_TRACES\_ENABLED**](#RFMXNR_ATTR_PVT_ALL_TRACES_ENABLED)
  - [**RFMXNR\_ATTR\_PVT\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXNR_ATTR_PVT_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#results)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_MEASUREMENT\_STATUS**](#RFMXNR_ATTR_PVT_RESULTS_MEASUREMENT_STATUS)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_ABSOLUTE\_OFF\_POWER\_BEFORE**](#RFMXNR_ATTR_PVT_RESULTS_ABSOLUTE_OFF_POWER_BEFORE)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_ABSOLUTE\_OFF\_POWER\_AFTER**](#RFMXNR_ATTR_PVT_RESULTS_ABSOLUTE_OFF_POWER_AFTER)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_ABSOLUTE\_ON\_POWER**](#RFMXNR_ATTR_PVT_RESULTS_ABSOLUTE_ON_POWER)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_BURST\_WIDTH**](#RFMXNR_ATTR_PVT_RESULTS_BURST_WIDTH)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER**](#RFMXNR_ATTR_PVT_RESULTS_PEAK_WINDOWED_OFF_POWER)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER\_MARGIN**](#RFMXNR_ATTR_PVT_RESULTS_PEAK_WINDOWED_OFF_POWER_MARGIN)
    - [**RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER\_TIME**](#RFMXNR_ATTR_PVT_RESULTS_PEAK_WINDOWED_OFF_POWER_TIME)
# **RFMXNR\_ATTR\_PVT\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the PVT measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_PVTGetMeasurementEnabled<br>Set Function: RFmxNR\_PVTSetMeasurementEnabled|

# **RFMXNR\_ATTR\_PVT\_MEASUREMENT\_INTERVAL\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement interval is computed by the measurement or configured by the user through Measurement Interval attribute. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Setting this attribute to RFMXNR\_VAL\_PVT\_MEASUREMENT\_INTERVAL\_AUTO\_FALSE is valid for downlink only. The default value is RFMXNR\_VAL\_PVT\_MEASUREMENT\_INTERVAL\_AUTO\_TRUE. Refer to measurement guidelines details in the NR Power Vs Time concept help for more information.<br><br>Get Function: RFmxNR\_PVTGetMeasurementIntervalAuto<br>Set Function: RFmxNR\_PVTSetMeasurementIntervalAuto|
|**Values:**||

|RFMXNR\_VAL\_PVT\_MEASUREMENT\_INTERVAL\_AUTO\_FALSE (0)|Measurement Interval is defined by the Measurement Interval attribute. |
| :- | :- |
|RFMXNR\_VAL\_PVT\_MEASUREMENT\_INTERVAL\_AUTO\_TRUE (1)|Measurement Inteval is computed by the measurement. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_PVT\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the measurement interval when the Measurement Interval Auto attribute is set to False. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 ms.<br><br>Get Function: RFmxNR\_PVTGetMeasurementInterval<br>Set Function: RFmxNR\_PVTSetMeasurementInterval|

# **RFMXNR\_ATTR\_PVT\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the PVT measurement method.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_PVT\_MEASUREMENT\_METHOD\_NORMAL.<br><br>Get Function: RFmxNR\_PVTGetMeasurementMethod<br>Set Function: RFmxNR\_PVTSetMeasurementMethod|
|**Values:**||

|RFMXNR\_VAL\_PVT\_MEASUREMENT\_METHOD\_NORMAL (0)|The measurement is performed using a single acquisition. Use this method when a high dynamic range is not required. |
| :- | :- |
|RFMXNR\_VAL\_PVT\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1)|The measurement is performed using two acquisitions. Use this method when a higher dynamic range is desirable over the measurement speed. |

|||
| :- | :- |

# Pvt Averaging

# **RFMXNR\_ATTR\_PVT\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the power versus time (PVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_PVT\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_PVTGetAveragingEnabled<br>Set Function: RFmxNR\_PVTSetAveragingEnabled|
|**Values:**||

|RFMXNR\_VAL\_PVT\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXNR\_VAL\_PVT\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the value of the RFMXNR\_ATTR\_PVT\_AVERAGING\_COUNT attribute as the number of acquisitions over which the PVT measurement is averaged. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_PVT\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXNR\_ATTR\_PVT\_AVERAGING\_ENABLED attribute to RFMXNR\_VAL\_PVT\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_PVTGetAveragingCount<br>Set Function: RFmxNR\_PVTSetAveragingCount|

# **RFMXNR\_ATTR\_PVT\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the measurement averaging type.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_PVT\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxNR\_PVTGetAveragingType<br>Set Function: RFmxNR\_PVTSetAveragingType|
|**Values:**||

|RFMXNR\_VAL\_PVT\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. |
| :- | :- |
|RFMXNR\_VAL\_PVT\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_BEFORE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the time excluded from the OFF region before the burst and at the beginning for uplink and downlink, respectively. The value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. Refer to measurement guidelines details in the NR Power Vs Time concept help for more information.<br><br>Get Function: RFmxNR\_PVTGetOFFPowerExclusionBefore<br>Set Function: RFmxNR\_PVTSetOFFPowerExclusionBefore|

# **RFMXNR\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_AFTER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the time excluded from the OFF region after the burst and at the end for uplink and downlink, respectively. The value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. Refer to measurement guidelines details in the NR Power Vs Time concept help for more information.<br><br>Get Function: RFmxNR\_PVTGetOFFPowerExclusionAfter<br>Set Function: RFmxNR\_PVTSetOFFPowerExclusionAfter|

# **RFMXNR\_ATTR\_PVT\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the power versus time (PVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_PVTGetAllTracesEnabled<br>Set Function: RFmxNR\_PVTSetAllTracesEnabled|

# **RFMXNR\_ATTR\_PVT\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism inside the PVT measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_PVTGetNumberOfAnalysisThreads<br>Set Function: RFmxNR\_PVTSetNumberOfAnalysisThreads|

# Results

# **RFMXNR\_ATTR\_PVT\_RESULTS\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeI32|
|**Description:**|Returns the measurement status indicating whether the off power before and after is within the standard defined limit.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_PVTGetResultsMeasurementStatus|
|**Values:**||

|RFMXNR\_VAL\_PVT\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXNR\_VAL\_PVT\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_PVT\_RESULTS\_ABSOLUTE\_OFF\_POWER\_BEFORE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the OFF power in the segment before the captured burst for the uplink direction, while it returns NaN in the segment after the captured burst for the downlink direction. The segment is defined as one slot prior to a short transient segment and the burst. <br><br>This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_PVTGetResultsAbsoluteOFFPowerBefore|

# **RFMXNR\_ATTR\_PVT\_RESULTS\_ABSOLUTE\_OFF\_POWER\_AFTER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the OFF power in the segment after the captured burst for the uplink direction, while it returns NaN in the segment after the captured burst for the downlink direction. The segment is defined as one slot after the burst and a short transient segment. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_PVTGetResultsAbsoluteOFFPowerAfter|

# **RFMXNR\_ATTR\_PVT\_RESULTS\_ABSOLUTE\_ON\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the average ON power within the measurement interval. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_PVTGetResultsAbsoluteONPower|

# **RFMXNR\_ATTR\_PVT\_RESULTS\_BURST\_WIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the width of the captured burst for the uplink direction, while it returns NaN of the captured burst for the downlink direction. This value is expressed in seconds.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_PVTGetResultsBurstWidth|

# **RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the NaN for the uplink direction, while it returns the peak power value of 70/N us windowed power during all OFF regions in the measurement interval. This value is expressed in dBm/MHz.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_PVTGetResultsPeakWindowedOFFPower|

# **RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the NaN for the uplink direction, while it returns the RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER to the 3GPP limit. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_PVTGetResultsPeakWindowedOFFPowerMargin|

# **RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the NaN for the uplink direction, while it returns the time offset of the RFMXNR\_ATTR\_PVT\_RESULTS\_PEAK\_WINDOWED\_OFF\_POWER. This value is expressed in seconds.<br><br><br><br>Get Function: RFmxNR\_PVTGetResultsPeakWindowedOFFPowerTime|

