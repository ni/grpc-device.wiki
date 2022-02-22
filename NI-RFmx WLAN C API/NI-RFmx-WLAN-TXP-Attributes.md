# TXP Attributes
  - [**RFMXWLAN\_ATTR\_TXP\_MEASUREMENT\_ENABLED**](#RFMXWLAN_ATTR_TXP_MEASUREMENT_ENABLED)
  - [**RFMXWLAN\_ATTR\_TXP\_MAXIMUM\_MEASUREMENT\_INTERVAL**](#RFMXWLAN_ATTR_TXP_MAXIMUM_MEASUREMENT_INTERVAL)
  - [**RFMXWLAN\_ATTR\_TXP\_BURST\_DETECTION\_ENABLED**](#RFMXWLAN_ATTR_TXP_BURST_DETECTION_ENABLED)
  - [**Averaging**](#txp-averaging)
    - [**RFMXWLAN\_ATTR\_TXP\_AVERAGING\_ENABLED**](#RFMXWLAN_ATTR_TXP_AVERAGING_ENABLED)
    - [**RFMXWLAN\_ATTR\_TXP\_AVERAGING\_COUNT**](#RFMXWLAN_ATTR_TXP_AVERAGING_COUNT)
  - [**RFMXWLAN\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**](#RFMXWLAN_ATTR_TXP_ALL_TRACES_ENABLED)
  - [**RFMXWLAN\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXWLAN_ATTR_TXP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#txp-results)
    - [**RFMXWLAN\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_TXP_RESULTS_AVERAGE_POWER_MEAN)
    - [**RFMXWLAN\_ATTR\_TXP\_RESULTS\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_TXP_RESULTS_PEAK_POWER_MAXIMUM)
# **RFMXWLAN\_ATTR\_TXP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable the transmit power (TXP) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_TXPGetMeasurementEnabled<br>Set Function: RFmxWLAN\_TXPSetMeasurementEnabled|

# **RFMXWLAN\_ATTR\_TXP\_MAXIMUM\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the maximum measurement interval. This value is expressed in seconds.<br><br>When you set the RFMXWLAN\_ATTR\_TXP\_BURST\_DETECTION\_ENABLED attribute to RFMXWLAN\_VAL\_TXP\_BURST\_DETECTION\_ENABLED\_TRUE, the measurement interval used is equal to the smaller of the duration of the WLAN packet under analysis or the value you set for this attribute. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxWLAN\_TXPGetMaximumMeasurementInterval<br>Set Function: RFmxWLAN\_TXPSetMaximumMeasurementInterval|

# **RFMXWLAN\_ATTR\_TXP\_BURST\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement detects the start and the end of a WLAN packet automatically.<br><br>When you set this attribute to True, the measurement interval used is equal to the smaller of the duration of the WLAN packet under analysis or the value you set for the RFMXWLAN\_ATTR\_TXP\_MAXIMUM\_MEASUREMENT\_INTERVAL attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_TXP\_BURST\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_TXPGetBurstDetectionEnabled<br>Set Function: RFmxWLAN\_TXPSetBurstDetectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_TXP\_BURST\_DETECTION\_ENABLED\_FALSE (0)|Disables burst detection. |
| :- | :- |
|RFMXWLAN\_VAL\_TXP\_BURST\_DETECTION\_ENABLED\_TRUE (1)|Enables burst detection. |

| :- | :- |

# TXP Averaging

# **RFMXWLAN\_ATTR\_TXP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_TXPGetAveragingEnabled<br>Set Function: RFmxWLAN\_TXPSetAveragingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE (1)|The TXP measurement uses the RFMXWLAN\_ATTR\_TXP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the TXP measurement is averaged. |

| :- | :- |

# **RFMXWLAN\_ATTR\_TXP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXWLAN\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxWLAN\_TXPGetAveragingCount<br>Set Function: RFmxWLAN\_TXPSetAveragingCount|

# **RFMXWLAN\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_TXPGetAllTracesEnabled<br>Set Function: RFmxWLAN\_TXPSetAllTracesEnabled|

# **RFMXWLAN\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for TXP measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_TXPGetNumberOfAnalysisThreads<br>Set Function: RFmxWLAN\_TXPSetNumberOfAnalysisThreads|

# TXP Results

# **RFMXWLAN\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the acquired signal. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the average power computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_TXPGetResultsAveragePowerMean|

# **RFMXWLAN\_ATTR\_TXP\_RESULTS\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the acquired signal. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum value of the peak power computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_TXPGetResultsPeakPowerMaximum|

