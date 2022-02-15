# TXP Attributes
  - [**RFMXBT\_ATTR\_TXP\_MEASUREMENT\_ENABLED**](#RFMXBT_ATTR_TXP_MEASUREMENT_ENABLED)
  - [**RFMXBT\_ATTR\_TXP\_BURST\_SYNCHRONIZATION\_TYPE**](#RFMXBT_ATTR_TXP_BURST_SYNCHRONIZATION_TYPE)
  - [**Averaging**](#txp-averaging)
    - [**RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED**](#RFMXBT_ATTR_TXP_AVERAGING_ENABLED)
    - [**RFMXBT\_ATTR\_TXP\_AVERAGING\_COUNT**](#RFMXBT_ATTR_TXP_AVERAGING_COUNT)
  - [**RFMXBT\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**](#RFMXBT_ATTR_TXP_ALL_TRACES_ENABLED)
  - [**RFMXBT\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXBT_ATTR_TXP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#txp-results)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MEAN**](#RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MEAN)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MAXIMUM**](#RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MAXIMUM)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MINIMUM**](#RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MINIMUM)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_PEAK\_POWER\_MAXIMUM**](#RFMXBT_ATTR_TXP_RESULTS_PEAK_POWER_MAXIMUM)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_PEAK\_TO\_AVERAGE\_POWER\_RATIO\_MAXIMUM**](#RFMXBT_ATTR_TXP_RESULTS_PEAK_TO_AVERAGE_POWER_RATIO_MAXIMUM)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_EDR\_GFSK\_AVERAGE\_POWER\_MEAN**](#RFMXBT_ATTR_TXP_RESULTS_EDR_GFSK_AVERAGE_POWER_MEAN)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_EDR\_DPSK\_AVERAGE\_POWER\_MEAN**](#RFMXBT_ATTR_TXP_RESULTS_EDR_DPSK_AVERAGE_POWER_MEAN)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_EDR\_DPSK\_GFSK\_AVERAGE\_POWER\_RATIO\_MEAN**](#RFMXBT_ATTR_TXP_RESULTS_EDR_DPSK_GFSK_AVERAGE_POWER_RATIO_MEAN)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_REFERENCE\_PERIOD\_AVERAGE\_POWER\_MEAN**](#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_REFERENCE_PERIOD_AVERAGE_POWER_MEAN)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_REFERENCE\_PERIOD\_PEAK\_ABSOLUTE\_POWER\_DEVIATION\_MAXIMUM**](#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_REFERENCE_PERIOD_PEAK_ABSOLUTE_POWER_DEVIATION_MAXIMUM)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_TRANSMIT\_SLOT\_AVERAGE\_POWER\_MEAN**](#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_TRANSMIT_SLOT_AVERAGE_POWER_MEAN)
    - [**RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_TRANSMIT\_SLOT\_PEAK\_ABSOLUTE\_POWER\_DEVIATION\_MAXIMUM**](#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_TRANSMIT_SLOT_PEAK_ABSOLUTE_POWER_DEVIATION_MAXIMUM)
# **RFMXBT\_ATTR\_TXP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable the transmit power (TxP) measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_TXPGetMeasurementEnabled<br>Set Function: RFmxBT\_TXPSetMeasurementEnabled|

# **RFMXBT\_ATTR\_TXP\_BURST\_SYNCHRONIZATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the type of synchronization used for detecting the start of packet in the transmit power (TXP) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_TXP\_BURST\_SYNCHRONIZATION\_TYPE\_PREAMBLE.<br><br>Get Function: RFmxBT\_TXPGetBurstSynchronizationType<br>Set Function: RFmxBT\_TXPSetBurstSynchronizationType|
|**Values:**||

|RFMXBT\_VAL\_TXP\_BURST\_SYNCHRONIZATION\_TYPE\_NONE (0)|Specifies that the measurement does not perform synchronization to detect the start of the packet. |
| :- | :- |
|RFMXBT\_VAL\_TXP\_BURST\_SYNCHRONIZATION\_TYPE\_PREAMBLE (1)|Specifies that the measurement uses the preamble field to detect the start of the packet. |
|RFMXBT\_VAL\_TXP\_BURST\_SYNCHRONIZATION\_TYPE\_SYNC\_WORD (2)|Specifies that the measurement uses sync word for the BR/EDR packets and access address for LE packets to detect the start of the packet. For BR /EDR packets, the sync word is derived from the RFMXBT\_ATTR\_BD\_ADDRESS\_LAP attribute. |

| :- | :- |

# TXP Averaging

# **RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the transmit power (TxP) measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxBT\_TXPGetAveragingEnabled<br>Set Function: RFmxBT\_TXPSetAveragingEnabled|
|**Values:**||

|RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the RFMXBT\_ATTR\_TXP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the TXP measurement is averaged. |

| :- | :- |

# **RFMXBT\_ATTR\_TXP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxBT\_TXPGetAveragingCount<br>Set Function: RFmxBT\_TXPSetAveragingCount|

# **RFMXBT\_ATTR\_TXP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable all the traces used for transmit power (TxP) measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_TXPGetAllTracesEnabled<br>Set Function: RFmxBT\_TXPSetAllTracesEnabled|

# **RFMXBT\_ATTR\_TXP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for TXP measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxBT\_TXPGetNumberOfAnalysisThreads<br>Set Function: RFmxBT\_TXPSetNumberOfAnalysisThreads|

# TXP Results

# **RFMXBT\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average powerÂ computedÂ over theÂ measurement interval. When you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE for LE packets, it will exclude guard period and all the switching slots for the average power computation.Â This value is expressed in dBm. When you setÂ the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns theÂ mean of the average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsAveragePowerMean|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average power computed over the measurement interval. When you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE for LE packets, it will exclude guard period and all the switching slots for the average power computation. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the average power results computed for each averaging count. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsAveragePowerMaximum|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_AVERAGE\_POWER\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average power computed over the measurement interval. When you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE for LE packets, it will exclude guard period and all the switching slots for the average power computation. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the minimum of the average power results computed for each averaging count. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsAveragePowerMinimum|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak power computed over the measurement interval. When you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE for LE packets, it will exclude guard period and all the switching slots for the peak power computation. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak power results computed for each averaging count. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsPeakPowerMaximum|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_PEAK\_TO\_AVERAGE\_POWER\_RATIO\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak to average power ratio computed over the measurement interval. When you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE for LE packets, it will exclude guard period and all the switching slots for the peak to average power ratio computation. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak to average power ratio results computed for each averaging count. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsPeakToAveragePowerRatioMaximum|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_EDR\_GFSK\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average power of the GFSK portion of the EDR packet. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the GFSK average power results computed for each averaging count. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsEDRGFSKAveragePowerMean|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_EDR\_DPSK\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average power of the DPSK portion of the EDR packet. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the DPSK average power results computed for each averaging count. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsEDRDPSKAveragePowerMean|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_EDR\_DPSK\_GFSK\_AVERAGE\_POWER\_RATIO\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the ratio of the average power of the DPSK portion to the average power of the GFSK portion of the EDR packet. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the DPSK GFSK average power ratio results computed for each averaging count. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsEDR\_DPSK\_GFSKAveragePowerRatioMean|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_REFERENCE\_PERIOD\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average power computed over the reference period in the CTE portion of the LE packet. This result is applicable only when you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the CTE reference period average power results computed for each averaging count. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsLECTEReferencePeriodAveragePowerMean|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_REFERENCE\_PERIOD\_PEAK\_ABSOLUTE\_POWER\_DEVIATION\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak absolute power deviation computed over the reference period in the CTE portion of the LE packet. The peak absolute power deviation is the deviation of peak power with respect to the average power in the reference period. This result is applicable only when you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE. When you set the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the CTE reference period absolute power deviation results computed for each averaging count. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_TXPGetResultsLECTEReferencePeriodPeakAbsolutePowerDeviationMaximum|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_TRANSMIT\_SLOT\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average power computed over each transmit slot in CTE portion of the LE packet. This result is applicable only when you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE. When you setÂ the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the CTE transmit slot average power results computed for each averaging count. This value is expressed in dBm.<br><br>Use 'slot(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_TXPGetResultsLECTETransmitSlotAveragePowerMean|

# **RFMXBT\_ATTR\_TXP\_RESULTS\_LE\_CTE\_TRANSMIT\_SLOT\_PEAK\_ABSOLUTE\_POWER\_DEVIATION\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak absolute power deviation computed over each transmit slot in the CTE portion of the LE packet. The peak absolute power deviation is the deviation of peak power in each transmit slot with respect to the average power in that transmit slot. This result is applicable only when you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE. When you setÂ the RFMXBT\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the CTE transmit slot absolute power deviation results computed for each averaging count. This value is expressed as a percentage.<br><br>Use 'slot(k)' as the selector string to read this result.<br><br>Get Function: RFmxBT\_TXPGetResultsLECTETransmitSlotPeakAbsolutePowerDeviationMaximum|

