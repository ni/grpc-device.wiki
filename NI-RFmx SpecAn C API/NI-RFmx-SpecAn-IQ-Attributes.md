# IQ Attributes
  - [**RFMXSPECAN\_ATTR\_IQ\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_IQ_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_IQ\_SAMPLE\_RATE**](#RFMXSPECAN_ATTR_IQ_SAMPLE_RATE)
  - [**RFMXSPECAN\_ATTR\_IQ\_ACQUISITION\_TIME**](#RFMXSPECAN_ATTR_IQ_ACQUISITION_TIME)
  - [**RFMXSPECAN\_ATTR\_IQ\_PRETRIGGER\_TIME**](#RFMXSPECAN_ATTR_IQ_PRETRIGGER_TIME)
  - [**Bandwidth**](#iq-bandwidth)
    - [**RFMXSPECAN\_ATTR\_IQ\_BANDWIDTH\_AUTO**](#RFMXSPECAN_ATTR_IQ_BANDWIDTH_AUTO)
    - [**RFMXSPECAN\_ATTR\_IQ\_BANDWIDTH**](#RFMXSPECAN_ATTR_IQ_BANDWIDTH)
  - [**RFMXSPECAN\_ATTR\_IQ\_NUMBER\_OF\_RECORDS**](#RFMXSPECAN_ATTR_IQ_NUMBER_OF_RECORDS)
  - [**RFMXSPECAN\_ATTR\_IQ\_DELETE\_RECORD\_ON\_FETCH**](#RFMXSPECAN_ATTR_IQ_DELETE_RECORD_ON_FETCH)
# **RFMXSPECAN\_ATTR\_IQ\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the I/Q measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_IQGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_IQSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_IQ\_SAMPLE\_RATE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition sample rate. This value is expressed in samples per second (S/s).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 50 MS/s.<br><br>Get Function: RFmxSpecAn\_IQGetSampleRate<br>Set Function: RFmxSpecAn\_IQSetSampleRate|

# **RFMXSPECAN\_ATTR\_IQ\_ACQUISITION\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition time for the I/Q measurement. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_IQGetAcquisitionTime<br>Set Function: RFmxSpecAn\_IQSetAcquisitionTime|

# **RFMXSPECAN\_ATTR\_IQ\_PRETRIGGER\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the pretrigger time for the I/Q measurement. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_IQGetPretriggerTime<br>Set Function: RFmxSpecAn\_IQSetPretriggerTime|

# IQ Bandwidth

# **RFMXSPECAN\_ATTR\_IQ\_BANDWIDTH\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the minimum acquisition bandwidth.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxSpecAn\_IQGetBandwidthAuto<br>Set Function: RFmxSpecAn\_IQSetBandwidthAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the value of the RFMXSPECAN\_ATTR\_IQ\_BANDWIDTH attribute as the minimum acquisition bandwidth. |
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement uses 0.8 \* sample rate as the minimum signal bandwidth. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IQ\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the minimum acquisition bandwidth when you set the RFMXSPECAN\_ATTR\_IQ\_BANDWIDTH\_AUTO attribute to RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_IQGetBandwidth<br>Set Function: RFmxSpecAn\_IQSetBandwidth|

# **RFMXSPECAN\_ATTR\_IQ\_NUMBER\_OF\_RECORDS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of records to acquire.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_IQGetNumberOfRecords<br>Set Function: RFmxSpecAn\_IQSetNumberOfRecords|

# **RFMXSPECAN\_ATTR\_IQ\_DELETE\_RECORD\_ON\_FETCH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement deletes the fetched record.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_IQ\_DELETE\_RECORD\_ON\_FETCH\_TRUE.<br><br>Get Function: RFmxSpecAn\_IQGetDeleteRecordOnFetch<br>Set Function: RFmxSpecAn\_IQSetDeleteRecordOnFetch|
|**Values:**||

|RFMXSPECAN\_VAL\_IQ\_DELETE\_RECORD\_ON\_FETCH\_FALSE (0)|The measurement does not delete the fetched record. |
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_DELETE\_RECORD\_ON\_FETCH\_TRUE (1)|The measurement deletes the fetched record. |

|||
| :- | :- |

