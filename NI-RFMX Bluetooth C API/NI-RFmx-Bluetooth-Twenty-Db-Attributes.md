# Twenty Db Attributes
  - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_MEASUREMENT\_ENABLED**](#RFMXBT_ATTR_20DB_BANDWIDTH_MEASUREMENT_ENABLED)
  - [**Averaging**](#twenty-db-averaging)
    - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_AVERAGING\_ENABLED**](#RFMXBT_ATTR_20DB_BANDWIDTH_AVERAGING_ENABLED)
    - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_AVERAGING\_COUNT**](#RFMXBT_ATTR_20DB_BANDWIDTH_AVERAGING_COUNT)
  - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_ALL\_TRACES\_ENABLED**](#RFMXBT_ATTR_20DB_BANDWIDTH_ALL_TRACES_ENABLED)
  - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXBT_ATTR_20DB_BANDWIDTH_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#twenty-db-results)
    - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_PEAK\_POWER**](#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_PEAK_POWER)
    - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_BANDWIDTH**](#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_BANDWIDTH)
    - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_HIGH\_FREQUENCY**](#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_HIGH_FREQUENCY)
    - [**RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_LOW\_FREQUENCY**](#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_LOW_FREQUENCY)
# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable the 20dBBandwidth measurement specified in section 4.5.5 of the Bluetooth Test Specification v5.1.0. The measurement uses a span of 3 MHz internally. This measurement is valid only for basic rate (BR) packets.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_20dBBandwidthGetMeasurementEnabled<br>Set Function: RFmxBT\_20dBBandwidthSetMeasurementEnabled|

# Twenty Db Averaging

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the 20dBBandwidth measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_20DB\_BANDWIDTH\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxBT\_20dBBandwidthGetAveragingEnabled<br>Set Function: RFmxBT\_20dBBandwidthSetAveragingEnabled|
|**Values:**||

|RFMXBT\_VAL\_20DB\_BANDWIDTH\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXBT\_VAL\_20DB\_BANDWIDTH\_AVERAGING\_ENABLED\_TRUE (1)|The 20dBBandwidth measurement uses the RFMXBT\_ATTR\_20DB\_BANDWIDTH\_AVERAGING\_COUNT attribute as the number of acquisitions over which the 20dBBandwidth measurement is averaged. |

| :- | :- |

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXBT\_ATTR\_20DB\_BANDWIDTH\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_20DB\_BANDWIDTH\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxBT\_20dBBandwidthGetAveragingCount<br>Set Function: RFmxBT\_20dBBandwidthSetAveragingCount|

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable all the traces for the 20dBBandwidth measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_20dBBandwidthGetAllTracesEnabled<br>Set Function: RFmxBT\_20dBBandwidthSetAllTracesEnabled|

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the 20dB bandwidth measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxBT\_20dBBandwidthGetNumberOfAnalysisThreads<br>Set Function: RFmxBT\_20dBBandwidthSetNumberOfAnalysisThreads|

# Twenty Db Results

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak power of the measured spectrum. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_20dBBandwidthGetResultsPeakPower|

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the 20dB bandwidth of the received signal. It is computed as the difference between 20dBBandwidth Results High Freq and 20dBBandwidth Results Low Freq. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_20dBBandwidthGetResultsBandwidth|

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_HIGH\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the highest frequency above the center frequency at which the transmit power drops 20 dB below the peak power. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_20dBBandwidthGetResultsHighFrequency|

# **RFMXBT\_ATTR\_20DB\_BANDWIDTH\_RESULTS\_LOW\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the lowest frequency below the center frequency at which the transmit power drops 20 dB below the peak power. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_20dBBandwidthGetResultsLowFrequency|

