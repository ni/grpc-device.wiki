# TXP Attributes
  - [**RFMXNR\_ATTR\_TXP\_MEASUREMENT\_ENABLED**](#RFMXNR_ATTR_TXP_MEASUREMENT_ENABLED)
  - [**RFMXNR\_ATTR\_TXP\_MEASUREMENT\_OFFSET**](#RFMXNR_ATTR_TXP_MEASUREMENT_OFFSET)
  - [**RFMXNR\_ATTR\_TXP\_MEASUREMENT\_INTERVAL**](#RFMXNR_ATTR_TXP_MEASUREMENT_INTERVAL)
  - [**Averaging**](#txp-averaging)
    - [**RFMXNR\_ATTR\_TXP\_AVERAGING\_ENABLED**](#RFMXNR_ATTR_TXP_AVERAGING_ENABLED)
    - [**RFMXNR\_ATTR\_TXP\_AVERAGING\_COUNT**](#RFMXNR_ATTR_TXP_AVERAGING_COUNT)
  - [**RFMXNR\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**](#RFMXNR_ATTR_TXP_ALL_TRACES_ENABLED)
  - [**RFMXNR\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXNR_ATTR_TXP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#results)
    - [**RFMXNR\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MEAN**](#RFMXNR_ATTR_TXP_RESULTS_AVERAGE_POWER_MEAN)
    - [**RFMXNR\_ATTR\_TXP\_RESULTS\_PEAK\_POWER\_MAXIMUM**](#RFMXNR_ATTR_TXP_RESULTS_PEAK_POWER_MAXIMUM)
# **RFMXNR\_ATTR\_TXP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_TXPGetMeasurementEnabled<br>Set Function: RFmxNR\_TXPSetMeasurementEnabled|

# **RFMXNR\_ATTR\_TXP\_MEASUREMENT\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the measurement offset to skip from the start of acquired waveform for TXP measurement. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_TXPGetMeasurementOffset<br>Set Function: RFmxNR\_TXPSetMeasurementOffset|

# **RFMXNR\_ATTR\_TXP\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the measurement interval. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxNR\_TXPGetMeasurementInterval<br>Set Function: RFmxNR\_TXPSetMeasurementInterval|

# TXP Averaging

# **RFMXNR\_ATTR\_TXP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_TXPGetAveragingEnabled<br>Set Function: RFmxNR\_TXPSetAveragingEnabled|
|**Values:**||

|RFMXNR\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE (0)|The number of acquisitions is 1. |
| :- | :- |
|RFMXNR\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the RFMXNR\_ATTR\_TXP\_AVERAGING\_COUNT for the number of acquisitions over which the measurement is averaged. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_TXP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when RFMXNR\_ATTR\_TXP\_AVERAGING\_ENABLED is RFMXNR\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_TXPGetAveragingCount<br>Set Function: RFmxNR\_TXPSetAveragingCount|

# **RFMXNR\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Enables the traces to be stored and retrieved after the TXP measurement is performed.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_TXPGetAllTracesEnabled<br>Set Function: RFmxNR\_TXPSetAllTracesEnabled|

# **RFMXNR\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism inside TXP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The number of threads must range from 1 to the number of physical cores. The default value is 1. <br><br>The number of threads set used in calculations is not guaranteed. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>Get Function: RFmxNR\_TXPGetNumberOfAnalysisThreads<br>Set Function: RFmxNR\_TXPSetNumberOfAnalysisThreads|

# Results

# **RFMXNR\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the average power of the acquired signal.<br><br>When you set the RFMXNR\_ATTR\_TXP\_AVERAGING\_ENABLED to RFMXNR\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the max of the peak power computed for each averaging count. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is dBm.<br><br>Get Function: RFmxNR\_TXPGetResultsAveragePowerMean|

# **RFMXNR\_ATTR\_TXP\_RESULTS\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the peak power of the acquired signal.<br><br>When you set the RFMXNR\_ATTR\_TXP\_AVERAGING\_ENABLED to RFMXNR\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the average power computed for each averaging count. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is dBm.<br><br>Get Function: RFmxNR\_TXPGetResultsPeakPowerMaximum|

