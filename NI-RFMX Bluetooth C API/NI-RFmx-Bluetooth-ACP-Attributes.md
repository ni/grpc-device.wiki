# ACP Attributes
  - [**RFMXBT\_ATTR\_ACP\_MEASUREMENT\_ENABLED**](#RFMXBT_ATTR_ACP_MEASUREMENT_ENABLED)
  - [**RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE**](#RFMXBT_ATTR_ACP_OFFSET_CHANNEL_MODE)
  - [**RFMXBT\_ATTR\_ACP\_NUMBER\_OF\_OFFSETS**](#RFMXBT_ATTR_ACP_NUMBER_OF_OFFSETS)
  - [**RFMXBT\_ATTR\_ACP\_OFFSET\_FREQUENCY**](#RFMXBT_ATTR_ACP_OFFSET_FREQUENCY)
  - [**RFMXBT\_ATTR\_ACP\_BURST\_SYNCHRONIZATION\_TYPE**](#RFMXBT_ATTR_ACP_BURST_SYNCHRONIZATION_TYPE)
  - [**Averaging**](#acp-averaging)
    - [**RFMXBT\_ATTR\_ACP\_AVERAGING\_ENABLED**](#RFMXBT_ATTR_ACP_AVERAGING_ENABLED)
    - [**RFMXBT\_ATTR\_ACP\_AVERAGING\_COUNT**](#RFMXBT_ATTR_ACP_AVERAGING_COUNT)
  - [**RFMXBT\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**](#RFMXBT_ATTR_ACP_ALL_TRACES_ENABLED)
  - [**RFMXBT\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXBT_ATTR_ACP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#acp-results)
    - [**RFMXBT\_ATTR\_ACP\_RESULTS\_MEASUREMENT\_STATUS**](#RFMXBT_ATTR_ACP_RESULTS_MEASUREMENT_STATUS)
    - [**RFMXBT\_ATTR\_ACP\_RESULTS\_REFERENCE\_CHANNEL\_POWER**](#RFMXBT_ATTR_ACP_RESULTS_REFERENCE_CHANNEL_POWER)
    - [**Lower Offset**](#lower-offset)
      - [**RFMXBT\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXBT\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**](#RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_RELATIVE_POWER)
      - [**RFMXBT\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_MARGIN**](#RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_MARGIN)
    - [**Upper Offset**](#upper-offset)
      - [**RFMXBT\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXBT\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**](#RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_RELATIVE_POWER)
      - [**RFMXBT\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_MARGIN**](#RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_MARGIN)
# **RFMXBT\_ATTR\_ACP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable the ACP measurement.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_ACPGetMeasurementEnabled<br>Set Function: RFmxBT\_ACPSetMeasurementEnabled|

# **RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies which offset channels are used for the measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_SYMMETRIC.<br><br>Get Function: RFmxBT\_ACPGetOffsetChannelMode<br>Set Function: RFmxBT\_ACPSetOffsetChannelMode|
|**Values:**||

|RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_SYMMETRIC (0)|Specifies that the offset channels are symmetrically located around the reference channel. The number of offsets on either side of the reference channel is specified by the RFMXBT\_ATTR\_ACP\_NUMBER\_OF\_OFFSETS attribute. In symmetric mode, the RFMX\_ATTR\_CENTER\_FREQUENCY attribute specifies the frequency of the reference channel, expressed in Hz. |
| :- | :- |
|RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_INBAND (1)|Specifies that the measurement is performed over all the channels as specified by the standard. For BR and EDR packets, 79 channels starting from 2.402GHz to 2.48GHz are used for the measurement. For LE packets, 81 channels starting from 2.401GHz to 2.481GHz are used for the measurement. In In-band mode, the RFMX\_ATTR\_CENTER\_FREQUENCY attribute specifies the frequency of acquisition which must be equal to 2.441GHz. Configure the RFMXBT\_ATTR\_CHANNEL\_NUMBER attribute to specify the frequency of the reference channel. |

| :- | :- |

# **RFMXBT\_ATTR\_ACP\_NUMBER\_OF\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the number of offset channels used on either side of the reference channel for the adjacent channel power (ACP) measurement when you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_SYMMETRIC. This attribute also returns the actual number of offsets used in the ACP measurement when you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_INBAND.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 5. Valid values are 0 to 100, inclusive.<br><br>Get Function: RFmxBT\_ACPGetNumberOfOffsets<br>Set Function: RFmxBT\_ACPSetNumberOfOffsets|

# **RFMXBT\_ATTR\_ACP\_OFFSET\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the frequency of the offset channel with respect to the reference channel frequency. This value is expressed in Hz.<br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxBT\_ACPGetOffsetFrequency|

# **RFMXBT\_ATTR\_ACP\_BURST\_SYNCHRONIZATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the type of synchronization used for detecting the start of the EDR packet in the adjacent channel power (ACP) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_ACP\_BURST\_SYNCHRONIZATION\_TYPE\_PREAMBLE.<br><br>Get Function: RFmxBT\_ACPGetBurstSynchronizationType<br>Set Function: RFmxBT\_ACPSetBurstSynchronizationType|
|**Values:**||

|RFMXBT\_VAL\_ACP\_BURST\_SYNCHRONIZATION\_TYPE\_NONE (0)|Specifies that the measurement does not perform synchronization to detect the start of the packet. |
| :- | :- |
|RFMXBT\_VAL\_ACP\_BURST\_SYNCHRONIZATION\_TYPE\_PREAMBLE (1)|Specifies that the measurement uses the preamble field bits to detect the start of the EDR packet. |
|RFMXBT\_VAL\_ACP\_BURST\_SYNCHRONIZATION\_TYPE\_SYNC\_WORD (2)|Specifies that the measurement uses the sync word to detect the start of the EDR packet. For EDR packets, the sync word is derived from the RFMXBT\_ATTR\_BD\_ADDRESS\_LAP attribute. |

| :- | :- |

# ACP Averaging

# **RFMXBT\_ATTR\_ACP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxBT\_ACPGetAveragingEnabled<br>Set Function: RFmxBT\_ACPSetAveragingEnabled|
|**Values:**||

|RFMXBT\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXBT\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the RFMXBT\_ATTR\_ACP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the ACP measurement is averaged. |

| :- | :- |

# **RFMXBT\_ATTR\_ACP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXBT\_ATTR\_ACP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxBT\_ACPGetAveragingCount<br>Set Function: RFmxBT\_ACPSetAveragingCount|

# **RFMXBT\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable all traces for the adjacent channel power (ACP) measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_ACPGetAllTracesEnabled<br>Set Function: RFmxBT\_ACPSetAllTracesEnabled|

# **RFMXBT\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for adjacent channel power (ACP) measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxBT\_ACPGetNumberOfAnalysisThreads<br>Set Function: RFmxBT\_ACPSetNumberOfAnalysisThreads|

# ACP Results

# **RFMXBT\_ATTR\_ACP\_RESULTS\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeI32|
|**Description:**|Indicates the overall measurement status based on the measurement limits specified by the standard when you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_INBAND.<br><br>The standard defines two masks, mask with exception and mask without exception. Mask with exception is more stringent than mask without exception. Refer to the ACP Results Meas Status property for more details about the exception limits. <br><br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br><br>Get Function: RFmxBT\_ACPGetResultsMeasurementStatus|
|**Values:**||

|RFMXBT\_VAL\_ACP\_RESULTS\_MEASUREMENT\_STATUS\_NOT\_APPLICABLE (-1)|This attribute returns Not Applicable when you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_SYMMETRIC. |
| :- | :- |
|RFMXBT\_VAL\_ACP\_RESULTS\_MEASUREMENT\_STATUS\_FAIL (0)|This attribute returns Fail if more than 3 offsets from offset 3 onwards fail the mask with exception or any offset channel fails the mask without exception. |
|RFMXBT\_VAL\_ACP\_RESULTS\_MEASUREMENT\_STATUS\_PASS (1)|This attribute returns Pass if all offsets except up to a maximum of 3 from offset 3 onwards do not fail the mask with exception and all offset channels do not fail the mask without exception. |

| :- | :- |

# **RFMXBT\_ATTR\_ACP\_RESULTS\_REFERENCE\_CHANNEL\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the measured power of the reference channel. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ACPGetResultsReferenceChannelPower|

# Lower Offset

# **RFMXBT\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the absolute power measured in the lower offset channel. This value is expressed in dBm.<br><br>Use 'offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_ACPGetResultsLowerOffsetAbsolutePower|

# **RFMXBT\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the relative power in the lower offset channel measured with respect to the reference channel power. This value is expressed in dB.<br><br>Use 'offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_ACPGetResultsLowerOffsetRelativePower|

# **RFMXBT\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the margin from the limit specified by the mask with exception for lower offsets. This value is expressed in dB. Margin is defined as the difference between the offset absolute power and mask with exception. This result is valid only if you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_INBAND. This attribute returns NaN if you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_SYMMETRIC.<br><br>Use 'offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_ACPGetResultsLowerOffsetMargin|

# Upper Offset

# **RFMXBT\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the absolute power measured in the upper offset channel. This value is expressed in dBm.<br><br>Use 'offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_ACPGetResultsUpperOffsetAbsolutePower|

# **RFMXBT\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the relative power in the upper offset channel measured with respect to the reference channel power. This value is expressed in dB.<br><br>Use 'offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_ACPGetResultsUpperOffsetRelativePower|

# **RFMXBT\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the margin from the limit specified by the mask with exception for upper offsets. This value is expressed in dB. Margin is defined as the difference between the offset absolute power and mask with exception. This result is valid only if you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_INBAND. This attribute returns NaN if you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_SYMMETRIC.<br><br>Use 'offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_ACPGetResultsUpperOffsetMargin|

