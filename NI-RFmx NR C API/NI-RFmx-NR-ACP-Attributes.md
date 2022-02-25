# ACP Attributes
  - [**RFMXNR\_ATTR\_ACP\_MEASUREMENT\_ENABLED**](#RFMXNR_ATTR_ACP_MEASUREMENT_ENABLED)
  - [**RFMXNR\_ATTR\_ACP\_CHANNEL\_CONFIGURATION\_TYPE**](#RFMXNR_ATTR_ACP_CHANNEL_CONFIGURATION_TYPE)
  - [**RFMXNR\_ATTR\_ACP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXNR_ATTR_ACP_SUBBLOCK_INTEGRATION_BANDWIDTH)
  - [**RFMXNR\_ATTR\_ACP\_SUBBLOCK\_OFFSET**](#RFMXNR_ATTR_ACP_SUBBLOCK_OFFSET)
  - [**Component Carrier**](#acp-component-carrier)
    - [**RFMXNR\_ATTR\_ACP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXNR_ATTR_ACP_COMPONENT_CARRIER_INTEGRATION_BANDWIDTH)
  - [**Offset**](#offset)
    - [**RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_UTRA\_OFFSETS**](#RFMXNR_ATTR_ACP_NUMBER_OF_UTRA_OFFSETS)
    - [**RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_EUTRA\_OFFSETS**](#RFMXNR_ATTR_ACP_NUMBER_OF_EUTRA_OFFSETS)
    - [**RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_NR\_OFFSETS**](#RFMXNR_ATTR_ACP_NUMBER_OF_NR_OFFSETS)
    - [**RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_ENDC\_OFFSETS**](#RFMXNR_ATTR_ACP_NUMBER_OF_ENDC_OFFSETS)
    - [**RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_OFFSETS**](#RFMXNR_ATTR_ACP_NUMBER_OF_OFFSETS)
    - [**RFMXNR\_ATTR\_ACP\_OFFSET\_FREQUENCY**](#RFMXNR_ATTR_ACP_OFFSET_FREQUENCY)
    - [**RFMXNR\_ATTR\_ACP\_OFFSET\_SIDEBAND**](#RFMXNR_ATTR_ACP_OFFSET_SIDEBAND)
    - [**RFMXNR\_ATTR\_ACP\_OFFSET\_INTEGRATION\_BANDWIDTH**](#RFMXNR_ATTR_ACP_OFFSET_INTEGRATION_BANDWIDTH)
  - [**RBW Filter**](#rbw-filter)
    - [**RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXNR_ATTR_ACP_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH**](#RFMXNR_ATTR_ACP_RBW_FILTER_BANDWIDTH)
    - [**RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_TYPE**](#RFMXNR_ATTR_ACP_RBW_FILTER_TYPE)
  - [**Sweep Time**](#sweep-time)
    - [**RFMXNR\_ATTR\_ACP\_SWEEP\_TIME\_AUTO**](#RFMXNR_ATTR_ACP_SWEEP_TIME_AUTO)
    - [**RFMXNR\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL**](#RFMXNR_ATTR_ACP_SWEEP_TIME_INTERVAL)
  - [**RFMXNR\_ATTR\_ACP\_POWER\_UNITS**](#RFMXNR_ATTR_ACP_POWER_UNITS)
  - [**RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD**](#RFMXNR_ATTR_ACP_MEASUREMENT_METHOD)
  - [**Noise Calibration**](#noise-calibration)
    - [**RFMXNR\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE**](#RFMXNR_ATTR_ACP_NOISE_CALIBRATION_MODE)
  - [**Noise Compensation**](#noise-compensation)
    - [**RFMXNR\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED**](#RFMXNR_ATTR_ACP_NOISE_COMPENSATION_ENABLED)
    - [**RFMXNR\_ATTR\_ACP\_NOISE\_COMPENSATION\_TYPE**](#RFMXNR_ATTR_ACP_NOISE_COMPENSATION_TYPE)
  - [**Averaging**](#acp-averaging)
    - [**RFMXNR\_ATTR\_ACP\_AVERAGING\_ENABLED**](#RFMXNR_ATTR_ACP_AVERAGING_ENABLED)
    - [**RFMXNR\_ATTR\_ACP\_AVERAGING\_COUNT**](#RFMXNR_ATTR_ACP_AVERAGING_COUNT)
    - [**RFMXNR\_ATTR\_ACP\_AVERAGING\_TYPE**](#RFMXNR_ATTR_ACP_AVERAGING_TYPE)
  - [**RFMXNR\_ATTR\_ACP\_MEASUREMENT\_MODE**](#RFMXNR_ATTR_ACP_MEASUREMENT_MODE)
  - [**FFT**](#fft)
    - [**RFMXNR\_ATTR\_ACP\_FFT\_WINDOW**](#RFMXNR_ATTR_ACP_FFT_WINDOW)
    - [**RFMXNR\_ATTR\_ACP\_FFT\_OVERLAP\_MODE**](#RFMXNR_ATTR_ACP_FFT_OVERLAP_MODE)
    - [**RFMXNR\_ATTR\_ACP\_FFT\_OVERLAP**](#RFMXNR_ATTR_ACP_FFT_OVERLAP)
  - [**Advanced**](#advanced)
    - [**RFMXNR\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**](#RFMXNR_ATTR_ACP_IF_OUTPUT_POWER_OFFSET_AUTO)
    - [**RFMXNR\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXNR_ATTR_ACP_NEAR_IF_OUTPUT_POWER_OFFSET)
    - [**RFMXNR\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXNR_ATTR_ACP_FAR_IF_OUTPUT_POWER_OFFSET)
    - [**RFMXNR\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE**](#RFMXNR_ATTR_ACP_SEQUENTIAL_FFT_SIZE)
  - [**RFMXNR\_ATTR\_ACP\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXNR_ATTR_ACP_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXNR\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**](#RFMXNR_ATTR_ACP_ALL_TRACES_ENABLED)
  - [**RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXNR_ATTR_ACP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#results)
    - [**RFMXNR\_ATTR\_ACP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_TOTAL_AGGREGATED_POWER)
    - [**RFMXNR\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_SUBBLOCK_POWER)
    - [**Component Carrier**](#acp-results-component-carrier)
      - [**RFMXNR\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_COMPONENT_CARRIER_ABSOLUTE_POWER)
      - [**RFMXNR\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_COMPONENT_CARRIER_RELATIVE_POWER)
    - [**Lower Offset**](#lower-offset)
      - [**RFMXNR\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_LOWER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXNR\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_LOWER_OFFSET_RELATIVE_POWER)
    - [**Upper Offset**](#upper-offset)
      - [**RFMXNR\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_UPPER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXNR\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**](#RFMXNR_ATTR_ACP_RESULTS_UPPER_OFFSET_RELATIVE_POWER)
# **RFMXNR\_ATTR\_ACP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_ACPGetMeasurementEnabled<br>Set Function: RFmxNR\_ACPSetMeasurementEnabled|

# **RFMXNR\_ATTR\_ACP\_CHANNEL\_CONFIGURATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the method to configure the carrier and the offset channel settings.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_CHANNEL\_CONFIGURATION\_TYPE\_STANDARD.<br><br>Get Function: RFmxNR\_ACPGetChannelConfigurationType<br>Set Function: RFmxNR\_ACPSetChannelConfigurationType|
|**Values:**||

|RFMXNR\_VAL\_ACP\_CHANNEL\_CONFIGURATION\_TYPE\_STANDARD (0)|All settings will be 3GPP compliant. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_CHANNEL\_CONFIGURATION\_TYPE\_CUSTOM (1)|The user can manually configure integration bandwidth and offset frequencies for the ACP measurement. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of a subblock. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Integration bandwidth is the span from the left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock. The default value is 9 MHz.<br><br>Get Function: RFmxNR\_ACPGetSubblockIntegrationBandwidth<br>Set Function: RFmxNR\_ACPSetSubblockIntegrationBandwidth|

# **RFMXNR\_ATTR\_ACP\_SUBBLOCK\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the offset of the subblock measurement relative to the subblock center. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_ACPGetSubblockOffset<br>Set Function: RFmxNR\_ACPSetSubblockOffset|

# ACP Component Carrier

# **RFMXNR\_ATTR\_ACP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of the component carrier (CC). This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxNR\_ACPGetComponentCarrierIntegrationBandwidth<br>Set Function: RFmxNR\_ACPSetComponentCarrierIntegrationBandwidth|

# Offset

# **RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_UTRA\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of universal terrestrial radio access (UTRA) adjacent channel offsets to be configured at offset positions. For uplink ACP measurement in frequency range 2, and for downlink ACP measurement, the RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_UTRA\_OFFSETS has to be 0.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is dependent on 3GPP specification.<br><br>Get Function: RFmxNR\_ACPGetNumberOfUTRAOffsets<br>Set Function: RFmxNR\_ACPSetNumberOfUTRAOffsets|

# **RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_EUTRA\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of evolved universal terrestrial radio access (E-UTRA) adjacent channel offsets to be configured at offset positions. For uplink ACP measurement, and for downlink ACP measurement in frequency range 2, this attribute has to be 0.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is dependent on 3GPP specification.<br><br>Get Function: RFmxNR\_ACPGetNumberOfEUTRAOffsets<br>Set Function: RFmxNR\_ACPSetNumberOfEUTRAOffsets|

# **RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_NR\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of NR adjacent channel offsets to be configured at offset positions.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is dependent on 3GPP specification.<br><br>Get Function: RFmxNR\_ACPGetNumberOfNROffsets<br>Set Function: RFmxNR\_ACPSetNumberOfNROffsets|

# **RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_ENDC\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of ENDC adjacent channel offsets to be configured at offset positions.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is dependent on 3GPP specification.<br><br>Get Function: RFmxNR\_ACPGetNumberOfENDCOffsets<br>Set Function: RFmxNR\_ACPSetNumberOfENDCOffsets|

# **RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of configured offset channels.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_ACPGetNumberOfOffsets<br>Set Function: RFmxNR\_ACPSetNumberOfOffsets|

# **RFMXNR\_ATTR\_ACP\_OFFSET\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the offset frequency of an offset channel. This value is expressed in Hz. The offset frequency is computed from the center of a reference component carrier/subblock to the center of the nearest RBW filter of the offset channel.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>The default value is 10 MHz.<br><br>Get Function: RFmxNR\_ACPGetOffsetFrequency<br>Set Function: RFmxNR\_ACPSetOffsetFrequency|

# **RFMXNR\_ATTR\_ACP\_OFFSET\_SIDEBAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the sideband measured for the offset channel.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>The default value is RFMXNR\_VAL\_ACP\_OFFSET\_SIDEBAND\_BOTH.<br><br>Get Function: RFmxNR\_ACPGetOffsetSideband<br>Set Function: RFmxNR\_ACPSetOffsetSideband|
|**Values:**||

|RFMXNR\_VAL\_ACP\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment to the left of the leftmost carrier. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures an upper offset segment to the right of the rightmost carrier. |
|RFMXNR\_VAL\_ACP\_OFFSET\_SIDEBAND\_BOTH (2)|Configures both the negative and the positive offset segments. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_OFFSET\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of an offset channel. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxNR\_ACPGetOffsetIntegrationBandwidth<br>Set Function: RFmxNR\_ACPSetOffsetIntegrationBandwidth|

# RBW Filter

# **RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the RBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxNR\_ACPGetRBWFilterAutoBandwidth<br>Set Function: RFmxNR\_ACPSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the RBW filter, used to sweep the acquired signal, when you set the RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXNR\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 30 kHz.<br><br>Get Function: RFmxNR\_ACPGetRBWFilterBandwidth<br>Set Function: RFmxNR\_ACPSetRBWFilterBandwidth|

# **RFMXNR\_ATTR\_ACP\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the shape of the RBW filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED.<br><br>Get Function: RFmxNR\_ACPGetRBWFilterType<br>Set Function: RFmxNR\_ACPSetRBWFilterType|
|**Values:**||

|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXNR\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# Sweep Time

# **RFMXNR\_ATTR\_ACP\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement sets the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxNR\_ACPGetSweepTimeAuto<br>Set Function: RFmxNR\_ACPSetSweepTimeAuto|
|**Values:**||

|RFMXNR\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXNR\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement uses a sweep time of 1 ms. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXNR\_ATTR\_ACP\_SWEEP\_TIME\_AUTO attribute to RFMXNR\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxNR\_ACPGetSweepTimeInterval<br>Set Function: RFmxNR\_ACPSetSweepTimeInterval|

# **RFMXNR\_ATTR\_ACP\_POWER\_UNITS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the unit for absolute power.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Get Function: RFmxNR\_ACPGetPowerUnits<br>Set Function: RFmxNR\_ACPSetPowerUnits|
|**Values:**||

|RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM (0)|Indicates that the absolute power is expressed in dBm. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ (1)|Indicates that the absolute power is expressed in dBm/Hz. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the method for performing the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL.<br><br>Get Function: RFmxNR\_ACPGetMeasurementMethod<br>Set Function: RFmxNR\_ACPSetMeasurementMethod|
|**Values:**||

|RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL (0)|The ACP measurement acquires the spectrum using the same signal analyzer setting across frequency bands. Use this method when measurement speed is desirable over higher dynamic range. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1)|The ACP measurement acquires the spectrum using the hardware-specific optimizations for different frequency bands. Use this method to get the best dynamic range. Supported Devices: PXIe 5665/5668R |
|RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT (2)|The ACP measurement acquires all the samples specified by the RFMXNR\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL attribute and divides them in to smaller chunks of equal size defined by the RFMXNR\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute. FFT is computed for each chunk. The resultant FFTs are averaged to get the spectrum used to compute the ACP. If the total acquired samples is not an integer multiple of the FFT size, the remaining samples at the end of the acquisition are not used. Use this method to optimize for speed. The accuracy of results may be reduced when using this measurement method. |

|||
| :- | :- |

# Noise Calibration

# **RFMXNR\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the noise calibration and measurement is performed manually by the user or automatically by RFmx. <br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO.<br><br>Get Function: RFmxNR\_ACPGetNoiseCalibrationMode<br>Set Function: RFmxNR\_ACPSetNoiseCalibrationMode|
|**Values:**||

|RFMXNR\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_MANUAL (0)|When you set the RFMXNR\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to Noise Calibrate, you can initiate instrument noise calibration for ACP manually. When you set the RFMXNR\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE, you can initiate the ACP measurement manually. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO (1)|When you set the RFMXNR\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE, RFmx sets Input Isolation Enabled attribute to Enabled and calibrates the instrument noise in the current state of the instrument. Next, RFmx resets the Input Isolation Enabled attribute and performs the ACP measurement, including compensation for the noise contribution of the instrument. RFmx skips noise calibration in this mode if valid noise calibration data is already cached. When you set the RFMXNR\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE, RFmx does not calibrate instrument noise and performs the ACP measurement without compensating for the noise contribution of the instrument. |

|||
| :- | :- |

# Noise Compensation

# **RFMXNR\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether RFmx compensates for the instrument noise when performing the measurement when you set RFMXNR\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE attribute to RFMXNR\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO, or when you set RFMXNR\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE to RFMXNR\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_MANUAL and RFMXNR\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE<br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_ACPGetNoiseCompensationEnabled<br>Set Function: RFmxNR\_ACPSetNoiseCompensationEnabled|
|**Values:**||

|RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables noise compensation. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables noise compensation. Supported Devices: PXIe-5663/5665/5668R, PXIe-5830/5831/5832 |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_NOISE\_COMPENSATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the noise compensation type. <br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION.<br><br>Get Function: RFmxNR\_ACPGetNoiseCompensationType<br>Set Function: RFmxNR\_ACPSetNoiseCompensationType|
|**Values:**||

|RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION (0)|Compensates for noise from the analyzer and the 50-ohm termination. The measured power values are in excess of the thermal noise floor. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_ONLY (1)|Compensates only for analyzer noise only. |

|||
| :- | :- |

# ACP Averaging

# **RFMXNR\_ATTR\_ACP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_ACPGetAveragingEnabled<br>Set Function: RFmxNR\_ACPSetAveragingEnabled|
|**Values:**||

|RFMXNR\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE (1)|The ACP measurement uses the value of the RFMXNR\_ATTR\_ACP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the ACP measurement is averaged. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXNR\_ATTR\_ACP\_AVERAGING\_ENABLED attribute to RFMXNR\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_ACPGetAveragingCount<br>Set Function: RFmxNR\_ACPSetAveragingCount|

# **RFMXNR\_ATTR\_ACP\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Default valuee is RMS.<br><br>Get Function: RFmxNR\_ACPGetAveragingType<br>Set Function: RFmxNR\_ACPSetAveragingType|
|**Values:**||

|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations, but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXNR\_VAL\_ACP\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the ACP measurement. <br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxNR\_ACPGetMeasurementMode<br>Set Function: RFmxNR\_ACPSetMeasurementMode|
|**Values:**||

|RFMXNR\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE (0)|Performs the ACP measurement on the acquired signal. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|Performs manual noise calibration of the signal analyzer for the ACP measurement. |

|||
| :- | :- |

# FFT

# **RFMXNR\_ATTR\_ACP\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to be used to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxNR\_ACPGetFFTWindow<br>Set Function: RFmxNR\_ACPSetFFTWindow|
|**Values:**||

|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_NONE (0)|No spectral leakage. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_FLAT\_TOP (1)|Spectral leakage is reduced using flat top window type. |
|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_HANNING (2)|Spectral leakage is reduced using Hanning window type. |
|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_HAMMING (3)|Spectral leakage is reduced using Hamming window type. |
|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_GAUSSIAN (4)|Spectral leakage is reduced using Gaussian window type. |
|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_BLACKMAN (5)|Spectral leakage is reduced using Blackman window type. |
|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Spectral leakage is reduced using Blackman-Harris window type. |
|RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Spectral leakage is reduced using Kaiser-Bessel window type. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_FFT\_OVERLAP\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the overlap mode when you set the RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT. In the Sequential FFT method, the measurement divides all the acquired samples into smaller FFT chunks of equal size. The FFT is then computed for each chunk. The resultant FFTs are averaged to get the spectrum used to compute the ACP.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_DISABLED.<br><br>Get Function: RFmxNR\_ACPGetFFTOverlapMode<br>Set Function: RFmxNR\_ACPSetFFTOverlapMode|
|**Values:**||

|RFMXNR\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_DISABLED (0)|Disables the overlap between the FFT chunks. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_AUTOMATIC (1)|Measurement sets the overlap based on the value you have set for the RFMXNR\_ATTR\_ACP\_FFT\_WINDOW attribute. When you set the RFMXNR\_ATTR\_ACP\_FFT\_WINDOW attribute to any value other than RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_NONE, the number of overlapped samples between consecutive chunks is set to 50% of the value of the RFMXNR\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute. When you set the RFMXNR\_ATTR\_ACP\_FFT\_WINDOW attribute to RFMXNR\_VAL\_ACP\_FFT\_WINDOW\_NONE, the chunks are not overlapped and the overlap is set to 0%. |
|RFMXNR\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_USER\_DEFINED (2)|Measurement uses the overlap that you specify in the RFMXNR\_ATTR\_ACP\_FFT\_OVERLAP attribute. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_FFT\_OVERLAP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the samples to overlap between the consecutive chunks as a percentage of the RFMXNR\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute when you set the RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT and the RFMXNR\_ATTR\_ACP\_FFT\_OVERLAP\_MODE attribute to RFMXNR\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_USER\_DEFINED. This value is expressed as a percentage.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_ACPGetFFTOverlap<br>Set Function: RFmxNR\_ACPSetFFTOverlap|

# Advanced

# **RFMXNR\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes an appropriate IF output power level offset for the offset channels to improve the dynamic range of the ACP measurement. This attribute is applicable only when you set the RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE.<br><br>Get Function: RFmxNR\_ACPGetIFOutputPowerOffsetAuto<br>Set Function: RFmxNR\_ACPSetIFOutputPowerOffsetAuto|
|**Values:**||

|RFMXNR\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE (0)|The measurement sets the IF output power level offset using the values of the RFMXNR\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET and RFMXNR\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET attributes. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE (1)|The measurement automatically computes an IF output power level offset for the offset channels to improve the dynamic range of the ACP measurement. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the offset that is needed to adjust the IF output power levels for the offset channels that are near the carrier channel to improve the dynamic range. This value is expressed in dB. This attribute is applicable only when you set the RFMXNR\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXNR\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE and RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_ACPGetNearIFOutputPowerOffset<br>Set Function: RFmxNR\_ACPSetNearIFOutputPowerOffset|

# **RFMXNR\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the offset that is needed to adjust the IF output power levels for the offset channels that are far from the carrier channel to improve the dynamic range. This value is expressed in dB. This attribute is applicable only when you set the RFMXNR\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXNR\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE and RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 20.<br><br>Get Function: RFmxNR\_ACPGetFarIFOutputPowerOffset<br>Set Function: RFmxNR\_ACPSetFarIFOutputPowerOffset|

# **RFMXNR\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of bins to be used for FFT computation, when you set the RFMXNR\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXNR\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 512.<br><br>Get Function: RFmxNR\_ACPGetSequentialFFTSize<br>Set Function: RFmxNR\_ACPSetSequentialFFTSize|

# **RFMXNR\_ATTR\_ACP\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in measurements, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxNR\_ACPGetAmplitudeCorrectionType<br>Set Function: RFmxNR\_ACPSetAmplitudeCorrectionType|
|**Values:**||

|RFMXNR\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXNR\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_ACPGetAllTracesEnabled<br>Set Function: RFmxNR\_ACPSetAllTracesEnabled|

# **RFMXNR\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the ACP measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_ACPGetNumberOfAnalysisThreads<br>Set Function: RFmxNR\_ACPSetNumberOfAnalysisThreads|

# Results

# **RFMXNR\_ATTR\_ACP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the total power of all the subblocks. The power in each subblock is the sum of powers of all the frequency bins over the integration bandwidth of the subblocks. This value includes the power in the inter-carrier gaps within a subblock, but it does not include the power within the subblock gaps.<br><br>The carrier power is reported in dBm when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxNR\_ACPGetResultsTotalAggregatedPower|

# **RFMXNR\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the frequency bins over the integration bandwidth of the subblock. The carrier power is reported in dBm when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_ACPGetResultsSubblockPower|

# ACP Results Component Carrier

# **RFMXNR\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power measured over the integration bandwidth of the component carrier. The carrier power is reported in dBm when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_ACPGetResultsComponentCarrierAbsolutePower|

# **RFMXNR\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the component carrier power relative to its subblock power. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_ACPGetResultsComponentCarrierRelativePower|

# Lower Offset

# **RFMXNR\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the lower (negative) offset channel power. The carrier power is reported in dBm when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_ACPGetResultsLowerOffsetAbsolutePower|

# **RFMXNR\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power in lower (negative) offset channel relative to the total aggregated power. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_ACPGetResultsLowerOffsetRelativePower|

# Upper Offset

# **RFMXNR\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the upper (positive) offset channel power. The carrier power is reported in dBm when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXNR\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXNR\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_ACPGetResultsUpperOffsetAbsolutePower|

# **RFMXNR\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power in the upper (positive) offset channel relative to the total aggregated power. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_ACPGetResultsUpperOffsetRelativePower|

