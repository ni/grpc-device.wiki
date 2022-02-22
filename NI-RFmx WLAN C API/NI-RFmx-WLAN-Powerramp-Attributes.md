# PowerRamp Attributes
  - [**RFMXWLAN\_ATTR\_POWERRAMP\_MEASUREMENT\_ENABLED**](#RFMXWLAN_ATTR_POWERRAMP_MEASUREMENT_ENABLED)
  - [**RFMXWLAN\_ATTR\_POWERRAMP\_ACQUISITION\_LENGTH**](#RFMXWLAN_ATTR_POWERRAMP_ACQUISITION_LENGTH)
  - [**Averaging**](#PowerRamp-averaging)
    - [**RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_ENABLED**](#RFMXWLAN_ATTR_POWERRAMP_AVERAGING_ENABLED)
    - [**RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_COUNT**](#RFMXWLAN_ATTR_POWERRAMP_AVERAGING_COUNT)
  - [**RFMXWLAN\_ATTR\_POWERRAMP\_ALL\_TRACES\_ENABLED**](#RFMXWLAN_ATTR_POWERRAMP_ALL_TRACES_ENABLED)
  - [**RFMXWLAN\_ATTR\_POWERRAMP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXWLAN_ATTR_POWERRAMP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#PowerRamp-results)
    - [**RFMXWLAN\_ATTR\_POWERRAMP\_RESULTS\_RISE\_TIME\_MEAN**](#RFMXWLAN_ATTR_POWERRAMP_RESULTS_RISE_TIME_MEAN)
    - [**RFMXWLAN\_ATTR\_POWERRAMP\_RESULTS\_FALL\_TIME\_MEAN**](#RFMXWLAN_ATTR_POWERRAMP_RESULTS_FALL_TIME_MEAN)
# **RFMXWLAN\_ATTR\_POWERRAMP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable PowerRamp measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_PowerRampGetMeasurementEnabled<br>Set Function: RFmxWLAN\_PowerRampSetMeasurementEnabled|

# **RFMXWLAN\_ATTR\_POWERRAMP\_ACQUISITION\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the duration of the signal to be acquired for the PowerRamp measurement. This value is expressed in seconds.<br><br>You must set this to a value that is greater than or equal to the duration of the PPDU under analysis, so that the acquired signal contains both rising and falling power ramp transitions.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxWLAN\_PowerRampGetAcquisitionLength<br>Set Function: RFmxWLAN\_PowerRampSetAcquisitionLength|

# PowerRamp Averaging

# **RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies if averaging is enabled for PowerRamp measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_PowerRampGetAveragingEnabled<br>Set Function: RFmxWLAN\_PowerRampSetAveragingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_COUNT attribute as the number of acquisitions using which the results are averaged. |

| :- | :- |

# **RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxWLAN\_PowerRampGetAveragingCount<br>Set Function: RFmxWLAN\_PowerRampSetAveragingCount|

# **RFMXWLAN\_ATTR\_POWERRAMP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable all the traces computed by the PowerRamp measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_PowerRampGetAllTracesEnabled<br>Set Function: RFmxWLAN\_PowerRampSetAllTracesEnabled|

# **RFMXWLAN\_ATTR\_POWERRAMP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for PowerRamp measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_PowerRampGetNumberOfAnalysisThreads<br>Set Function: RFmxWLAN\_PowerRampSetNumberOfAnalysisThreads|

# PowerRamp Results

# **RFMXWLAN\_ATTR\_POWERRAMP\_RESULTS\_RISE\_TIME\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the power-ramp rise time of the burst. This value is expressed in seconds.<br><br>This measurement is performed in accordance with section 16.3.7.7 of IEEE Standard 802.11-2016.<br><br>When you set the RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the rise time results computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_PowerRampGetResultsRiseTimeMean|

# **RFMXWLAN\_ATTR\_POWERRAMP\_RESULTS\_FALL\_TIME\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the power-ramp fall time of the burst. This value is expressed in seconds.<br><br>This measurement is performed in accordance with section 16.3.7.7 of IEEE Standard 802.11-2016.<br><br>When you set the RFMXWLAN\_ATTR\_POWERRAMP\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_POWERRAMP\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the fall time results computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_PowerRampGetResultsFallTimeMean|

