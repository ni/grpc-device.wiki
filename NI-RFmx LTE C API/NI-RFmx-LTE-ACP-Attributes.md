# ACP Attributes
  - [**RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_ACP_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_ACP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_ACP_SUBBLOCK_INTEGRATION_BANDWIDTH)
  - [**Component Carrier**](#component-carrier)
    - [**RFMXLTE\_ATTR\_ACP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_ACP_COMPONENT_CARRIER_INTEGRATION_BANDWIDTH)
  - [**Offset**](#acp-offset)
    - [**RFMXLTE\_ATTR\_ACP\_CONFIGURABLE\_NUMBER\_OF\_OFFSETS\_ENABLED**](#RFMXLTE_ATTR_ACP_CONFIGURABLE_NUMBER_OF_OFFSETS_ENABLED)
    - [**RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_UTRA\_OFFSETS**](#RFMXLTE_ATTR_ACP_NUMBER_OF_UTRA_OFFSETS)
    - [**RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_EUTRA\_OFFSETS**](#RFMXLTE_ATTR_ACP_NUMBER_OF_EUTRA_OFFSETS)
    - [**RFMXLTE\_ATTR\_ACP\_EUTRA\_OFFSET\_DEFINITION**](#RFMXLTE_ATTR_ACP_EUTRA_OFFSET_DEFINITION)
    - [**RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_GSM\_OFFSETS**](#RFMXLTE_ATTR_ACP_NUMBER_OF_GSM_OFFSETS)
    - [**RFMXLTE\_ATTR\_ACP\_OFFSET\_FREQUENCY**](#RFMXLTE_ATTR_ACP_OFFSET_FREQUENCY)
    - [**RFMXLTE\_ATTR\_ACP\_OFFSET\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_ACP_OFFSET_INTEGRATION_BANDWIDTH)
  - [**RBW Filter**](#acp-rbwfilter)
    - [**RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXLTE_ATTR_ACP_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH**](#RFMXLTE_ATTR_ACP_RBW_FILTER_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_TYPE**](#RFMXLTE_ATTR_ACP_RBW_FILTER_TYPE)
  - [**Sweep Time**](#acp-sweep-time)
    - [**RFMXLTE\_ATTR\_ACP\_SWEEP\_TIME\_AUTO**](#RFMXLTE_ATTR_ACP_SWEEP_TIME_AUTO)
    - [**RFMXLTE\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL**](#RFMXLTE_ATTR_ACP_SWEEP_TIME_INTERVAL)
  - [**RFMXLTE\_ATTR\_ACP\_POWER\_UNITS**](#RFMXLTE_ATTR_ACP_POWER_UNITS)
  - [**RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_METHOD**](#RFMXLTE_ATTR_ACP_MEASUREMENT_METHOD)
  - [**Noise Calibration**](#acp-noisecal)
    - [**RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE**](#RFMXLTE_ATTR_ACP_NOISE_CALIBRATION_MODE)
    - [**Averaging**](#acp-noicecal-averaging)
      - [**RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**](#RFMXLTE_ATTR_ACP_NOISE_CALIBRATION_AVERAGING_AUTO)
      - [**RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_ACP_NOISE_CALIBRATION_AVERAGING_COUNT)
  - [**Noise Compensation**](#acp-noisecomp)
    - [**RFMXLTE\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED**](#RFMXLTE_ATTR_ACP_NOISE_COMPENSATION_ENABLED)
    - [**RFMXLTE\_ATTR\_ACP\_NOISE\_COMPENSATION\_TYPE**](#RFMXLTE_ATTR_ACP_NOISE_COMPENSATION_TYPE)
  - [**Averaging**](#acp-averaging)
    - [**RFMXLTE\_ATTR\_ACP\_AVERAGING\_ENABLED**](#RFMXLTE_ATTR_ACP_AVERAGING_ENABLED)
    - [**RFMXLTE\_ATTR\_ACP\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_ACP_AVERAGING_COUNT)
    - [**RFMXLTE\_ATTR\_ACP\_AVERAGING\_TYPE**](#RFMXLTE_ATTR_ACP_AVERAGING_TYPE)
  - [**RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_MODE**](#RFMXLTE_ATTR_ACP_MEASUREMENT_MODE)
  - [**FFT**](#acp-fft)
    - [**RFMXLTE\_ATTR\_ACP\_FFT\_OVERLAP\_MODE**](#RFMXLTE_ATTR_ACP_FFT_OVERLAP_MODE)
    - [**RFMXLTE\_ATTR\_ACP\_FFT\_OVERLAP**](#RFMXLTE_ATTR_ACP_FFT_OVERLAP)
  - [**Advanced**](#acp-advanced)
    - [**RFMXLTE\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**](#RFMXLTE_ATTR_ACP_IF_OUTPUT_POWER_OFFSET_AUTO)
    - [**RFMXLTE\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXLTE_ATTR_ACP_NEAR_IF_OUTPUT_POWER_OFFSET)
    - [**RFMXLTE\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXLTE_ATTR_ACP_FAR_IF_OUTPUT_POWER_OFFSET)
    - [**RFMXLTE\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE**](#RFMXLTE_ATTR_ACP_SEQUENTIAL_FFT_SIZE)
  - [**RFMXLTE\_ATTR\_ACP\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXLTE_ATTR_ACP_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXLTE\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_ACP_ALL_TRACES_ENABLED)
  - [**RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXLTE_ATTR_ACP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#acp-results)
    - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_TOTAL_AGGREGATED_POWER)
    - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_CENTER\_FREQUENCY**](#RFMXLTE_ATTR_ACP_RESULTS_SUBBLOCK_CENTER_FREQUENCY)
    - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_ACP_RESULTS_SUBBLOCK_INTEGRATION_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_SUBBLOCK_POWER)
    - [**Component Carrier**](#acp-results-cc)
      - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_COMPONENT_CARRIER_ABSOLUTE_POWER)
      - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_COMPONENT_CARRIER_RELATIVE_POWER)
    - [**Lower Offset**](#acp-results-lower-offset)
      - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_LOWER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_LOWER_OFFSET_RELATIVE_POWER)
    - [**Upper Offset**](#acp-results-upper-offset)
      - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_UPPER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXLTE\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**](#RFMXLTE_ATTR_ACP_RESULTS_UPPER_OFFSET_RELATIVE_POWER)
# **RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_ACPGetMeasurementEnabled<br>Set Function: RFmxLTE\_ACPSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_ACP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of a subblock. This value is expressed in Hz. Integration bandwidth is the span from the left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_ACPGetSubblockIntegrationBandwidth|

# Component Carrier

# **RFMXLTE\_ATTR\_ACP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of the component carrier (CC). This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxLTE\_ACPGetComponentCarrierIntegrationBandwidth|

# ACP Offset

# **RFMXLTE\_ATTR\_ACP\_CONFIGURABLE\_NUMBER\_OF\_OFFSETS\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the number of offsets is computed by measurement or configured by you.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>When the carrier bandwidth is 200 kHz or the RFMXLTE\_ATTR\_LINK\_DIRECTION is RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK, the default value is False. The default value is True, otherwise.<br><br>Incase of downlink, this attribute is applicable only for number of EUTRA offsets. For the number of UTRA offsets, only 3GPP specification defined values are supported.<br><br>Get Function: RFmxLTE\_ACPGetConfigurableNumberOfOffsetsEnabled<br>Set Function: RFmxLTE\_ACPSetConfigurableNumberOfOffsetsEnabled|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_CONFIGURABLE\_NUMBER\_OF\_OFFSETS\_ENABLED\_FALSE (0)|Measurement will set the number of offsets. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_CONFIGURABLE\_NUMBER\_OF\_OFFSETS\_ENABLED\_TRUE (1)|Measurement will use the user configured value for number of offsets. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_UTRA\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of universal terrestrial radio access (UTRA) adjacent channel offsets to be configured at offset positions, when you set the ACP Configurable Number of Offset Enabled attribute to True.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1, when you set the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH to 200.0 k.<br><br>The default value is 0, when when you set the RFMXLTE\_ATTR\_BAND attribute to 46 or RFMXLTE\_ATTR\_DUPLEX\_SCHEME attribute to RFMXLTE\_VAL\_DUPLEX\_SCHEME\_LAA.<br><br>The default value is 2 for all other configurations.In case of downlink, only 3GPP specification defined values are supported. In case of non-contiguous carrier aggregation, the configured value will be used only for the outer offsets and the offset channels in the gap region are defined as per the 3GPP specification. Offset power reference for the outer UTRA offsets are set according to the value of RFMXLTE\_ATTR\_ACP\_EUTRA\_OFFSET\_DEFINITION attribute.<br><br>Get Function: RFmxLTE\_ACPGetNumberOfUTRAOffsets<br>Set Function: RFmxLTE\_ACPSetNumberOfUTRAOffsets|

# **RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_EUTRA\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of evolved universal terrestrial radio access (E-UTRA) adjacent channel offsets to be configured at offset positions, when you set the ACP Configurable Number of Offset Enabled attribute to True.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0, when carrier bandwidth is 200 kHz. The default value is 2 for downlink and 1 for uplink, otherwise.<br><br>In case of non-contiguous carrier aggregation, the configured value will be used only for the outer offsets and the offset channels in the gap region are defined as per the 3GPP specification. Offset integration bandwidth and offset power reference for the outer E-UTRA offsets are set according to the value of RFMXLTE\_ATTR\_ACP\_EUTRA\_OFFSET\_DEFINITION attribute.<br><br>Get Function: RFmxLTE\_ACPGetNumberOfEUTRAOffsets<br>Set Function: RFmxLTE\_ACPSetNumberOfEUTRAOffsets|

# **RFMXLTE\_ATTR\_ACP\_EUTRA\_OFFSET\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the evolved universal terrestrial radio access (E-UTRA) offset channel definition.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>In case of non-contiguous, the inner offset channel definition will be configured internally as per the 3GPP specification. Offset power reference for the outer UTRA offsets are set according to RFMXLTE\_ATTR\_ACP\_EUTRA\_OFFSET\_DEFINITION attribute.<br><br>The default value is RFMXLTE\_VAL\_ACP\_EUTRA\_OFFSET\_DEFINITION\_AUTO.<br><br>Get Function: RFmxLTE\_ACPGetEUTRAOffsetDefinition<br>Set Function: RFmxLTE\_ACPSetEUTRAOffsetDefinition|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_EUTRA\_OFFSET\_DEFINITION\_AUTO (0)|Measurement will set the EUTRA definition and offset power reference based on the link direction. For downlink, the definition is Closest and for uplink, it is Composite. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_EUTRA\_OFFSET\_DEFINITION\_CLOSEST (1)|Integration bandwidth is derived from the closest LTE carrier. Offset power reference is set to Closest internally. |
|RFMXLTE\_VAL\_ACP\_EUTRA\_OFFSET\_DEFINITION\_COMPOSITE (2)|Integration bandwidth is derived from the aggregated sub-block bandwidth. Offset power reference is set as Composite Sub-Block. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_GSM\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of GSM adjacent channel offsets to be configured when you set the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH to 200.0 k and the ACP Configurable Number of Offset Enabled attribute to True.<br><br>The frequency offset from the center of NB-IOT carrier to the center of the first offset is 300 kHz as defined in the 3GPP specification. The center of every other offset is placed at 200 kHz from the previous offset's center.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1, when you set the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH attribute to is 200.0 k. The default value is 0, otherwise.<br><br>Get Function: RFmxLTE\_ACPGetNumberOfGSMOffsets<br>Set Function: RFmxLTE\_ACPSetNumberOfGSMOffsets|

# **RFMXLTE\_ATTR\_ACP\_OFFSET\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the offset frequency of an offset channel. This value is expressed in Hz. When you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK, the offset frequency is computed from the center of a reference component carrier/subblock to the center of the nearest RBW filter of the offset channel. When you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK, the offset frequency is computed from the center of the closest component carrier to the center of the nearest RBW filter of the offset channel.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>The default value is 10 MHz.<br><br>Get Function: RFmxLTE\_ACPGetOffsetFrequency|

# **RFMXLTE\_ATTR\_ACP\_OFFSET\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of an offset carrier. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxLTE\_ACPGetOffsetIntegrationBandwidth|

# ACP Rbwfilter

# **RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the RBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxLTE\_ACPGetRBWFilterAutoBandwidth<br>Set Function: RFmxLTE\_ACPSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the RBW filter, used to sweep the acquired signal, when you set the RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 30000.<br><br>Get Function: RFmxLTE\_ACPGetRBWFilterBandwidth<br>Set Function: RFmxLTE\_ACPSetRBWFilterBandwidth|

# **RFMXLTE\_ATTR\_ACP\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the shape of the RBW filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED.<br><br>Get Function: RFmxLTE\_ACPGetRBWFilterType<br>Set Function: RFmxLTE\_ACPSetRBWFilterType|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# ACP Sweep Time

# **RFMXLTE\_ATTR\_ACP\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxLTE\_ACPGetSweepTimeAuto<br>Set Function: RFmxLTE\_ACPSetSweepTimeAuto|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXLTE\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement uses a sweep time of 1 ms. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXLTE\_ATTR\_ACP\_SWEEP\_TIME\_AUTO attribute to RFMXLTE\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxLTE\_ACPGetSweepTimeInterval<br>Set Function: RFmxLTE\_ACPSetSweepTimeInterval|

# **RFMXLTE\_ATTR\_ACP\_POWER\_UNITS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the units for absolute power.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM.<br><br>Get Function: RFmxLTE\_ACPGetPowerUnits<br>Set Function: RFmxLTE\_ACPSetPowerUnits|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ (1)|The absolute powers are reported in dBm/Hz. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the method for performing the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL.<br><br>Get Function: RFmxLTE\_ACPGetMeasurementMethod<br>Set Function: RFmxLTE\_ACPSetMeasurementMethod|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL (0)|The ACP measurement acquires the spectrum using the same signal analyzer setting across frequency bands. Use this method when measurement speed is desirable over higher dynamic range. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1)|The ACP measurement acquires the spectrum using the hardware-specific optimizations for different frequency bands. Use this method to get the best dynamic range. Supported Devices: PXIe-5665/5668 |
|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT (2)|The ACP measurement acquires all the samples specified by the RFMXLTE\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL attribute and divides them in to smaller chunks of equal size defined by the RFMXLTE\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute. FFT is computed for each chunk. The resultant FFTs are averaged to get the spectrum used to compute the ACP. If the total acquired samples is not an integer multiple of the FFT size, the remaining samples at the end of the acquisition are not used. Use this method to optimize for speed. The accuracy of results may be reduced when using this measurement method. |

|||
| :- | :- |

# ACP Noisecal

# **RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the noise calibration and measurement is performed automatically by the measurement or by you. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO.<br><br>Get Function: RFmxLTE\_ACPGetNoiseCalibrationMode<br>Set Function: RFmxLTE\_ACPSetNoiseCalibrationMode|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_MANUAL (0)|When you set the RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to Noise Calibrate, you can initiate instrument noise calibration for ACP manually. When you set the RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to RFMXLTE\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE, you can initiate the ACP measurement manually. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO (1)|When you set the RFMXLTE\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE, RFmx sets the Input Isolation Enabled attribute to Enabled and calibrates the instrument noise in the current state of the instrument. After that, the RFmx resets Input Isolation Enabled attribute and performs the ACP measurement including compensation for the noise contribution of the instrument. The RFmx skips noise calibration in this mode if valid noise calibration data is already cached. |

|||
| :- | :- |

# ACP Noicecal Averaging

# **RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether RFmx automatically computes the averaging count used for instrument noise calibration.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE.<br><br>Get Function: RFmxLTE\_ACPGetNoiseCalibrationAveragingAuto<br>Set Function: RFmxLTE\_ACPSetNoiseCalibrationAveragingAuto|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE (0)|The RFmx uses the averages that you set for RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT attribute. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE (1)|The RFmx uses the following averaging counts: |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the averaging count used for noise calibration when you set the RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO attribute to RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 32.<br><br>Get Function: RFmxLTE\_ACPGetNoiseCalibrationAveragingCount<br>Set Function: RFmxLTE\_ACPSetNoiseCalibrationAveragingCount|

# ACP Noisecomp

# **RFMXLTE\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether RFmx compensates for the instrument noise while performing the measurement when you set the RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE attribute to RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO, or when you set the RFMXLTE\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE attribute to RFMXLTE\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_MANUAL and the RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to RFMXLTE\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ACPGetNoiseCompensationEnabled<br>Set Function: RFmxLTE\_ACPSetNoiseCompensationEnabled|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables compensation of the channel powers for the noise floor of the signal analyzer. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables compensation of the channel powers for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the ACP measurement and cached for future use. If the signal analyzer or the measurement parameters change, noise floors are remeasured. Supported Devices: PXIe-5663/5665/5668, PXIe-5830/5831/5832 |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_NOISE\_COMPENSATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the noise compensation type. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION.<br><br>Get Function: RFmxLTE\_ACPGetNoiseCompensationType<br>Set Function: RFmxLTE\_ACPSetNoiseCompensationType|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION (0)|Compensates for noise from the analyzer and the 50 ohm termination. The measured power values are in excess of the thermal noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_ONLY (1)|Compensates for analyzer noise only. |

|||
| :- | :- |

# ACP Averaging

# **RFMXLTE\_ATTR\_ACP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ACPGetAveragingEnabled<br>Set Function: RFmxLTE\_ACPSetAveragingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE (1)|The ACP measurement uses the value of the RFMXLTE\_ATTR\_ACP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the ACP measurement is averaged. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXLTE\_ATTR\_ACP\_AVERAGING\_ENABLED attribute to RFMXLTE\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_ACPGetAveragingCount<br>Set Function: RFmxLTE\_ACPSetAveragingCount|

# **RFMXLTE\_ATTR\_ACP\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Default value is RMS.<br><br>Get Function: RFmxLTE\_ACPGetAveragingType<br>Set Function: RFmxLTE\_ACPSetAveragingType|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations, but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the ACP measurement. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxLTE\_ACPGetMeasurementMode<br>Set Function: RFmxLTE\_ACPSetMeasurementMode|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE (0)|ACP measurement is performed on the acquired signal. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|Manual noise calibration of the signal analyzer is performed for the ACP measurement. |

|||
| :- | :- |

# ACP FFT

# **RFMXLTE\_ATTR\_ACP\_FFT\_OVERLAP\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies how overlapping is applied when computing the FFT of the acquired samples.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_DISABLED.<br><br>Get Function: RFmxLTE\_ACPGetFFTOverlapMode<br>Set Function: RFmxLTE\_ACPSetFFTOverlapMode|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_DISABLED (0)|Indicates that overlapping is not applied to the acquired samples. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_AUTOMATIC (1)|Indicates that the RFmx automatically chooses optimal values of the RFMXLTE\_ATTR\_ACP\_FFT\_OVERLAP attribute based on the measurement configuration. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_FFT\_OVERLAP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the number of samples to overlap between consecutive chunks while performing FFT. This value is expressed as a percentage of Sequential FFT Size when you set the RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxLTE\_ACPGetFFTOverlap|

# ACP Advanced

# **RFMXLTE\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes an appropriate IF output power level offset for the offset channels to improve the dynamic range of the ACP measurement. This attribute is applicable only when you set the RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE.<br><br>Get Function: RFmxLTE\_ACPGetIFOutputPowerOffsetAuto<br>Set Function: RFmxLTE\_ACPSetIFOutputPowerOffsetAuto|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE (0)|The measurement sets the IF output power level offset using the values of the RFMXLTE\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET and RFMXLTE\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET attributes. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE (1)|The measurement automatically computes an IF output power level offset for the offset channels to improve the dynamic range of the ACP measurement. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the offset that is needed to adjust the IF output power levels for the offset channels that are near the carrier channel to improve the dynamic range. This value is expressed in dB. This attribute is applicable only when you set the RFMXLTE\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXLTE\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE and RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_ACPGetNearIFOutputPowerOffset<br>Set Function: RFmxLTE\_ACPSetNearIFOutputPowerOffset|

# **RFMXLTE\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the offset that is needed to adjust the IF output power levels for the offset channels that are far from the carrier channel to improve the dynamic range. This value is expressed in dB. This attribute is applicable only when you set the RFMXLTE\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXLTE\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE and RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 20.<br><br>Get Function: RFmxLTE\_ACPGetFarIFOutputPowerOffset<br>Set Function: RFmxLTE\_ACPSetFarIFOutputPowerOffset|

# **RFMXLTE\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the FFT size, when you set the RFMXLTE\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 512.<br><br>Get Function: RFmxLTE\_ACPGetSequentialFFTSize<br>Set Function: RFmxLTE\_ACPSetSequentialFFTSize|

# **RFMXLTE\_ATTR\_ACP\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in measurements, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxLTE\_ACPGetAmplitudeCorrectionType<br>Set Function: RFmxLTE\_ACPSetAmplitudeCorrectionType|
|**Values:**||

|RFMXLTE\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_ACPGetAllTracesEnabled<br>Set Function: RFmxLTE\_ACPSetAllTracesEnabled|

# **RFMXLTE\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the ACP measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_ACPGetNumberOfAnalysisThreads<br>Set Function: RFmxLTE\_ACPSetNumberOfAnalysisThreads|

# ACP Results

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the frequency bins over the integration bandwidths of all subblocks. The sum includes the power in inter-carrier gaps within a subblock but it does not include the power in subblock gaps.<br><br>When you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM, the attribute returns the total integrated power in dBm of all the active carriers measured. When you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ, the attribute returns the power spectral density in dBm/Hz based on the power in all the active carriers measured.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxLTE\_ACPGetResultsTotalAggregatedPower|

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_CENTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the absolute center frequency of the subblock, which is the center of the subblock integration bandwidth. This value is expressed in Hz. Integration bandwidth is the span from the left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ACPGetResultsSubblockCenterFrequency|

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth used in calculating the power of the subblock. This value is expressed in Hz. Integration bandwidth is the span from left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock. <br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ACPGetResultsSubblockIntegrationBandwidth|

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_SUBBLOCK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the frequency bins over the integration bandwidth of subblock.<br><br>When you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM, the attribute returns the total subblock power in dBm of all the active carriers measured over the subblock. When you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ, the attribute returns the power spectral density in dBm/Hz based on the power in all the active carriers measured over the subblock.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ACPGetResultsSubblockPower|

# ACP Results Cc

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power measured over the integration bandwidth of the carrier. The carrier power is reported in dBm when you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ACPGetResultsComponentCarrierAbsolutePower|

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the component carrier power relative to its subblock power. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ACPGetResultsComponentCarrierRelativePower|

# ACP Results Lower Offset

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the lower (negative) offset channel power. For the intra-band non-contiguous type of carrier aggregation, if this offset is not applicable, a NaN is returned. The offset channel power is reported in dBm when you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Refer to the 3GPP 36.521 specification for more information about the applicability of an offset channel. Refer to the LTE Uplink Adjacent Channel Power and LTE Downlink Adjacent Channel Power topics for more information.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ACPGetResultsLowerOffsetAbsolutePower|

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power in lower (negative) offset channel relative to the total aggregated power. This value is expressed in dB. For the intra-band noncontiguous type of carrier aggregation, if this offset is not applicable, a NaN is returned. Refer to the 3GPP TS 36.521 specification for more information about the applicability of the offset channel.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Adjacent Channel Power and LTE Downlink Adjacent Channel Power topics for more information.<br><br>Get Function: RFmxLTE\_ACPGetResultsLowerOffsetRelativePower|

# ACP Results Upper Offset

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the upper (positive) offset channel power. For the intra-band noncontiguous type of carrier aggregation, if this offset is not applicable, the attribute returns a NaN. The offset channel power is reported in dBm when you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXLTE\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ.<br><br>Refer to the 3GPP TS 36.521 specification for more information about the applicability of offset channel. Refer to the LTE Uplink Adjacent Channel Power and LTE Downlink Adjacent Channel Power topics for more information about ACP offsets.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ACPGetResultsUpperOffsetAbsolutePower|

# **RFMXLTE\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power in the upper (positive) offset channel relative to the total aggregated power. This value is expressed in dB. For the intra-band noncontiguous type of carrier aggregation, if this offset is not applicable, a NaN is returned. Refer to the 3GPP TS 36.521 specification for more information about the applicability of the offset channel. <br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Adjacent Channel Power and LTE Downlink Adjacent Channel Power topics for more information about ACP offsets.<br><br>Get Function: RFmxLTE\_ACPGetResultsUpperOffsetRelativePower|

