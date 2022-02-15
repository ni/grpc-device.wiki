# Modacc Attributes
  - [**RFMXBT\_ATTR\_MODACC\_MEASUREMENT\_ENABLED**](#RFMXBT_ATTR_MODACC_MEASUREMENT_ENABLED)
  - [**RFMXBT\_ATTR\_MODACC\_BURST\_SYNCHRONIZATION\_TYPE**](#RFMXBT_ATTR_MODACC_BURST_SYNCHRONIZATION_TYPE)
  - [**Edr**](#modacc-edr)
    - [**RFMXBT\_ATTR\_MODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**](#RFMXBT_ATTR_MODACC_IQ_ORIGIN_OFFSET_CORRECTION_ENABLED)
  - [**Averaging**](#modacc-averaging)
    - [**RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED**](#RFMXBT_ATTR_MODACC_AVERAGING_ENABLED)
    - [**RFMXBT\_ATTR\_MODACC\_AVERAGING\_COUNT**](#RFMXBT_ATTR_MODACC_AVERAGING_COUNT)
  - [**RFMXBT\_ATTR\_MODACC\_ALL\_TRACES\_ENABLED**](#RFMXBT_ATTR_MODACC_ALL_TRACES_ENABLED)
  - [**RFMXBT\_ATTR\_MODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXBT_ATTR_MODACC_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#modacc-results)
    - [**Df1**](#df1)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_DF1AVG\_MEAN**](#RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MEAN)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_DF1AVG\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MAXIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_DF1AVG\_MINIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MINIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_DF1MAX\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_PEAK_DF1MAX_MAXIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_MINIMUM\_DF1MAX\_MINIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_MINIMUM_DF1MAX_MINIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PERCENTAGE\_OF\_SYMBOLS\_ABOVE\_DF1MAX\_THRESHOLD**](#RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_ABOVE_DF1MAX_THRESHOLD)
    - [**Df2**](#df2)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_DF2AVG\_MEAN**](#RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MEAN)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_DF2AVG\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MAXIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_DF2AVG\_MINIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MINIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_DF2MAX\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_PEAK_DF2MAX_MAXIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_MINIMUM\_DF2MAX\_MINIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_MINIMUM_DF2MAX_MINIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PERCENTAGE\_OF\_SYMBOLS\_ABOVE\_DF2MAX\_THRESHOLD**](#RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_ABOVE_DF2MAX_THRESHOLD)
    - [**Frequency Error**](#frequency-error)
      - [**Br**](#br)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_BR\_INITIAL\_FREQUENCY\_ERROR\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_BR_INITIAL_FREQUENCY_ERROR_MAXIMUM)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_BR\_PEAK\_FREQUENCY\_DRIFT\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_BR_PEAK_FREQUENCY_DRIFT_MAXIMUM)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_BR\_PEAK\_FREQUENCY\_DRIFT\_RATE\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_BR_PEAK_FREQUENCY_DRIFT_RATE_MAXIMUM)
      - [**Edr**](#modacc-frequency-error-edr)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_EDR\_HEADER\_FREQUENCY\_ERROR\_WI\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_EDR_HEADER_FREQUENCY_ERROR_WI_MAXIMUM)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_EDR\_PEAK\_FREQUENCY\_ERROR\_WI\_PLUS\_W0\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_EDR_PEAK_FREQUENCY_ERROR_WI_PLUS_W0_MAXIMUM)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_EDR\_PEAK\_FREQUENCY\_ERROR\_W0\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_EDR_PEAK_FREQUENCY_ERROR_W0_MAXIMUM)
      - [**LE**](#le)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_PEAK\_FREQUENCY\_ERROR\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_ERROR_MAXIMUM)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_INITIAL\_FREQUENCY\_DRIFT\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_LE_INITIAL_FREQUENCY_DRIFT_MAXIMUM)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_PEAK\_FREQUENCY\_DRIFT\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_DRIFT_MAXIMUM)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_PEAK\_FREQUENCY\_DRIFT\_RATE\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_DRIFT_RATE_MAXIMUM)
    - [**DEVM**](#devm)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_RMS\_DEVM\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_DEVM_MAXIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_RMS\_DEVM\_MEAN**](#RFMXBT_ATTR_MODACC_RESULTS_RMS_DEVM_MEAN)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_DEVM\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_PEAK_DEVM_MAXIMUM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_99\_PERCENT\_DEVM**](#RFMXBT_ATTR_MODACC_RESULTS_99_PERCENT_DEVM)
      - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PERCENTAGE\_OF\_SYMBOLS\_BELOW\_99\_PERCENT\_DEVM\_LIMIT**](#RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_BELOW_99_PERCENT_DEVM_LIMIT)
      - [**Magnitude Error**](#magnitude-error)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_AVERAGE\_RMS\_MAGNITUDE\_ERROR\_MEAN**](#RFMXBT_ATTR_MODACC_RESULTS_AVERAGE_RMS_MAGNITUDE_ERROR_MEAN)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_RMS\_MAGNITUDE\_ERROR\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_MAGNITUDE_ERROR_MAXIMUM)
      - [**Phase Error**](#phase-error)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_AVERAGE\_RMS\_PHASE\_ERROR\_MEAN**](#RFMXBT_ATTR_MODACC_RESULTS_AVERAGE_RMS_PHASE_ERROR_MEAN)
        - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_RMS\_PHASE\_ERROR\_MAXIMUM**](#RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_PHASE_ERROR_MAXIMUM)
    - [**RFMXBT\_ATTR\_MODACC\_RESULTS\_IQ\_ORIGIN\_OFFSET\_MEAN**](#RFMXBT_ATTR_MODACC_RESULTS_IQ_ORIGIN_OFFSET_MEAN)
# **RFMXBT\_ATTR\_MODACC\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable the ModAcc measurements. You can use this attribute to determine the modulation quality of the bluetooth transmitter.<br><br>You can perform the following sub-measurements when ModAcc measurement is enabled: DEVM on EDR packets, df1 on BR and LE packets, df2 on BR and LE packets, Frequency Error on BR, EDR, and LE packets. <br><br>The listed sub-measurements are enabled or disabled based on the value of the RFMXBT\_ATTR\_PAYLOAD\_BIT\_PATTERN attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_ModAccGetMeasurementEnabled<br>Set Function: RFmxBT\_ModAccSetMeasurementEnabled|

# **RFMXBT\_ATTR\_MODACC\_BURST\_SYNCHRONIZATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the type of synchronization used for detecting the start of packet in ModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_MODACC\_BURST\_SYNCHRONIZATION\_TYPE\_PREAMBLE.<br><br>Get Function: RFmxBT\_ModAccGetBurstSynchronizationType<br>Set Function: RFmxBT\_ModAccSetBurstSynchronizationType|
|**Values:**||

|RFMXBT\_VAL\_MODACC\_BURST\_SYNCHRONIZATION\_TYPE\_NONE (0)|Specifies that the measurement does not perform synchronization to detect the start of the packet. |
| :- | :- |
|RFMXBT\_VAL\_MODACC\_BURST\_SYNCHRONIZATION\_TYPE\_PREAMBLE (1)|Specifies that the measurement uses the preamble field to detect the start of the packet. |
|RFMXBT\_VAL\_MODACC\_BURST\_SYNCHRONIZATION\_TYPE\_SYNC\_WORD (2)|Specifies that the measurement uses sync word for the BR/EDR packets and access address for the LE packets to detect the start of the packet. For BR /EDR packets, the sync word is derived from the RFMXBT\_ATTR\_BD\_ADDRESS\_LAP attribute. |

| :- | :- |

# Modacc Edr

# **RFMXBT\_ATTR\_MODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable the I/Q origin offset correction for EDR packets. If you set this attribute to RFMXBT\_VAL\_MODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE, the DEVM results are computed after correcting for the I/Q origin offset.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_MODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxBT\_ModAccGetIQOriginOffsetCorrectionEnabled<br>Set Function: RFmxBT\_ModAccSetIQOriginOffsetCorrectionEnabled|
|**Values:**||

|RFMXBT\_VAL\_MODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_FALSE (0)|Disables the I/Q origin offset correction for EDR packets. |
| :- | :- |
|RFMXBT\_VAL\_MODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE (1)|Enables the I/Q origin offset correction for EDR packets. |

| :- | :- |

# Modacc Averaging

# **RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the ModAcc measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxBT\_ModAccGetAveragingEnabled<br>Set Function: RFmxBT\_ModAccSetAveragingEnabled|
|**Values:**||

|RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the RFMXBT\_ATTR\_MODACC\_AVERAGING\_COUNT attribute as the number of acquisitions over which the ModAcc measurement is averaged. |

| :- | :- |

# **RFMXBT\_ATTR\_MODACC\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxBT\_ModAccGetAveragingCount<br>Set Function: RFmxBT\_ModAccSetAveragingCount|

# **RFMXBT\_ATTR\_MODACC\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether to enable all the traces computed by ModAcc measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_FALSE.<br><br>Get Function: RFmxBT\_ModAccGetAllTracesEnabled<br>Set Function: RFmxBT\_ModAccSetAllTracesEnabled|

# **RFMXBT\_ATTR\_MODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the ModAcc measurement. The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxBT\_ModAccGetNumberOfAnalysisThreads<br>Set Function: RFmxBT\_ModAccSetNumberOfAnalysisThreads|

# Modacc Results

# Df1

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_DF1AVG\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the df1avg value computed on the signal. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the df1avg results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results. <br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsDf1avgMean|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_DF1AVG\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the df1avg value computed on the signal. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the df1avg results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsDf1avgMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_DF1AVG\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the df1avg value computed on the signal. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the minimum of the df1avg results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsDf1avgMinimum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_DF1MAX\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak df1max value computed on the signal. The measurement computes df1max deviation values on a packet and reports the peak value. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak df1max results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsPeakDf1maxMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_MINIMUM\_DF1MAX\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the minimum df1max value computed on the signal. The measurement computes df1max deviation values on a packet and reports the minimum value. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the minimum of the Min df1max results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsMinimumDf1maxMinimum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PERCENTAGE\_OF\_SYMBOLS\_ABOVE\_DF1MAX\_THRESHOLD**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the percentage of symbols with df1max values that are greater than the df1max threshold defined by the standard. This result is valid only for the LE packet with a data rate of 125 Kbps. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it computes this result using the df1max values from all averaging counts. This value expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsPercentageOfSymbolsAboveDf1maxThreshold|

# Df2

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_DF2AVG\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the df2avg value computed on the signal. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the df2avg results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsDf2avgMean|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_DF2AVG\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the df2avg value computed on the signal. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the df2avg results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsDf2avgMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_DF2AVG\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the df2avg value computed on the signal. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the minimum of the df2avg results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsDf2avgMinimum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_DF2MAX\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak df2max value computed on the signal. The measurement computes df2max deviation values on a packet and reports the peak value. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak df2max results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsPeakDf2maxMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_MINIMUM\_DF2MAX\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the minimum df2max value computed on the signal. The measurement computes df2max deviation values on a packet and reports the minimum value. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the minimum of the Min df2max results computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsMinimumDf2maxMinimum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PERCENTAGE\_OF\_SYMBOLS\_ABOVE\_DF2MAX\_THRESHOLD**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the percentage of symbols with df2max values that are greater than the df2max threshold defined by the standard. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it computes this result using the df2max values from all averaging counts. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the df1 and df2 concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsPercentageOfSymbolsAboveDf2maxThreshold|

# Frequency Error

# Br

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_BR\_INITIAL\_FREQUENCY\_ERROR\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the initial frequency error value computed on the preamble portion of the BR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute initial frequency error values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsBRInitialFrequencyErrorMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_BR\_PEAK\_FREQUENCY\_DRIFT\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak frequency drift value computed on the BR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute peak frequency drift values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsBRPeakFrequencyDriftMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_BR\_PEAK\_FREQUENCY\_DRIFT\_RATE\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak frequency drift rate value computed on the BR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute peak frequency drift rate values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsBRPeakFrequencyDriftRateMaximum|

# Modacc Frequency Error Edr

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_EDR\_HEADER\_FREQUENCY\_ERROR\_WI\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the frequency error value computed on the header of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute header frequency error values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsEDRHeaderFrequencyErrorWiMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_EDR\_PEAK\_FREQUENCY\_ERROR\_WI\_PLUS\_W0\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak frequency error value computed on the EDR portion of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute peak frequency error values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsEDRPeakFrequencyErrorWiPlusW0Maximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_EDR\_PEAK\_FREQUENCY\_ERROR\_W0\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak frequency error value computed on the EDR portion of the EDR packet, relative to the header frequency error. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum absolute of the peak frequency error values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsEDRPeakFrequencyErrorW0Maximum|

# LE

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_PEAK\_FREQUENCY\_ERROR\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|When you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_DISABLED, it returns the peak frequency error value computed on the preamble and payload portion of the LE packet. When you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_ARRIVAL, it returns the peak frequency error value computed on the Constant tone extension field of the LE packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of absolute the peak frequency error values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsLEPeakFrequencyErrorMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_INITIAL\_FREQUENCY\_DRIFT\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the initial frequency drift value computed on the LE packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute initial frequency drift values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsLEInitialFrequencyDriftMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_PEAK\_FREQUENCY\_DRIFT\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak frequency drift value computed on the LE packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute peak frequency drift values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsLEPeakFrequencyDriftMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_LE\_PEAK\_FREQUENCY\_DRIFT\_RATE\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak frequency drift rate value computed on the LE packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the value corresponding to the maximum of the absolute peak frequency drift rate values computed for each averaging count. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the Frequency Error Measurement.html concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsLEPeakFrequencyDriftRateMaximum|

# DEVM

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_RMS\_DEVM\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak of the RMS differential EVM (DEVM) values computed on each 50us block of the EDR portion of the EDR packet. When you set RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak RMS differential EVM (DEVM) values computed for each averaging count. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the EDR Differential EVM concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsPeakRMSDEVMMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_RMS\_DEVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the RMS differential EVM (DEVM) value computed on the EDR portion of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the RMS differential EVM (DEVM) values computed for each averaging count. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Refer to the EDR Differential EVM concept topic for more details.<br><br>Get Function: RFmxBT\_ModAccGetResultsRMSDEVMMean|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_DEVM\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak of the differential EVM (DEVM) values computed on symbols in the EDR portion of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak symbol differential EVM (DEVM) values computed for each averaging count. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResultsPeakDEVMMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_99\_PERCENT\_DEVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the 99th percentile of the differential EVM (DEVM) values computed on symbols of the EDR portion of all measured EDR packets. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResults99PercentDEVM|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PERCENTAGE\_OF\_SYMBOLS\_BELOW\_99\_PERCENT\_DEVM\_LIMIT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the percentage of symbols in the EDR portion of all the measured EDR packets with differential EVM (DEVM) less than or equal to 99% DEVM threshold as defined in section 4.5.11 of the Bluetooth Test Specification v5.1.0.. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it computes this result using the symbol DEVM values from all averaging counts. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResultsPercentageOfSymbolsBelow99PercentDEVMLimit|

# Magnitude Error

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_AVERAGE\_RMS\_MAGNITUDE\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the average of the RMS magnitude error values computed on each 50 us block of EDR portion of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the average RMS magnitude error values computed for each averaging count.This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResultsAverageRMSMagnitudeErrorMean|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_RMS\_MAGNITUDE\_ERROR\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the peak of the RMS magnitude error values computed on each 50 us block of EDR portion of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak RMS Magnitude error values computed for each averaging count.This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResultsPeakRMSMagnitudeErrorMaximum|

# Phase Error

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_AVERAGE\_RMS\_PHASE\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Return the average of the RMS phase error values computed on each 50 us block of EDR portion of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the average RMS phase error values computed for each averaging count. This value is expressed in degrees.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResultsAverageRMSPhaseErrorMean|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_PEAK\_RMS\_PHASE\_ERROR\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Return the peak of the RMS phase error values computed on each 50 us block of EDR portion of the EDR packet. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the maximum of the peak RMS phase error values computed for each averaging count. This value is expressed in degrees.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResultsPeakRMSPhaseErrorMaximum|

# **RFMXBT\_ATTR\_MODACC\_RESULTS\_IQ\_ORIGIN\_OFFSET\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeF64|
|**Description:**|Returns the I/Q origin offset estimated over the EDR portion of the EDR packets. This value is expressed in dB. When you set the RFMXBT\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXBT\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE, it returns the mean of the I/Q origin offset values computed for each averaging count.<br><br>You do not need to use a selector string to read this result for the default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxBT\_ModAccGetResultsIQOriginOffsetMean|

