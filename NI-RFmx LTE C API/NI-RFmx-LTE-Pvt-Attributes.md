# PVT Attributes
  - [**RFMXLTE\_ATTR\_PVT\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_PVT_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_PVT\_MEASUREMENT\_METHOD**](#RFMXLTE_ATTR_PVT_MEASUREMENT_METHOD)
  - [**Averaging**](#pvt-averaging)
    - [**RFMXLTE\_ATTR\_PVT\_AVERAGING\_ENABLED**](#RFMXLTE_ATTR_PVT_AVERAGING_ENABLED)
    - [**RFMXLTE\_ATTR\_PVT\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_PVT_AVERAGING_COUNT)
    - [**RFMXLTE\_ATTR\_PVT\_AVERAGING\_TYPE**](#RFMXLTE_ATTR_PVT_AVERAGING_TYPE)
  - [**RFMXLTE\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_BEFORE**](#RFMXLTE_ATTR_PVT_OFF_POWER_EXCLUSION_BEFORE)
  - [**RFMXLTE\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_AFTER**](#RFMXLTE_ATTR_PVT_OFF_POWER_EXCLUSION_AFTER)
  - [**RFMXLTE\_ATTR\_PVT\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_PVT_ALL_TRACES_ENABLED)
  - [**RFMXLTE\_ATTR\_PVT\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXLTE_ATTR_PVT_NUMBER_OF_ANALYSIS_THREADS)
  - [**Tesults**](#pvt-results)
    - [**RFMXLTE\_ATTR\_PVT\_RESULTS\_MEASUREMENT\_STATUS**](#RFMXLTE_ATTR_PVT_RESULTS_MEASUREMENT_STATUS)
    - [**RFMXLTE\_ATTR\_PVT\_RESULTS\_MEAN\_ABSOLUTE\_OFF\_POWER\_BEFORE**](#RFMXLTE_ATTR_PVT_RESULTS_MEAN_ABSOLUTE_OFF_POWER_BEFORE)
    - [**RFMXLTE\_ATTR\_PVT\_RESULTS\_MEAN\_ABSOLUTE\_OFF\_POWER\_AFTER**](#RFMXLTE_ATTR_PVT_RESULTS_MEAN_ABSOLUTE_OFF_POWER_AFTER)
    - [**RFMXLTE\_ATTR\_PVT\_RESULTS\_MEAN\_ABSOLUTE\_ON\_POWER**](#RFMXLTE_ATTR_PVT_RESULTS_MEAN_ABSOLUTE_ON_POWER)
    - [**RFMXLTE\_ATTR\_PVT\_RESULTS\_BURST\_WIDTH**](#RFMXLTE_ATTR_PVT_RESULTS_BURST_WIDTH)
# **RFMXLTE\_ATTR\_PVT\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the power versus time (PVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_PVTGetMeasurementEnabled<br>Set Function: RFmxLTE\_PVTSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_PVT\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the method for performing the power versus time (PVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about multi acquisition PVT.<br><br>The default value is RFMXLTE\_VAL\_PVT\_MEASUREMENT\_METHOD\_NORMAL.<br><br>Get Function: RFmxLTE\_PVTGetMeasurementMethod<br>Set Function: RFmxLTE\_PVTSetMeasurementMethod|
|**Values:**||

|RFMXLTE\_VAL\_PVT\_MEASUREMENT\_METHOD\_NORMAL (0)|The measurement is performed using a single acquisition. Use this method when a high dynamic range is not required. |
| :- | :- |
|RFMXLTE\_VAL\_PVT\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1)|The measurement is performed using two acquisitions. Use this method when a higher dynamic range is desirable over the measurement speed. Supported Devices: PXIe-5644/5645/5646, PXIe-5840/5841 |

|||
| :- | :- |

# PVT Averaging

# **RFMXLTE\_ATTR\_PVT\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the power versus time (PVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_PVT\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_PVTGetAveragingEnabled<br>Set Function: RFmxLTE\_PVTSetAveragingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_PVT\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXLTE\_VAL\_PVT\_AVERAGING\_ENABLED\_TRUE (1)|The PVT measurement uses the value of the RFMXLTE\_ATTR\_PVT\_AVERAGING\_COUNT attribute as the number of acquisitions over which the PVT measurement is averaged. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PVT\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXLTE\_ATTR\_PVT\_AVERAGING\_ENABLED attribute to RFMXLTE\_VAL\_PVT\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_PVTGetAveragingCount<br>Set Function: RFmxLTE\_PVTSetAveragingCount|

# **RFMXLTE\_ATTR\_PVT\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the power versus time (PVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_PVT\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxLTE\_PVTGetAveragingType<br>Set Function: RFmxLTE\_PVTSetAveragingType|
|**Values:**||

|RFMXLTE\_VAL\_PVT\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_PVT\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_BEFORE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the time excluded from the Off region before the burst. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about OFF power exclusion.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_PVTGetOFFPowerExclusionBefore<br>Set Function: RFmxLTE\_PVTSetOFFPowerExclusionBefore|

# **RFMXLTE\_ATTR\_PVT\_OFF\_POWER\_EXCLUSION\_AFTER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the time excluded from the Off region after the burst. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about OFF power exclusion.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_PVTGetOFFPowerExclusionAfter<br>Set Function: RFmxLTE\_PVTSetOFFPowerExclusionAfter|

# **RFMXLTE\_ATTR\_PVT\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the power versus time (PVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_PVTGetAllTracesEnabled<br>Set Function: RFmxLTE\_PVTSetAllTracesEnabled|

# **RFMXLTE\_ATTR\_PVT\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the power versus time (PVT) measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_PVTGetNumberOfAnalysisThreads<br>Set Function: RFmxLTE\_PVTSetNumberOfAnalysisThreads|

# PVT Results

# **RFMXLTE\_ATTR\_PVT\_RESULTS\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Returns the measurement status indicating whether the power before and after the burst is within the standard defined limit.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about measurement status.<br><br>Get Function: RFmxLTE\_PVTGetResultsMeasurementStatus|
|**Values:**||

|RFMXLTE\_VAL\_PVT\_RESULTS\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXLTE\_VAL\_PVT\_RESULTS\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PVT\_RESULTS\_MEAN\_ABSOLUTE\_OFF\_POWER\_BEFORE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean power in the segment before the captured burst. The segment is defined as one subframe prior to the burst for the FDD mode and 10 SC-FDMA symbols prior to the burst for the TDD mode. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about OFF Power.<br><br>Get Function: RFmxLTE\_PVTGetResultsMeanAbsoluteOFFPowerBefore|

# **RFMXLTE\_ATTR\_PVT\_RESULTS\_MEAN\_ABSOLUTE\_OFF\_POWER\_AFTER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean power in the segment after the captured burst. This value is expressed in dBm.<br><br>The segment is defined as one subframe long, excluding a transient period of 20 Î¼s at the beginning. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about OFF Power.<br><br>Get Function: RFmxLTE\_PVTGetResultsMeanAbsoluteOFFPowerAfter|

# **RFMXLTE\_ATTR\_PVT\_RESULTS\_MEAN\_ABSOLUTE\_ON\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the average power of the subframes within the captured burst.<br><br>The average power excludes the transient period of 20 Î¼s at the beginning. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_PVTGetResultsMeanAbsoluteONPower|

# **RFMXLTE\_ATTR\_PVT\_RESULTS\_BURST\_WIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the width of the captured burst. This value is expressed in seconds.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_PVTGetResultsBurstWidth|

