# Cdf Attributes
  - [**RFMXSPECAN\_ATTR\_CCDF\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_CCDF_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_CCDF\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_CCDF_MEASUREMENT_INTERVAL)
  - [**RFMXSPECAN\_ATTR\_CCDF\_NUMBER\_OF\_RECORDS**](#RFMXSPECAN_ATTR_CCDF_NUMBER_OF_RECORDS)
  - [**RBW Filter**](#cdf-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_CCDF_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_CCDF_RBW_FILTER_TYPE)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RBW\_FILTER\_RRC\_ALPHA**](#RFMXSPECAN_ATTR_CCDF_RBW_FILTER_RRC_ALPHA)
  - [**Threshold**](#cdf-threshold)
    - [**RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_ENABLED**](#RFMXSPECAN_ATTR_CCDF_THRESHOLD_ENABLED)
    - [**RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_TYPE**](#RFMXSPECAN_ATTR_CCDF_THRESHOLD_TYPE)
    - [**RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_LEVEL**](#RFMXSPECAN_ATTR_CCDF_THRESHOLD_LEVEL)
  - [**RFMXSPECAN\_ATTR\_CCDF\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_CCDF_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_CCDF\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_CCDF_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#cdf-results)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_MEAN\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_MEAN_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_MEAN\_POWER\_PERCENTILE**](#RFMXSPECAN_ATTR_CCDF_RESULTS_MEAN_POWER_PERCENTILE)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_TEN\_PERCENT\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_TEN_PERCENT_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_PERCENT\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_ONE_PERCENT_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_TENTH\_PERCENT\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_ONE_TENTH_PERCENT_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_HUNDREDTH\_PERCENT\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_ONE_HUNDREDTH_PERCENT_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_THOUSANDTH\_PERCENT\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_ONE_THOUSANDTH_PERCENT_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_TEN\_THOUSANDTH\_PERCENT\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_ONE_TEN_THOUSANDTH_PERCENT_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_PEAK\_POWER**](#RFMXSPECAN_ATTR_CCDF_RESULTS_PEAK_POWER)
    - [**RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_MEASURED\_SAMPLES\_COUNT**](#RFMXSPECAN_ATTR_CCDF_RESULTS_MEASURED_SAMPLES_COUNT)
# **RFMXSPECAN\_ATTR\_CCDF\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the CCDF measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_CCDFGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_CCDFSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_CCDF\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition time for the CCDF measurement. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_CCDFGetMeasurementInterval<br>Set Function: RFmxSpecAn\_CCDFSetMeasurementInterval|

# **RFMXSPECAN\_ATTR\_CCDF\_NUMBER\_OF\_RECORDS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for the CCDF measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_CCDFGetNumberOfRecords<br>Set Function: RFmxSpecAn\_CCDFSetNumberOfRecords|

# Cdf RBW Filter

# **RFMXSPECAN\_ATTR\_CCDF\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to measure the signal. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 100 kHz.<br><br>Get Function: RFmxSpecAn\_CCDFGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_CCDFSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_CCDF\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_NONE.<br><br>Get Function: RFmxSpecAn\_CCDFGetRBWFilterType<br>Set Function: RFmxSpecAn\_CCDFSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by the RFMXSPECAN\_ATTR\_CCDF\_RBW\_FILTER\_RRC\_ALPHA attribute is used as the RBW filter. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CCDF\_RBW\_FILTER\_RRC\_ALPHA**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the roll-off factor for the root-raised-cosine (RRC) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.1.<br><br>Get Function: RFmxSpecAn\_CCDFGetRBWFilterRRCAlpha<br>Set Function: RFmxSpecAn\_CCDFSetRBWFilterRRCAlpha|

# Cdf Threshold

# **RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable thresholding of the acquired samples to be used for the CCDF measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_CCDFGetThresholdEnabled<br>Set Function: RFmxSpecAn\_CCDFSetThresholdEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the CCDF measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_LEVEL attribute are considered for the CCDF measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the reference for the power level used for thresholding.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_TYPE\_RELATIVE.<br><br>Get Function: RFmxSpecAn\_CCDFGetThresholdType<br>Set Function: RFmxSpecAn\_CCDFSetThresholdType|
|**Values:**||

|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies either the relative or absolute threshold power level based on the value of the RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_TYPE attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -20.<br><br>Get Function: RFmxSpecAn\_CCDFGetThresholdLevel<br>Set Function: RFmxSpecAn\_CCDFSetThresholdLevel|

# **RFMXSPECAN\_ATTR\_CCDF\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the CCDF measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_CCDFGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_CCDFSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_CCDF\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for CCDF measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_CCDFGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_CCDFSetNumberOfAnalysisThreads|

# Cdf Results

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_MEAN\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the average power of all the samples. This value is expressed in dBm. If you set the RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_TRUE, samples above the threshold are measured.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsMeanPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_MEAN\_POWER\_PERCENTILE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the percentage of samples that have more power than the mean power.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsMeanPowerPercentile|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_TEN\_PERCENT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the power above the mean power, over which 10% of the total samples in the signal are present. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsTenPercentPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_PERCENT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the power above the mean power, over which 1% of the total samples in the signal are present. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsOnePercentPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_TENTH\_PERCENT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the power above the mean power, over which 0.1% of the total samples in the signal are present. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsOneTenthPercentPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_HUNDREDTH\_PERCENT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the power above the mean power, over which 0.01% of the total samples in the signal are present. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsOneHundredthPercentPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_THOUSANDTH\_PERCENT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the power above the mean power, over which 0.001% of the total samples in the signal are present. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsOneThousandthPercentPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_ONE\_TEN\_THOUSANDTH\_PERCENT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the power above the mean power, over which 0.0001% of the total samples in the signal are present. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsOneTenThousandthPercentPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak power of the acquired signal, relative to the mean power.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsPeakPower|

# **RFMXSPECAN\_ATTR\_CCDF\_RESULTS\_MEASURED\_SAMPLES\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Returns the total number of samples measured. The total number of samples includes only the samples above the threshold, when you set the RFMXSPECAN\_ATTR\_CCDF\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CCDFGetResultsMeasuredSampleCount|

