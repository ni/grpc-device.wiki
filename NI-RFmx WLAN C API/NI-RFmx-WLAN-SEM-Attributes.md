# SEM Attributes
  - [**RFMXWLAN\_ATTR\_SEM\_MEASUREMENT\_ENABLED**](#RFMXWLAN_ATTR_SEM_MEASUREMENT_ENABLED)
  - [**RFMXWLAN\_ATTR\_SEM\_MASK\_TYPE**](#RFMXWLAN_ATTR_SEM_MASK_TYPE)
  - [**Carrier**](#sem-carrier)
    - [**RFMXWLAN\_ATTR\_SEM\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXWLAN_ATTR_SEM_CARRIER_INTEGRATION_BANDWIDTH)
  - [**Offset**](#sem-offset)
    - [**RFMXWLAN\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS**](#RFMXWLAN_ATTR_SEM_NUMBER_OF_OFFSETS)
    - [**RFMXWLAN\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY**](#RFMXWLAN_ATTR_SEM_OFFSET_START_FREQUENCY)
    - [**RFMXWLAN\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY**](#RFMXWLAN_ATTR_SEM_OFFSET_STOP_FREQUENCY)
    - [**RFMXWLAN\_ATTR\_SEM\_OFFSET\_SIDEBAND**](#RFMXWLAN_ATTR_SEM_OFFSET_SIDEBAND)
    - [**Relative Limit**](#sem-relative-limit)
      - [**RFMXWLAN\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START**](#RFMXWLAN_ATTR_SEM_OFFSET_RELATIVE_LIMIT_START)
      - [**RFMXWLAN\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_STOP**](#RFMXWLAN_ATTR_SEM_OFFSET_RELATIVE_LIMIT_STOP)
  - [**Span**](#span)
    - [**RFMXWLAN\_ATTR\_SEM\_SPAN\_AUTO**](#RFMXWLAN_ATTR_SEM_SPAN_AUTO)
    - [**RFMXWLAN\_ATTR\_SEM\_SPAN**](#RFMXWLAN_ATTR_SEM_SPAN)
  - [**Sweep Time**](#sweep-time)
    - [**RFMXWLAN\_ATTR\_SEM\_SWEEP\_TIME\_AUTO**](#RFMXWLAN_ATTR_SEM_SWEEP_TIME_AUTO)
    - [**RFMXWLAN\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL**](#RFMXWLAN_ATTR_SEM_SWEEP_TIME_INTERVAL)
  - [**Averaging**](#sem-averaging)
    - [**RFMXWLAN\_ATTR\_SEM\_AVERAGING\_ENABLED**](#RFMXWLAN_ATTR_SEM_AVERAGING_ENABLED)
    - [**RFMXWLAN\_ATTR\_SEM\_AVERAGING\_COUNT**](#RFMXWLAN_ATTR_SEM_AVERAGING_COUNT)
    - [**RFMXWLAN\_ATTR\_SEM\_AVERAGING\_TYPE**](#RFMXWLAN_ATTR_SEM_AVERAGING_TYPE)
  - [**RFMXWLAN\_ATTR\_SEM\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXWLAN_ATTR_SEM_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXWLAN\_ATTR\_SEM\_ALL\_TRACES\_ENABLED**](#RFMXWLAN_ATTR_SEM_ALL_TRACES_ENABLED)
  - [**RFMXWLAN\_ATTR\_SEM\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXWLAN_ATTR_SEM_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#sem-results)
    - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_MEASUREMENT\_STATUS**](#RFMXWLAN_ATTR_SEM_RESULTS_MEASUREMENT_STATUS)
    - [**Carrier**](#sem-results-carrier)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_CARRIER\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_CARRIER_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_CARRIER\_ABSOLUTE\_PEAK\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_CARRIER_ABSOLUTE_PEAK_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_CARRIER\_PEAK\_FREQUENCY**](#RFMXWLAN_ATTR_SEM_RESULTS_CARRIER_PEAK_FREQUENCY)
    - [**Lower Offset**](#sem-results-lower-offset)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MEASUREMENT\_STATUS**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_MEASUREMENT_STATUS)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_RELATIVE_INTEGRATED_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_ABSOLUTE_PEAK_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_PEAK\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_RELATIVE_PEAK_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_PEAK\_FREQUENCY**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_PEAK_FREQUENCY)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_ABSOLUTE_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_RELATIVE\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_RELATIVE_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_FREQUENCY**](#RFMXWLAN_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_FREQUENCY)
    - [**Upper Offset**](#sem-results-upper-offset)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MEASUREMENT\_STATUS**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_MEASUREMENT_STATUS)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_RELATIVE_INTEGRATED_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_ABSOLUTE_PEAK_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_PEAK\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_RELATIVE_PEAK_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_PEAK\_FREQUENCY**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_PEAK_FREQUENCY)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_ABSOLUTE_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_RELATIVE\_POWER**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_RELATIVE_POWER)
      - [**RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_FREQUENCY**](#RFMXWLAN_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_FREQUENCY)
# **RFMXWLAN\_ATTR\_SEM\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable the spectral emission mask (SEM) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_SEMGetMeasurementEnabled<br>Set Function: RFmxWLAN\_SEMSetMeasurementEnabled|

# **RFMXWLAN\_ATTR\_SEM\_MASK\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the mask used for the SEM measurement is defined either as per the standard or as specified by you.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD.<br><br>Get Function: RFmxWLAN\_SEMGetMaskType<br>Set Function: RFmxWLAN\_SEMSetMaskType|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD (0)|Mask limits are configured as per the specified standard, channel bandwidth, and band. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_CUSTOM (1)|The measurement uses the mask limits that you specify. |

| :- | :- |

# SEM Carrier

# **RFMXWLAN\_ATTR\_SEM\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth of the carrier as per the standard and channel bandwidth. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 18 M.<br><br>Get Function: RFmxWLAN\_SEMGetCarrierIntegrationBandwidth|

# SEM Offset

# **RFMXWLAN\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of offset segments for the SEM measurement when you set the RFMXWLAN\_ATTR\_SEM\_MASK\_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_CUSTOM.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_SEMGetNumberOfOffsets<br>Set Function: RFmxWLAN\_SEMSetNumberOfOffsets|

# **RFMXWLAN\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the start frequency of the offset segment relative to the carrier frequency. This value is expressed in Hz.<br><br>Use 'offset(n)' as the selector string to configure this attribute.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxWLAN\_SEMGetOffsetStartFrequency<br>Set Function: RFmxWLAN\_SEMSetOffsetStartFrequency|

# **RFMXWLAN\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the stop frequency of the offset segment relative to carrier frequency. This value is expressed in Hz.<br><br>Use 'offset(n)' as the selector string to configure this attribute.<br><br>The default value is 11 MHz.<br><br>Get Function: RFmxWLAN\_SEMGetOffsetStopFrequency<br>Set Function: RFmxWLAN\_SEMSetOffsetStopFrequency|

# **RFMXWLAN\_ATTR\_SEM\_OFFSET\_SIDEBAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the offset segment is present on one side or on both sides of the carrier.<br><br>Use 'offset(n)' as the selector string to configure this attribute.<br><br>The default value is RFMXWLAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH.<br><br>Get Function: RFmxWLAN\_SEMGetOffsetSideband<br>Set Function: RFmxWLAN\_SEMSetOffsetSideband|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment to the left of the carrier. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures an upper offset segment to the right of the carrier. |
|RFMXWLAN\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2)|Configures both negative and positive offset segments. |

| :- | :- |

# SEM Relative Limit

# **RFMXWLAN\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the relative power limit corresponding to the start of the offset segment. This value is expressed in dB.<br><br>Use 'offset(n)' as the selector string to configure this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_SEMGetOffsetRelativeLimitStart<br>Set Function: RFmxWLAN\_SEMSetOffsetRelativeLimitStart|

# **RFMXWLAN\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_STOP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the relative power limit corresponding to the end of the offset segment. This value is expressed in dB.<br><br>Use 'offset(n)' as the selector string to configure this attribute.<br><br>The default value is -20.<br><br>Get Function: RFmxWLAN\_SEMGetOffsetRelativeLimitStop<br>Set Function: RFmxWLAN\_SEMSetOffsetRelativeLimitStop|

# Span

# **RFMXWLAN\_ATTR\_SEM\_SPAN\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the frequency range of the spectrum used for SEM measurement is computed automatically by the measurement or is configured by you.<br><br>This attribute is applicable when you set the RFMXWLAN\_ATTR\_SEM\_MASK\_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_SEM\_SPAN\_AUTO\_TRUE.<br><br>Get Function: RFmxWLAN\_SEMGetSpanAuto<br>Set Function: RFmxWLAN\_SEMSetSpanAuto|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_SPAN\_AUTO\_FALSE (0)|The span you configure is used as the frequency range for the SEM measurement. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_SPAN\_AUTO\_TRUE (1)|The span is automatically computed based on the configured standard and channel bandwidth. |

| :- | :- |

# **RFMXWLAN\_ATTR\_SEM\_SPAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the frequency range of the spectrum used for the SEM measurement. This value is expressed in Hz.<br><br>This attribute is applicable only when you set the RFMXWLAN\_ATTR\_SEM\_SPAN\_AUTO attribute to RFMXWLAN\_VAL\_SEM\_SPAN\_AUTO\_FALSE and the RFMXWLAN\_ATTR\_SEM\_MASK\_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 66 MHz.<br><br>Get Function: RFmxWLAN\_SEMGetSpan<br>Set Function: RFmxWLAN\_SEMSetSpan|

# Sweep Time

# **RFMXWLAN\_ATTR\_SEM\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the sweep time for the SEM measurement is computed automatically or is configured by you.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxWLAN\_SEMGetSweepTimeAuto<br>Set Function: RFmxWLAN\_SEMSetSweepTimeAuto|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXWLAN\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement automatically calculates the sweep time based on the standard and bandwidth you specify. |

| :- | :- |

# **RFMXWLAN\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the sweep time for the SEM measurement. This value is expressed in seconds.<br><br>This attribute is ignored when you set the RFMXWLAN\_ATTR\_SEM\_SWEEP\_TIME\_AUTO attribute to RFMXWLAN\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxWLAN\_SEMGetSweepTimeInterval<br>Set Function: RFmxWLAN\_SEMSetSweepTimeInterval|

# SEM Averaging

# **RFMXWLAN\_ATTR\_SEM\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_SEMGetAveragingEnabled<br>Set Function: RFmxWLAN\_SEMSetAveragingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE (1)|The SEM measurement uses the RFMXWLAN\_ATTR\_SEM\_AVERAGING\_COUNT attribute as the number of acquisitions over which the SEM measurement is averaged. |

| :- | :- |

# **RFMXWLAN\_ATTR\_SEM\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXWLAN\_ATTR\_SEM\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxWLAN\_SEMGetAveragingCount<br>Set Function: RFmxWLAN\_SEMSetAveragingCount|

# **RFMXWLAN\_ATTR\_SEM\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxWLAN\_SEMGetAveragingType<br>Set Function: RFmxWLAN\_SEMSetAveragingType|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum is retained from one acquisition to the next at each frequency bin. |
|RFMXWLAN\_VAL\_SEM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum is retained from one acquisition to the next at each frequency bin. |

| :- | :- |

# **RFMXWLAN\_ATTR\_SEM\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in the measurement, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxWLAN\_SEMGetAmplitudeCorrectionType<br>Set Function: RFmxWLAN\_SEMSetAmplitudeCorrectionType|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

| :- | :- |

# **RFMXWLAN\_ATTR\_SEM\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_SEMGetAllTracesEnabled<br>Set Function: RFmxWLAN\_SEMSetAllTracesEnabled|

# **RFMXWLAN\_ATTR\_SEM\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for SEM measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_SEMGetNumberOfAnalysisThreads<br>Set Function: RFmxWLAN\_SEMSetNumberOfAnalysisThreads|

# SEM Results

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the overall measurement status, indicating whether the spectrum exceeds the SEM measurement mask limits in any of the offset segments.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_SEMGetResultsMeasurementStatus|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0)|The spectrum exceeds the SEM measurement mask limits for at least one of the offset segments. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1)|The spectrum does not exceed the SEM measurement mask limits for any offset segment. |

| :- | :- |

# SEM Results Carrier

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_CARRIER\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the carrier channel over the bandwidth indicated by the RFMXWLAN\_ATTR\_SEM\_CARRIER\_INTEGRATION\_BANDWIDTH attribute. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_SEMGetResultsCarrierAbsoluteIntegratedPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_CARRIER\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power in the carrier channel over the bandwidth indicated by the RFMXWLAN\_ATTR\_SEM\_CARRIER\_INTEGRATION\_BANDWIDTH attribute. This value is expressed in dBm. SEM mask level is determined by this result.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_SEMGetResultsCarrierAbsolutePeakPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_CARRIER\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the carrier channel. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_SEMGetResultsCarrierPeakFrequency|

# SEM Results Lower Offset

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the lower offset segment measurement status indicating whether the spectrum exceeds the SEM measurement mask limits in the lower offset segment.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetMeasurementStatus|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_LOWER\_OFFSET\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_LOWER\_OFFSET\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the lower (negative) offset channel over the bandwidth obtained by the start and stop frequencies of the offset channel. This value is expressed in dBm.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetAbsoluteIntegratedPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the lower (negative) offset segment relative to the peak power of the carrier channel. This value is expressed in dB.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetRelativeIntegratedPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power measured in the lower (negative) offset segment. This value is expressed in dBm.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetAbsolutePeakPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the lower (negative) offset segment relative to the peak power of the carrier channel. This value is expressed in dB.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetRelativePeakPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the lower (negative) offset channel. This value is expressed in Hz.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetPeakFrequency|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the margin from the SEM measurement mask for the lower (negative) offset. This value is expressed in dB.<br><br>Margin is computed as <br><br>Margin(dB) = Max(Spectrum[] - Mask[])<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetMargin|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the power level of the spectrum corresponding to the result of the RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN attribute. This value is expressed in dBm.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetMarginAbsolutePower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the power level of the spectrum corresponding to the result of the RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN attribute. This value is expressed in dB.<br><br>The power level is returned relative to the peak power of the carrier channel.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetMarginRelativePower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the frequency of the spectrum corresponding to the result of the RFMXWLAN\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN attribute. This value is expressed in Hz.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsLowerOffsetMarginFrequency|

# SEM Results Upper Offset

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the upper offset (positive) segment measurement status indicating if the spectrum exceeds the SEM measurement mask limits in the upper offset segment.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetMeasurementStatus|
|**Values:**||

|RFMXWLAN\_VAL\_SEM\_UPPER\_OFFSET\_MEASUREMENT\_STATUS\_FAIL (0)|The spectrum exceeds the SEM measurement mask and limits for the upper offset segment. |
| :- | :- |
|RFMXWLAN\_VAL\_SEM\_UPPER\_OFFSET\_MEASUREMENT\_STATUS\_PASS (1)|The spectrum does not exceed the SEM measurement mask and limits for the upper offset segment. |

| :- | :- |

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the offset (positive) offset channel over the bandwidth determined by the start and stop frequencies of the offset channel. This value is expressed in dBm.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetAbsoluteIntegratedPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the offset (positive) offset segment relative to the peak power of the carrier channel. This value is expressed in dB.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetRelativeIntegratedPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the offset (positive) offset segment. This value is expressed in dBm.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetAbsolutePeakPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the offset (positive) segment relative to the peak power of the carrier channel. This value is expressed in dB.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetRelativePeakPower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the offset (positive) channel. This value is expressed in Hz.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetPeakFrequency|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the margin from the SEM measurement mask for the offset (positive). This value is expressed in dB.<br><br>Margin is computed as <br><br>Margin(dB) = Max(Spectrum[] - Mask[])<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetMargin|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the power level of the spectrum corresponding to the result of the RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN attribute. This value is expressed in dBm.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetMarginAbsolutePower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the power level of the spectrum corresponding to the result of the RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN attribute. This value is expressed in dB.<br><br>The power level is returned relative to the peak power of the carrier channel.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetMarginRelativePower|

# **RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the frequency of the spectrum corresponding to the result of the RFMXWLAN\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN attribute. This value is expressed in Hz.<br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_SEMGetResultsUpperOffsetMarginFrequency|

