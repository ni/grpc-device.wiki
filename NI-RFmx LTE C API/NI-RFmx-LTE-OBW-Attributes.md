# OBW Attributes
  - [**RFMXLTE\_ATTR\_OBW\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_OBW_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_OBW\_SPAN**](#RFMXLTE_ATTR_OBW_SPAN)
  - [**RBW Filter**](#obw-rbw-filter)
    - [**RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXLTE_ATTR_OBW_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH**](#RFMXLTE_ATTR_OBW_RBW_FILTER_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_TYPE**](#RFMXLTE_ATTR_OBW_RBW_FILTER_TYPE)
  - [**Sweep Time**](#obw-sweep-time)
    - [**RFMXLTE\_ATTR\_OBW\_SWEEP\_TIME\_AUTO**](#RFMXLTE_ATTR_OBW_SWEEP_TIME_AUTO)
    - [**RFMXLTE\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL**](#RFMXLTE_ATTR_OBW_SWEEP_TIME_INTERVAL)
  - [**Averaging**](#obw-averaging)
    - [**RFMXLTE\_ATTR\_OBW\_AVERAGING\_ENABLED**](#RFMXLTE_ATTR_OBW_AVERAGING_ENABLED)
    - [**RFMXLTE\_ATTR\_OBW\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_OBW_AVERAGING_COUNT)
    - [**RFMXLTE\_ATTR\_OBW\_AVERAGING\_TYPE**](#RFMXLTE_ATTR_OBW_AVERAGING_TYPE)
  - [**RFMXLTE\_ATTR\_OBW\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXLTE_ATTR_OBW_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXLTE\_ATTR\_OBW\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_OBW_ALL_TRACES_ENABLED)
  - [**RFMXLTE\_ATTR\_OBW\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXLTE_ATTR_OBW_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#obw-results)
    - [**RFMXLTE\_ATTR\_OBW\_RESULTS\_OCCUPIED\_BANDWIDTH**](#RFMXLTE_ATTR_OBW_RESULTS_OCCUPIED_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_OBW\_RESULTS\_ABSOLUTE\_POWER**](#RFMXLTE_ATTR_OBW_RESULTS_ABSOLUTE_POWER)
    - [**RFMXLTE\_ATTR\_OBW\_RESULTS\_START\_FREQUENCY**](#RFMXLTE_ATTR_OBW_RESULTS_START_FREQUENCY)
    - [**RFMXLTE\_ATTR\_OBW\_RESULTS\_STOP\_FREQUENCY**](#RFMXLTE_ATTR_OBW_RESULTS_STOP_FREQUENCY)
# **RFMXLTE\_ATTR\_OBW\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_OBWGetMeasurementEnabled<br>Set Function: RFmxLTE\_OBWSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_OBW\_SPAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the frequency search space to find the OBW. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>The default value is 10 MHz.<br><br>Get Function: RFmxLTE\_OBWGetSpan|

# OBW RBW Filter

# **RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the RBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxLTE\_OBWGetRBWFilterAutoBandwidth<br>Set Function: RFmxLTE\_OBWSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the RBW filter used to sweep the acquired signal, when you set the RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10000.<br><br>Get Function: RFmxLTE\_OBWGetRBWFilterBandwidth<br>Set Function: RFmxLTE\_OBWSetRBWFilterBandwidth|

# **RFMXLTE\_ATTR\_OBW\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital RBW filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxLTE\_OBWGetRBWFilterType<br>Set Function: RFmxLTE\_OBWSetRBWFilterType|
|**Values:**||

|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# OBW Sweep Time

# **RFMXLTE\_ATTR\_OBW\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxLTE\_OBWGetSweepTimeAuto<br>Set Function: RFmxLTE\_OBWSetSweepTimeAuto|
|**Values:**||

|RFMXLTE\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXLTE\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement uses a sweep time of 1 ms. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_OBW\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXLTE\_ATTR\_OBW\_SWEEP\_TIME\_AUTO attribute to RFMXLTE\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxLTE\_OBWGetSweepTimeInterval<br>Set Function: RFmxLTE\_OBWSetSweepTimeInterval|

# OBW Averaging

# **RFMXLTE\_ATTR\_OBW\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_OBWGetAveragingEnabled<br>Set Function: RFmxLTE\_OBWSetAveragingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE (1)|The OBW measurement uses the value of the RFMXLTE\_ATTR\_OBW\_AVERAGING\_COUNT attribute as the number of acquisitions over which the OBW measurement is averaged. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_OBW\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXLTE\_ATTR\_OBW\_AVERAGING\_ENABLED attribute to RFMXLTE\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_OBWGetAveragingCount<br>Set Function: RFmxLTE\_OBWSetAveragingCount|

# **RFMXLTE\_ATTR\_OBW\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxLTE\_OBWGetAveragingType<br>Set Function: RFmxLTE\_OBWSetAveragingType|
|**Values:**||

|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_OBW\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in measurements, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxLTE\_OBWGetAmplitudeCorrectionType<br>Set Function: RFmxLTE\_OBWSetAmplitudeCorrectionType|
|**Values:**||

|RFMXLTE\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_OBW\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the OBW measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_OBWGetAllTracesEnabled<br>Set Function: RFmxLTE\_OBWSetAllTracesEnabled|

# **RFMXLTE\_ATTR\_OBW\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the OBW measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_OBWGetNumberOfAnalysisThreads<br>Set Function: RFmxLTE\_OBWSetNumberOfAnalysisThreads|

# OBW Results

# **RFMXLTE\_ATTR\_OBW\_RESULTS\_OCCUPIED\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the bandwidth that occupies 99 percentage of the total power of the signal within a carrier/subblock. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Refer to the LTE Occupied Bandwidth topic for more information.<br><br>Get Function: RFmxLTE\_OBWGetResultsOccupiedBandwidth|

# **RFMXLTE\_ATTR\_OBW\_RESULTS\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the total power measured in the carrier/subblock. This value is expressed in dBm.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_OBWGetResultsAbsolutePower|

# **RFMXLTE\_ATTR\_OBW\_RESULTS\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the start frequency of the carrier/subblock. This value is expressed in Hz. The occupied bandwidth is calculated using the following equation:<br><br>Stop frequency - Start frequency = Occupied bandwidth<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_OBWGetResultsStartFrequency|

# **RFMXLTE\_ATTR\_OBW\_RESULTS\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the stop frequency of the carrier/subblock. This value is expressed in Hz. Occupied bandwidth is calculated using the following equation:<br><br>Occupied bandwidth = Stop frequency - Start frequency<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_OBWGetResultsStopFrequency|

