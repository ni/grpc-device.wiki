# SEM Attributes
  - [**RFMXLTE\_ATTR\_SEM\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_SEM_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_SEM\_UPLINK\_MASK\_TYPE**](#RFMXLTE_ATTR_SEM_UPLINK_MASK_TYPE)
  - [**RFMXLTE\_ATTR\_SEM\_DOWNLINK\_MASK\_TYPE**](#RFMXLTE_ATTR_SEM_DOWNLINK_MASK_TYPE)
  - [**RFMXLTE\_ATTR\_SEM\_SIDELINK\_MASK\_TYPE**](#RFMXLTE_ATTR_SEM_SIDELINK_MASK_TYPE)
  - [**Downlink**](#sem-downlink)
    - [**RFMXLTE\_ATTR\_SEM\_DELTA\_F\_MAXIMUM**](#RFMXLTE_ATTR_SEM_DELTA_F_MAXIMUM)
    - [**RFMXLTE\_ATTR\_SEM\_AGGREGATED\_MAXIMUM\_POWER**](#RFMXLTE_ATTR_SEM_AGGREGATED_MAXIMUM_POWER)
  - [**RFMXLTE\_ATTR\_SEM\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_SEM_SUBBLOCK_INTEGRATION_BANDWIDTH)
  - [**RFMXLTE\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH**](#RFMXLTE_ATTR_SEM_SUBBLOCK_AGGREGATED_CHANNEL_BANDWIDTH)
  - [**Component Carrier**](#sem-cc)
    - [**RFMXLTE\_ATTR\_SEM\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_SEM_COMPONENT_CARRIER_INTEGRATION_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_SEM\_COMPONENT\_CARRIER\_MAXIMUM\_OUTPUT\_POWER**](#RFMXLTE_ATTR_SEM_COMPONENT_CARRIER_MAXIMUM_OUTPUT_POWER)
  - [**Offset**](#sem-offset)
    - [**RFMXLTE\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS**](#RFMXLTE_ATTR_SEM_NUMBER_OF_OFFSETS)
    - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY**](#RFMXLTE_ATTR_SEM_OFFSET_START_FREQUENCY)
    - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY**](#RFMXLTE_ATTR_SEM_OFFSET_STOP_FREQUENCY)
    - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_SIDEBAND**](#RFMXLTE_ATTR_SEM_OFFSET_SIDEBAND)
    - [**RBW Filter**](#sem-rbw-filter)
      - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH**](#RFMXLTE_ATTR_SEM_OFFSET_RBW_FILTER_BANDWIDTH)
      - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE**](#RFMXLTE_ATTR_SEM_OFFSET_RBW_FILTER_TYPE)
    - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL**](#RFMXLTE_ATTR_SEM_OFFSET_BANDWIDTH_INTEGRAL)
    - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK**](#RFMXLTE_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK)
    - [**Absolute Limit**](#sem-absolute-limit)
      - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START**](#RFMXLTE_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START)
      - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP**](#RFMXLTE_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP)
    - [**Relative Limit**](#sem-relative-limit)
      - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START**](#RFMXLTE_ATTR_SEM_OFFSET_RELATIVE_LIMIT_START)
      - [**RFMXLTE\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_STOP**](#RFMXLTE_ATTR_SEM_OFFSET_RELATIVE_LIMIT_STOP)
  - [**Sweep Time**](#sem-sweep-time)
    - [**RFMXLTE\_ATTR\_SEM\_SWEEP\_TIME\_AUTO**](#RFMXLTE_ATTR_SEM_SWEEP_TIME_AUTO)
    - [**RFMXLTE\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL**](#RFMXLTE_ATTR_SEM_SWEEP_TIME_INTERVAL)
  - [**Averaging**](#sem-averaging)
    - [**RFMXLTE\_ATTR\_SEM\_AVERAGING\_ENABLED**](#RFMXLTE_ATTR_SEM_AVERAGING_ENABLED)
    - [**RFMXLTE\_ATTR\_SEM\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_SEM_AVERAGING_COUNT)
    - [**RFMXLTE\_ATTR\_SEM\_AVERAGING\_TYPE**](#RFMXLTE_ATTR_SEM_AVERAGING_TYPE)
  - [**RFMXLTE\_ATTR\_SEM\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXLTE_ATTR_SEM_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXLTE\_ATTR\_SEM\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_SEM_ALL_TRACES_ENABLED)
  - [**RFMXLTE\_ATTR\_SEM\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXLTE_ATTR_SEM_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#sem-results)
    - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_TOTAL_AGGREGATED_POWER)
    - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_MEASUREMENT\_STATUS**](#RFMXLTE_ATTR_SEM_RESULTS_MEASUREMENT_STATUS)
    - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_CENTER\_FREQUENCY**](#RFMXLTE_ATTR_SEM_RESULTS_SUBBLOCK_CENTER_FREQUENCY)
    - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_SEM_RESULTS_SUBBLOCK_INTEGRATION_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_SUBBLOCK_POWER)
    - [**Component Carrier**](#sem-results-cc)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_COMPONENT_CARRIER_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_INTEGRATED\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_COMPONENT_CARRIER_RELATIVE_INTEGRATED_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_PEAK\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_COMPONENT_CARRIER_ABSOLUTE_PEAK_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_PEAK\_FREQUENCY**](#RFMXLTE_ATTR_SEM_RESULTS_COMPONENT_CARRIER_PEAK_FREQUENCY)
    - [**Lower Offset**](#sem-results-lower-offset)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MEASUREMENT\_STATUS**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_MEASUREMENT_STATUS)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_RELATIVE_INTEGRATED_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_ABSOLUTE_PEAK_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_PEAK\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_RELATIVE_PEAK_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_PEAK\_FREQUENCY**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_PEAK_FREQUENCY)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_ABSOLUTE_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_RELATIVE\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_RELATIVE_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_FREQUENCY**](#RFMXLTE_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_FREQUENCY)
    - [**Upper Offset**](#sem-results-upper-offset)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MEASUREMENT\_STATUS**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_MEASUREMENT_STATUS)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_RELATIVE_INTEGRATED_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_ABSOLUTE_PEAK_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_PEAK\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_RELATIVE_PEAK_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_PEAK\_FREQUENCY**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_PEAK_FREQUENCY)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_ABSOLUTE_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_RELATIVE\_POWER**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_RELATIVE_POWER)
      - [**RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_FREQUENCY**](#RFMXLTE_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_FREQUENCY)
# **RFMXLTE\_ATTR\_SEM\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal and result instances. Refer to the Selector String topic for information about the string syntax for named signals and named results.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_SEMGetMeasurementEnabled<br>Set Function: RFmxLTE\_SEMSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_SEM\_UPLINK\_MASK\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the spectrum emission mask used in the measurement for uplink. Each mask type refers to a different Network Signalled (NS) value. General CA Class B, CA\_NS\_04, and CA\_NC\_NS\_01 refers to carrier aggregation case. You must set the mask type to Custom to configure the custom offset masks. Refer to section 6.6.2.1 of the 3GPP 36.521 specification for more information about standard-defined mask types.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL\_NS01.<br><br>Get Function: RFmxLTE\_SEMGetUplinkMaskType<br>Set Function: RFmxLTE\_SEMSetUplinkMaskType|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL\_NS01 (0)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.1.5-1, 6.6.2.1.5-2, 6.6.2.1A.5-1, 6.6.2.1A.1.5-2, 6.6.2.1A.1.5-3, and 6.6.2.1A.5-4 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS03\_OR\_NS11\_OR\_NS20\_OR\_NS21 (1)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.1-1 and 6.6.2.2.5.1-2 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS04 (2)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2.3.2-3 in section 6.6.2 of the 3GPP TS 36.521-1 specification. When RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH is 1.4MHz or 3MHz, the measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.2-1 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS06\_OR\_NS07 (3)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.3-1 and 6.6.2.2.5.3-2 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CANS04 (4)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2A.1.5.1-1 in section 6.6.2 of the 3GPP TS 36.521-1 specification. This mask applies only for aggregated carriers. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CUSTOM (5)|You need to configure the RFMXLTE\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS, RFMXLTE\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY, RFMXLTE\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY, RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START, RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP, RFMXLTE\_ATTR\_SEM\_OFFSET\_SIDEBAND, RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH, RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE, and RFMXLTE\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL attributes for each offset. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL\_CACLASSB (6)|The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.1A.1.5-3 and 6.6.2.1A.1.5-4 in section 6.6.2 of 3GPP TS 36.521-1 specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CANCNS01 (7)|The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.2A.3.5-1 and 6.6.2.2A.3.5-2 in section 6.6.2 of 3GPP TS 36.521-1 specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS27 (8)|The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.4-1 in section 6.6.2.2.5.4 of 3GPP TS 36.521-1 specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS35 (9)|The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.5-1 in section 6.6.2.2.5.5 of 3GPP TS 36.521-1 specification. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_DOWNLINK\_MASK\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the limits to be used in the measurement for downlink. Refer to section 6.6.3 of the 3GPP 36.141 specification for more information about standard-defined mask types.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_ENODEB\_CATEGORY\_BASED.<br><br>Get Function: RFmxLTE\_SEMGetDownlinkMaskType<br>Set Function: RFmxLTE\_SEMSetDownlinkMaskType|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_ENODEB\_CATEGORY\_BASED (0)|The limits are applied based on RFMXLTE\_ATTR\_ENODEB\_CATEGORY attribute. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_BAND46 (1)|The limits are applied based on Band 46 test requirements. |
|RFMXLTE\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_CUSTOM (5)|You need to configure the RFMXLTE\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS, RFMXLTE\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY, RFMXLTE\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY, RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START, RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP, RFMXLTE\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START, RFMXLTE\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_STOP, RFMXLTE\_ATTR\_SEM\_OFFSET\_SIDEBAND, RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH, RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE, and RFMXLTE\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL attributes for each offset. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_SIDELINK\_MASK\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the spectrum emission mask used in the measurement for sidelink. Each mask type refers to a different Network Signalled (NS) value. You must set the mask type to Custom to configure the custom offset masks. Refer to section 6.6.2 of the 3GPP 36.521 specification for more information about standard-defined mask types.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SEM\_SIDELINK\_MASK\_TYPE\_GENERAL\_NS01.<br><br>Get Function: RFmxLTE\_SEMGetSidelinkMaskType<br>Set Function: RFmxLTE\_SEMSetSidelinkMaskType|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_SIDELINK\_MASK\_TYPE\_GENERAL\_NS01 (0)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.1G.1.5-1 and Table 6.6.2.1G.3.5-1 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_SIDELINK\_MASK\_TYPE\_NS33\_OR\_NS34 (1)|The measurement selects the offset frequencies and limits for the SEM as defined in Table Table 6.6.2.2G.1.5-1 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXLTE\_VAL\_SEM\_SIDELINK\_MASK\_TYPE\_CUSTOM (5)|You need to configure the RFMXLTE\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS, RFMXLTE\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY, RFMXLTE\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY, RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START, RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP, RFMXLTE\_ATTR\_SEM\_OFFSET\_SIDEBAND, RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH, RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE, and RFMXLTE\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL attributes for each offset. |

|||
| :- | :- |

# SEM Downlink

# **RFMXLTE\_ATTR\_SEM\_DELTA\_F\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the stop frequency for the last offset segment to be used in the measurement. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 15 MHz. The minimum value is 9.5 MHz. This attribute is considered for downlink only when you set the SEM DL Mask Type attribute to either eNodeB Category Based or Band 46.<br><br>Get Function: RFmxLTE\_SEMGetDeltaFMaximum<br>Set Function: RFmxLTE\_SEMSetDeltaFMaximum|

# **RFMXLTE\_ATTR\_SEM\_AGGREGATED\_MAXIMUM\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the aggregated maximum output power of all transmit antenna connectors. This value is expressed in dBm. Refer to the Section 6.6.3 of 3GPP 36.141 specification for more details.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. Valid values are within 20, inclusive. This attribute is considered only when you set the Link Direction attribute to Downlink, eNodeB Category attribute to Home Base Station, and SEM DL Mask Type attribute to eNodeB Category Based.<br><br>Get Function: RFmxLTE\_SEMGetAggregatedMaximumPower<br>Set Function: RFmxLTE\_SEMSetAggregatedMaximumPower|

# **RFMXLTE\_ATTR\_SEM\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth of a subblock. This value is expressed in Hz. Integration bandwidth is the span from the left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_SEMGetSubblockIntegrationBandwidth|

# **RFMXLTE\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the aggregated channel bandwidth of a configured subblock. This value is expressed in Hz. The aggregated channel bandwidth is the sum of the subblock integration bandwidth and the guard bands on either side of the subblock integration bandwidth.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_SEMGetSubblockAggregatedChannelBandwidth|

# SEM Cc

# **RFMXLTE\_ATTR\_SEM\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth of a component carrier. This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxLTE\_SEMGetComponentCarrierIntegrationBandwidth|

# **RFMXLTE\_ATTR\_SEM\_COMPONENT\_CARRIER\_MAXIMUM\_OUTPUT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the maximum output power, Pmax,c, per carrier that is used only to choose the limit table for Medium Range Base Station. For more details please refer to the section 6.6.3 of 3GPP 36.141 specification.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are within 38, inclusive. This attribute is considered only when you set the Link Direction attribute to Downlink, eNodeB Category attribute to Medium Range Base Station, and SEM DL Mask Type attribute to eNodeB Category Based.<br><br>Get Function: RFmxLTE\_SEMGetComponentCarrierMaximumOutputPower<br>Set Function: RFmxLTE\_SEMSetComponentCarrierMaximumOutputPower|

# SEM Offset

# **RFMXLTE\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of SEM offset segments.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_SEMGetNumberOfOffsets<br>Set Function: RFmxLTE\_SEMSetNumberOfOffsets|

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the start frequency of an offset segment relative to the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH edge (single carrier) or RFMXLTE\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH edge (multi-carrier). This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_SEMGetOffsetStartFrequency<br>Set Function: RFmxLTE\_SEMSetOffsetStartFrequency|

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the stop frequency of an offset segment relative to the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH edge (single carrier) or RFMXLTE\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH edge (multi-carrier). This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxLTE\_SEMGetOffsetStopFrequency<br>Set Function: RFmxLTE\_SEMSetOffsetStopFrequency|

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_SIDEBAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the offset segment is present either on one side or on both sides of a carrier.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH.<br><br>Get Function: RFmxLTE\_SEMGetOffsetSideband<br>Set Function: RFmxLTE\_SEMSetOffsetSideband|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment to the left of the leftmost carrier. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures an upper offset segment to the right of the rightmost carrier. |
|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2)|Configures both the negative and the positive offset segments. |

|||
| :- | :- |

# SEM RBW Filter

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of an RBW filter used to sweep an acquired offset segment. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is 30000 Hz.<br><br>Get Function: RFmxLTE\_SEMGetOffsetRBWFilterBandwidth<br>Set Function: RFmxLTE\_SEMSetOffsetRBWFilterBandwidth|

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the shape of a digital RBW filter.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxLTE\_SEMGetOffsetRBWFilterType<br>Set Function: RFmxLTE\_SEMSetOffsetRBWFilterType|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the resolution of a spectrum to compare with the spectral mask limits as an integer multiple of the RBW.<br><br>When you set this attribute to a value greater than 1, the measurement acquires the spectrum with a narrow resolution and then processes it digitally to get a wider resolution that is equal to the product of a bandwidth integral and a RBW.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_SEMGetOffsetBandwidthIntegral<br>Set Function: RFmxLTE\_SEMSetOffsetBandwidthIntegral|

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the criteria to determine the measurement fail status.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABSOLUTE.When you set the Link Direction attribute to Downlink, all the values of limit fail mask are supported but when you set the Link Direction attribute to Uplink, the measurement internally sets the value of limit fail mask to Absolute.<br><br>Get Function: RFmxLTE\_SEMGetOffsetLimitFailMask<br>Set Function: RFmxLTE\_SEMSetOffsetLimitFailMask|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABS\_AND\_REL (0)|Specifies the fail in measurement if the power in the segment exceeds both the absolute and relative masks. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABS\_OR\_REL (1)|Specifies the fail in measurement if the power in the segment exceeds either the absolute or relative mask. |
|RFMXLTE\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABSOLUTE (2)|Specifies the fail in measurement if the power in the segment exceeds the absolute mask. |
|RFMXLTE\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_RELATIVE (3)|Specifies the fail in measurement if the power in the segment exceeds the relative mask. |

|||
| :- | :- |

# SEM Absolute Limit

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the absolute power limit corresponding to the beginning of an offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is -16.5.<br><br>Get Function: RFmxLTE\_SEMGetOffsetAbsoluteLimitStart<br>Set Function: RFmxLTE\_SEMSetOffsetAbsoluteLimitStart|

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the absolute power limit corresponding to the end of an offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is -16.5.<br><br>Get Function: RFmxLTE\_SEMGetOffsetAbsoluteLimitStop<br>Set Function: RFmxLTE\_SEMSetOffsetAbsoluteLimitStop|

# SEM Relative Limit

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the relative power limit corresponding to the beginning of the offset segment. This value is expressed in dB.<br><br>This attribute is considered only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is -51.5.<br><br>Get Function: RFmxLTE\_SEMGetOffsetRelativeLimitStart<br>Set Function: RFmxLTE\_SEMSetOffsetRelativeLimitStart|

# **RFMXLTE\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_STOP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the relative power limit corresponding to the end of the offset segment. This value is expressed in dB.<br><br>This attribute is considered only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to configure or read this attribute.<br><br>The default value is -58.5.<br><br>Get Function: RFmxLTE\_SEMGetOffsetRelativeLimitStop<br>Set Function: RFmxLTE\_SEMSetOffsetRelativeLimitStop|

# SEM Sweep Time

# **RFMXLTE\_ATTR\_SEM\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxLTE\_SEMGetSweepTimeAuto<br>Set Function: RFmxLTE\_SEMSetSweepTimeAuto|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXLTE\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement uses a sweep time of 1 ms. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXLTE\_ATTR\_SEM\_SWEEP\_TIME\_AUTO attribute to RFMXLTE\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxLTE\_SEMGetSweepTimeInterval<br>Set Function: RFmxLTE\_SEMSetSweepTimeInterval|

# SEM Averaging

# **RFMXLTE\_ATTR\_SEM\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_SEMGetAveragingEnabled<br>Set Function: RFmxLTE\_SEMSetAveragingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE (1)|The SEM measurement uses the value of the RFMXLTE\_ATTR\_SEM\_AVERAGING\_COUNT attribute as the number of acquisitions over which the SEM measurement is averaged. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXLTE\_ATTR\_SEM\_AVERAGING\_ENABLED attribute to RFMXLTE\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_SEMGetAveragingCount<br>Set Function: RFmxLTE\_SEMSetAveragingCount|

# **RFMXLTE\_ATTR\_SEM\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxLTE\_SEMGetAveragingType<br>Set Function: RFmxLTE\_SEMSetAveragingType|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in measurements, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxLTE\_SEMGetAmplitudeCorrectionType<br>Set Function: RFmxLTE\_SEMSetAmplitudeCorrectionType|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_SEMGetAllTracesEnabled<br>Set Function: RFmxLTE\_SEMSetAllTracesEnabled|

# **RFMXLTE\_ATTR\_SEM\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the SEM measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_SEMGetNumberOfAnalysisThreads<br>Set Function: RFmxLTE\_SEMSetNumberOfAnalysisThreads|

# SEM Results

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the subblocks. This value includes the power in the inter-carrier gap within a subblock, but it excludes power in the inter-subblock gaps. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxLTE\_SEMGetResultsTotalAggregatedPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Returns the overall measurement status based on the standard mask type that you configure in the SEM Standard Mask Type attribute.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxLTE\_SEMGetResultsMeasurementStatus|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_CENTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the absolute center frequency of the subblock. This value is the center of the subblock integration bandwidth. Integration bandwidth is the span from the left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_SEMGetResultsSubblockCenterFrequency|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth of the subblock. Integration bandwidth is the span from left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_SEMGetResultsSubblockIntegrationBandwidth|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power measured over the integration bandwidth of the subblock. This value is expressed in dBm.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_SEMGetResultsSubblockPower|

# SEM Results Cc

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the frequency bins over the integration bandwidth of the carrier. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_SEMGetResultsComponentCarrierAbsoluteIntegratedPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the frequency bins over the integration bandwidth of the component carrier power relative to its subblock power. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_SEMGetResultsComponentCarrierRelativeIntegratedPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak power in the component carrier. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_SEMGetResultsComponentCarrierAbsolutePeakPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the component carrier. This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_SEMGetResultsComponentCarrierPeakFrequency|

# SEM Results Lower Offset

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Indicates the measurement status based on the spectrum emission limits defined by the standard mask type that you configure in the SEM Standard Mask Type attribute.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM mask.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetMeasurementStatus|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_LOWER\_OFFSET\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_LOWER\_OFFSET\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the lower (negative) offset segment power. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetAbsoluteIntegratedPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power in the lower (negative) offset segment relative to the total aggregated power. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetRelativeIntegratedPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak power in the lower (negative) offset segment. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetAbsolutePeakPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak power in the lower (negative) offset segment relative to the total aggregated power. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetRelativePeakPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the lower (negative) offset segment. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetPeakFrequency|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the margin from the standard-defined absolute limit mask for the lower (negative) offset. Margin is defined as the minimum difference between the limit mask and the spectrum. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetMargin|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power at which the margin occurs in the lower (negative) offset segment. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetMarginAbsolutePower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power at which the margin occurs in the lower (negative) offset segment relative to the total aggregated power. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetMarginRelativePower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the frequency at which the margin occurs in the lower (negative) offset. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsLowerOffsetMarginFrequency|

# SEM Results Upper Offset

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Returns the measurement status based on the user-configured standard measurement limits and the failure criteria specified by Limit Fail Mask for the upper (positive) offset. For intra-band noncontiguous case, the offset segment may be truncated or discarded based on offset overlap rules defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. <br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetMeasurementStatus|
|**Values:**||

|RFMXLTE\_VAL\_SEM\_UPPER\_OFFSET\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_UPPER\_OFFSET\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the upper (positive) offset segment power. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetAbsoluteIntegratedPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power in the upper (positive) offset segment relative to the total aggregated power.<br><br>For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetRelativeIntegratedPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power in the upper (positive) offset segment. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetAbsolutePeakPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak power in the upper (positive) offset segment relative to the total aggregated power. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetRelativePeakPower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the upper (positive) offset segment. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetPeakFrequency|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the margin from the absolute limit mask for the upper (positive) offset. The Margin is defined as the minimum difference between the limit mask and the spectrum. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetMargin|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power at which the margin occurs in the upper (positive) offset segment. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetMarginAbsolutePower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power at which the margin occurs in the upper (positive) offset segment relative to the total aggregated power. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetMarginRelativePower|

# **RFMXLTE\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the frequency at which the margin occurs in the upper (positive) offset. For the intra-band noncontiguous type of carrier aggregation, the offset segment may be truncated or discarded based on the offset overlap rules, as defined in the 3GPP TS 36.521 specification. If the offset segment is truncated, the measurement is performed on the updated offset segment. If the offset segment is discarded, a NaN is returned. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Refer to the LTE Uplink Spectral Emission Mask and LTE Downlink Spectral Emission Mask topics for more information about SEM offsets.<br><br>Get Function: RFmxLTE\_SEMGetResultsUpperOffsetMarginFrequency|

