# Frequency Range Attributes
  - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_MEASUREMENT\_ENABLED**](#RFMXBT_ATTR_FREQUENCY_RANGE_MEASUREMENT_ENABLED)
  - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_SPAN**](#RFMXBT_ATTR_FREQUENCY_RANGE_SPAN)
  - [**Averaging**](#frequency-range-averaging)
    - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_AVERAGING\_ENABLED**](#RFMXBT_ATTR_FREQUENCY_RANGE_AVERAGING_ENABLED)
    - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_AVERAGING\_COUNT**](#RFMXBT_ATTR_FREQUENCY_RANGE_AVERAGING_COUNT)
  - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_ALL\_TRACES\_ENABLED**](#RFMXBT_ATTR_FREQUENCY_RANGE_ALL_TRACES_ENABLED)
  - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXBT_ATTR_FREQUENCY_RANGE_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#frequency-range-results)
    - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_RESULTS\_HIGH\_FREQUENCY**](#RFMXBT_ATTR_FREQUENCY_RANGE_RESULTS_HIGH_FREQUENCY)
    - [**RFMXBT\_ATTR\_FREQUENCY\_RANGE\_RESULTS\_LOW\_FREQUENCY**](#RFMXBT_ATTR_FREQUENCY_RANGE_RESULTS_LOW_FREQUENCY)
# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable the FrequencyRange measurement specified in the section 4.5.4 of the Bluetooth Test Specification v5.1.0. This measurement is valid only for basic rate (BR) packets.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_FrequencyRangeGetMeasurementEnabled<br>Set Function: RFmxBT\_FrequencyRangeSetMeasurementEnabled|

# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_SPAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the span for the FrequencyRange measurement. This value is expressed in Hz. You must adjust the span according the center frequency as specified in section 4.5.4 of the Bluetooth Test Specification v5.1.0. It is recommended to use the span of 6 MHz for a center frequency of 2.402 GHz and 10 MHz for a center frequency of 2.48 GHz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 MHz.<br><br>Get Function: RFmxBT\_FrequencyRangeGetSpan<br>Set Function: RFmxBT\_FrequencyRangeSetSpan|

# Frequency Range Averaging

# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the FrequencyRange measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FREQUENCY\_RANGE\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxBT\_FrequencyRangeGetAveragingEnabled<br>Set Function: RFmxBT\_FrequencyRangeSetAveragingEnabled|
|**Values:**||

|RFMXBT\_VAL\_FREQUENCY\_RANGE\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXBT\_VAL\_FREQUENCY\_RANGE\_AVERAGING\_ENABLED\_TRUE (1)|The FrequencyRange measurement uses the RFMXBT\_ATTR\_FREQUENCY\_RANGE\_AVERAGING\_COUNT attribute as the number of acquisitions over which the FrequencyRange measurement is averaged. |

| :- | :- |

# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXBT\_ATTR\_FREQUENCY\_RANGE\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_FREQUENCY\_RANGE\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxBT\_FrequencyRangeGetAveragingCount<br>Set Function: RFmxBT\_FrequencyRangeSetAveragingCount|

# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable all the traces for FrequencyRange measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_FrequencyRangeGetAllTracesEnabled<br>Set Function: RFmxBT\_FrequencyRangeSetAllTracesEnabled|

# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the frequency range measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxBT\_FrequencyRangeGetNumberOfAnalysisThreads<br>Set Function: RFmxBT\_FrequencyRangeSetNumberOfAnalysisThreads|

# Frequency Range Results

# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_RESULTS\_HIGH\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the highest frequency above the center frequency at which the transmit power drops below -30 dBm measured in a 100 kHz bandwidth. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_FrequencyRangeGetResultsHighFrequency|

# **RFMXBT\_ATTR\_FREQUENCY\_RANGE\_RESULTS\_LOW\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the lowest frequency below the center frequency at which the transmit power drops below -30 dBm measured in a 100 kHz bandwidth. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_FrequencyRangeGetResultsLowFrequency|

