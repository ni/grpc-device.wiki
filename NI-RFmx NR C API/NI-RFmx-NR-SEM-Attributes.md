# SEM Attributes
  - [**RFMXNR\_ATTR\_SEM\_MEASUREMENT\_ENABLED**](#RFMXNR_ATTR_SEM_MEASUREMENT_ENABLED)
  - [**RFMXNR\_ATTR\_SEM\_UPLINK\_MASK\_TYPE**](#RFMXNR_ATTR_SEM_UPLINK_MASK_TYPE)
  - [**RFMXNR\_ATTR\_SEM\_DOWNLINK\_MASK\_TYPE**](#RFMXNR_ATTR_SEM_DOWNLINK_MASK_TYPE)
  - [**RFMXNR\_ATTR\_SEM\_DELTA\_F\_MAXIMUM**](#RFMXNR_ATTR_SEM_DELTA_F_MAXIMUM)
  - [**RFMXNR\_ATTR\_SEM\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXNR_ATTR_SEM_SUBBLOCK_INTEGRATION_BANDWIDTH)
  - [**RFMXNR\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH**](#RFMXNR_ATTR_SEM_SUBBLOCK_AGGREGATED_CHANNEL_BANDWIDTH)
  - [**Component Carrier**](#sem-component-carrier)
    - [**RFMXNR\_ATTR\_SEM\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXNR_ATTR_SEM_COMPONENT_CARRIER_INTEGRATION_BANDWIDTH)
    - [**RFMXNR\_ATTR\_SEM\_COMPONENT\_CARRIER\_RATED\_OUTPUT\_POWER**](#RFMXNR_ATTR_SEM_COMPONENT_CARRIER_RATED_OUTPUT_POWER)
  - [**Offset**](#offset)
    - [**RFMXNR\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS**](#RFMXNR_ATTR_SEM_NUMBER_OF_OFFSETS)
    - [**RFMXNR\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY**](#RFMXNR_ATTR_SEM_OFFSET_START_FREQUENCY)
    - [**RFMXNR\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY**](#RFMXNR_ATTR_SEM_OFFSET_STOP_FREQUENCY)
    - [**RFMXNR\_ATTR\_SEM\_OFFSET\_SIDEBAND**](#RFMXNR_ATTR_SEM_OFFSET_SIDEBAND)
    - [**RBW Filter**](#rbw-filter)
      - [**RFMXNR\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH**](#RFMXNR_ATTR_SEM_OFFSET_RBW_FILTER_BANDWIDTH)
      - [**RFMXNR\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE**](#RFMXNR_ATTR_SEM_OFFSET_RBW_FILTER_TYPE)
    - [**RFMXNR\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL**](#RFMXNR_ATTR_SEM_OFFSET_BANDWIDTH_INTEGRAL)
    - [**RFMXNR\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK**](#RFMXNR_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK)
    - [**Absolute Limit**](#absolute-limit)
      - [**RFMXNR\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START**](#RFMXNR_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START)
      - [**RFMXNR\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP**](#RFMXNR_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP)
    - [**Relative Limit**](#relative-limit)
      - [**RFMXNR\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START**](#RFMXNR_ATTR_SEM_OFFSET_RELATIVE_LIMIT_START)
      - [**RFMXNR\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_STOP**](#RFMXNR_ATTR_SEM_OFFSET_RELATIVE_LIMIT_STOP)
  - [**Sweep Time**](#sweep-time)
    - [**RFMXNR\_ATTR\_SEM\_SWEEP\_TIME\_AUTO**](#RFMXNR_ATTR_SEM_SWEEP_TIME_AUTO)
    - [**RFMXNR\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL**](#RFMXNR_ATTR_SEM_SWEEP_TIME_INTERVAL)
  - [**Averaging**](#sem-averaging)
    - [**RFMXNR\_ATTR\_SEM\_AVERAGING\_ENABLED**](#RFMXNR_ATTR_SEM_AVERAGING_ENABLED)
    - [**RFMXNR\_ATTR\_SEM\_AVERAGING\_COUNT**](#RFMXNR_ATTR_SEM_AVERAGING_COUNT)
    - [**RFMXNR\_ATTR\_SEM\_AVERAGING\_TYPE**](#RFMXNR_ATTR_SEM_AVERAGING_TYPE)
  - [**FFT**](#fft)
    - [**RFMXNR\_ATTR\_SEM\_FFT\_WINDOW**](#RFMXNR_ATTR_SEM_FFT_WINDOW)
  - [**RFMXNR\_ATTR\_SEM\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXNR_ATTR_SEM_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXNR\_ATTR\_SEM\_ALL\_TRACES\_ENABLED**](#RFMXNR_ATTR_SEM_ALL_TRACES_ENABLED)
  - [**RFMXNR\_ATTR\_SEM\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXNR_ATTR_SEM_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#results)
    - [**RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_TOTAL_AGGREGATED_POWER)
    - [**RFMXNR\_ATTR\_SEM\_RESULTS\_MEASUREMENT\_STATUS**](#RFMXNR_ATTR_SEM_RESULTS_MEASUREMENT_STATUS)
    - [**RFMXNR\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_SUBBLOCK_POWER)
    - [**Component Carrier**](#sem-results-component-carrier)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_COMPONENT_CARRIER_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_INTEGRATED\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_COMPONENT_CARRIER_RELATIVE_INTEGRATED_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_PEAK\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_COMPONENT_CARRIER_ABSOLUTE_PEAK_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_PEAK\_FREQUENCY**](#RFMXNR_ATTR_SEM_RESULTS_COMPONENT_CARRIER_PEAK_FREQUENCY)
    - [**Lower Offset**](#lower-offset)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MEASUREMENT\_STATUS**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_MEASUREMENT_STATUS)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_RELATIVE_INTEGRATED_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_ABSOLUTE_PEAK_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_PEAK\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_RELATIVE_PEAK_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_PEAK\_FREQUENCY**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_PEAK_FREQUENCY)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_ABSOLUTE_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_RELATIVE\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_RELATIVE_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_FREQUENCY**](#RFMXNR_ATTR_SEM_RESULTS_LOWER_OFFSET_MARGIN_FREQUENCY)
    - [**Upper Offset**](#upper-offset)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MEASUREMENT\_STATUS**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_MEASUREMENT_STATUS)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_ABSOLUTE_INTEGRATED_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_RELATIVE_INTEGRATED_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_ABSOLUTE_PEAK_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_PEAK\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_RELATIVE_PEAK_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_PEAK\_FREQUENCY**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_PEAK_FREQUENCY)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_ABSOLUTE_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_RELATIVE\_POWER**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_RELATIVE_POWER)
      - [**RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_FREQUENCY**](#RFMXNR_ATTR_SEM_RESULTS_UPPER_OFFSET_MARGIN_FREQUENCY)
# **RFMXNR\_ATTR\_SEM\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal and result instances. Refer to the Selector String topic for information about the string syntax for named signals and named results.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_SEMGetMeasurementEnabled<br>Set Function: RFmxNR\_SEMSetMeasurementEnabled|

# **RFMXNR\_ATTR\_SEM\_UPLINK\_MASK\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the spectrum emission mask used in the measurement for uplink. You must set the mask type to Custom to configure the custom offset masks. Refer to section 6.5.2 of the 3GPP 38.101 specification for more information about standard-defined mask types.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL.<br><br>Get Function: RFmxNR\_SEMGetUplinkMaskType<br>Set Function: RFmxNR\_SEMSetUplinkMaskType|
|**Values:**||

|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL (0)|The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.2-1 in section 6.5.2 of the 3GPP TS 38.101-1 specification, Table 6.5.2.1-1 and 6.5A.2.1-1 in section 6.5.2 of the 3GPP TS 38.101-2 specification and Table 6.5B.2.1.1-1 in section 6.5B of the 3GPP TS 38.101-3 specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.1.5-1, 6.6.2.1.5-2, 6.6.2.1A.1.5-1, and 6.6.2.1A.1.5-2 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS35 (1)|The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.1-1 in section 6.5.2 of the 3GPP TS 38.101-1 specification and Table 6.5B.2.1.2.1-1 in section 6.5B of the 3GPP TS 38.101-3 specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.5-1 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CUSTOM (2)|You need to configure the RFMXNR\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS, RFMXNR\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY, RFMXNR\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY, RFMXNR\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START, RFMXNR\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP, RFMXNR\_ATTR\_SEM\_OFFSET\_SIDEBAND, RFMXNR\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH, RFMXNR\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE, and RFMXNR\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL attributes for each offset. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS03 (3)|The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.3-1 in section 6.5.2 of the 3GPP TS 38.101-1 specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.1-1 and 6.6.2.2.5.1-2 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS04 (4)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.5.2.3.2-3 in section 6.5.2 of the 3GPP TS 38.101-1 specification. Subcarrier spacing can be configured through RFMXNR\_ATTR\_BANDWIDTH\_PART\_SUBCARRIER\_SPACING attribute. Subcarrier spacing corresponding to first bandwidth part is used for computing mask. Transform precoding can be configured through RFMXNR\_ATTR\_PUSCH\_TRANSFORM\_PRECODING\_ENABLED attribute. Transform precoding corresponding to first bandwidth part is used for computing mask. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.3.2-3 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS06 (5)|The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.5.2.3.4-1 in section 6.5.2 of the 3GPP TS 38.101-1 specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.3-1 and 6.6.2.2.5.3-2 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS21 (6)|The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.3-1 in section 6.5.2 of the 3GPP TS 38.101-1 specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.1-1 and 6.6.2.2.5.1-2 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS27 (7)|The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.8-1 in section 6.5.2 of the 3GPP TS 38.101-1 specification. In case of intra-band contiguous CA consisting of at least one subblock with all NR carriers, for the NR subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.2A.2.3.2.1-1 in section 6.5A.2.3 of the 3GPP TS 38.101-1 specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.3.4-1 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |
|RFMXNR\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS07 (8)|The measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.5.2.3.4-1 in section 6.5.2 of the 3GPP TS 38.101-1 specification. In case of non-contiguous EN-DC consisting of at least one subblock with all E-UTRA carriers, for the E-UTRA subblock, the measurement selects the offset frequencies and limits for the SEM, as defined in Table 6.6.2.2.5.3-1 and Table 6.6.2.2.5.3-2 in section 6.6.2 of the 3GPP TS 36.521-1 specification. |


# **RFMXNR\_ATTR\_SEM\_DOWNLINK\_MASK\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the limits to be used in the measurement for Downlink.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_STANDARD.<br><br>Get Function: RFmxNR\_SEMGetDownlinkMaskType<br>Set Function: RFmxNR\_SEMSetDownlinkMaskType|
|**Values:**||

|RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_STANDARD (0)|Specifies that standard defined limits are applied. For frequency range 1, set the RFMXNR\_ATTR\_GNODEB\_CATEGORY attribute to desired value. Set the RFMXNR\_ATTR\_BAND attribute for selecting limits table within a gNodeB category. For frequency range 2, set the RFMXNR\_ATTR\_BAND attribute for selecting limits table. The measurement selects the offset frequencies and limits for SEM, as defined in Table 6.6.4.2.1-1, Table 6.6.4.2.1-2, Table 6.6.4.2.2.1-1, Table 6.6.4.2.2.1-2, Table 6.6.4.2.2.2-1, Table 6.6.4.2.3-1, Table 6.6.4.2.3-2, and Table 6.6.4.2.4-1 in section 6.6.4 and Table 9.7.4.3.2-1 and Table 9.7.4.3.2-2 in section 9.7.4 of the [3GPP 38.104](https://www.etsi.org/deliver/etsi_ts/138100_138199/138104/15.04.00_60/ts_138104v150400p.pdf) Specification. The offset frequencies in Table 9.7.4.3.2-1 and Table 9.7.4.3.2-2 are relative to the contiguous transmission bandwidth edge. The measurement converts these offset frequencies to make them relative to the subblock edge before applying the masks. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_CUSTOM (2)|Specifies that limits are applied based on user-defined offset segments. |


# **RFMXNR\_ATTR\_SEM\_DELTA\_F\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the stop frequency for 3rd offset segment to be used in the measurement. This attribute is valid only for downlink and when you set the RFMXNR\_ATTR\_SEM\_DOWNLINK\_MASK\_TYPE attribute to RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_STANDARD.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 15 MHz. The minimum value is 9.5 MHz.<br><br>Get Function: RFmxNR\_SEMGetDeltaFMaximum<br>Set Function: RFmxNR\_SEMSetDeltaFMaximum|

# **RFMXNR\_ATTR\_SEM\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth of a subblock. This value is expressed in Hz. Integration bandwidth is the span from the left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_SEMGetSubblockIntegrationBandwidth|

# **RFMXNR\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the aggregated channel bandwidth of a configured subblock. This value is expressed in Hz. The aggregated channel bandwidth is the sum of the subblock integration bandwidth and the guard bands on either side of the subblock integration bandwidth.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_SEMGetSubblockAggregatedChannelBandwidth|

# SEM Component Carrier

# **RFMXNR\_ATTR\_SEM\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth of a component carrier. This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxNR\_SEMGetComponentCarrierIntegrationBandwidth|

# **RFMXNR\_ATTR\_SEM\_COMPONENT\_CARRIER\_RATED\_OUTPUT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the rated output power (Prated, x), which is used only to choose the limit table for medium range base station, RFMXNR\_VAL\_GNODEB\_CATEGORY\_FR2\_CATEGORY\_A and RFMXNR\_VAL\_GNODEB\_CATEGORY\_FR2\_CATEGORY\_B. This value is expressed in dBm.<br><br>In the case of FR1, this control is considered when the RFMXNR\_ATTR\_LINK\_DIRECTION attribute is set to RFMXNR\_VAL\_LINK\_DIRECTION\_DOWNLINK, RFMXNR\_ATTR\_SEM\_DOWNLINK\_MASK\_TYPE attribute to RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_STANDARD, and RFMXNR\_ATTR\_GNODEB\_CATEGORY attribute to RFMXNR\_VAL\_GNODEB\_CATEGORY\_MEDIUM\_RANGE\_BASE\_STATION. For more details please refer to section 6.6.4.2.3 of [3GPP 38.104](https://www.etsi.org/deliver/etsi_ts/138100_138199/138104/15.04.00_60/ts_138104v150400p.pdf) specification. In the case of FR2, this control is considered when the RFMXNR\_ATTR\_LINK\_DIRECTION attribute is set to RFMXNR\_VAL\_LINK\_DIRECTION\_DOWNLINK and RFMXNR\_ATTR\_SEM\_DOWNLINK\_MASK\_TYPE attribute to RFMXNR\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_STANDARD. For more details please refer to section 9.7.4.3 of [3GPP 38.104](https://www.etsi.org/deliver/etsi_ts/138100_138199/138104/15.04.00_60/ts_138104v150400p.pdf) specification.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_SEMGetComponentCarrierRatedOutputPower<br>Set Function: RFmxNR\_SEMSetComponentCarrierRatedOutputPower|

# Offset

# **RFMXNR\_ATTR\_SEM\_NUMBER\_OF\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of SEM offset segments.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_SEMGetNumberOfOffsets<br>Set Function: RFmxNR\_SEMSetNumberOfOffsets|

# **RFMXNR\_ATTR\_SEM\_OFFSET\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the start frequency of an offset segment relative to the RFMXNR\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH edge (single carrier) or RFMXNR\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH edge (multi-carrier). This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_SEMGetOffsetStartFrequency<br>Set Function: RFmxNR\_SEMSetOffsetStartFrequency|

# **RFMXNR\_ATTR\_SEM\_OFFSET\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the stop frequency of an offset segment relative to the RFMXNR\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH edge (single carrier) or RFMXNR\_ATTR\_SEM\_SUBBLOCK\_AGGREGATED\_CHANNEL\_BANDWIDTH edge (multi-carrier). This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxNR\_SEMGetOffsetStopFrequency<br>Set Function: RFmxNR\_SEMSetOffsetStopFrequency|

# **RFMXNR\_ATTR\_SEM\_OFFSET\_SIDEBAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the offset segment is present either on one side or on both sides of a carrier.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH.<br><br>Get Function: RFmxNR\_SEMGetOffsetSideband<br>Set Function: RFmxNR\_SEMSetOffsetSideband|
|**Values:**||

|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment to the left of the leftmost carrier. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures an upper offset segment to the right of the rightmost carrier. |
|RFMXNR\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2)|Configures both the negative and the positive offset segments. |


# RBW Filter

# **RFMXNR\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to sweep the acquired offset segment, when you set the SEM Offset RBW Auto attribute to False. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is 30000 Hz.<br><br>Get Function: RFmxNR\_SEMGetOffsetRBWFilterBandwidth<br>Set Function: RFmxNR\_SEMSetOffsetRBWFilterBandwidth|

# **RFMXNR\_ATTR\_SEM\_OFFSET\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the shape of a digital RBW filter.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxNR\_SEMGetOffsetRBWFilterType<br>Set Function: RFmxNR\_SEMSetOffsetRBWFilterType|
|**Values:**||

|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXNR\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |


# **RFMXNR\_ATTR\_SEM\_OFFSET\_BANDWIDTH\_INTEGRAL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the resolution of a spectrum to compare with the spectral mask limits as an integer multiple of the RBW.<br><br>When you set this attribute to a value greater than 1, the measurement acquires the spectrum with a narrow resolution and then processes it digitally to get a wider resolution that is equal to the product of a bandwidth integral and a RBW.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_SEMGetOffsetBandwidthIntegral<br>Set Function: RFmxNR\_SEMSetOffsetBandwidthIntegral|

# **RFMXNR\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the criteria to determine the measurement fail status.<br><br><br><br>The default value is RFMXNR\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABSOLUTE.<br><br>Get Function: RFmxNR\_SEMGetOffsetLimitFailMask<br>Set Function: RFmxNR\_SEMSetOffsetLimitFailMask|
|**Values:**||

|RFMXNR\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABS\_AND\_REL (0)|Specifies that the measurement fails if the power in the segment exceeds both the absolute and relative masks. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABS\_OR\_REL (1)|Specifies that the measurement fails if the power in the segment exceeds either the absolute or relative mask. |
|RFMXNR\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_ABSOLUTE (2)|Specifies that the measurement fails if the power in the segment exceeds the absolute mask. |
|RFMXNR\_VAL\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK\_RELATIVE (3)|Specifies that the measurement fails if the power in the segment exceeds the relative mask. |


# Absolute Limit

# **RFMXNR\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_START**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the absolute power limit corresponding to the beginning of an offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is -21.<br><br>Get Function: RFmxNR\_SEMGetOffsetAbsoluteLimitStart<br>Set Function: RFmxNR\_SEMSetOffsetAbsoluteLimitStart|

# **RFMXNR\_ATTR\_SEM\_OFFSET\_ABSOLUTE\_LIMIT\_STOP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the absolute power limit corresponding to the end of an offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is -21.<br><br>Get Function: RFmxNR\_SEMGetOffsetAbsoluteLimitStop<br>Set Function: RFmxNR\_SEMSetOffsetAbsoluteLimitStop|

# Relative Limit

# **RFMXNR\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_START**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the relative power limit corresponding to the beginning of the offset segment. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is -53.<br><br>Get Function: RFmxNR\_SEMGetOffsetRelativeLimitStart<br>Set Function: RFmxNR\_SEMSetOffsetRelativeLimitStart|

# **RFMXNR\_ATTR\_SEM\_OFFSET\_RELATIVE\_LIMIT\_STOP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the relative power limit corresponding to the end of the offset segment. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to configure or read this attribute.<br><br>The default value is -60.<br><br>Get Function: RFmxNR\_SEMGetOffsetRelativeLimitStop<br>Set Function: RFmxNR\_SEMSetOffsetRelativeLimitStop|

# Sweep Time

# **RFMXNR\_ATTR\_SEM\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement sets the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxNR\_SEMGetSweepTimeAuto<br>Set Function: RFmxNR\_SEMSetSweepTimeAuto|
|**Values:**||

|RFMXNR\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXNR\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement uses a sweep time of 1 ms. |


# **RFMXNR\_ATTR\_SEM\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXNR\_ATTR\_SEM\_SWEEP\_TIME\_AUTO attribute to RFMXNR\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxNR\_SEMGetSweepTimeInterval<br>Set Function: RFmxNR\_SEMSetSweepTimeInterval|

# SEM Averaging

# **RFMXNR\_ATTR\_SEM\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_SEMGetAveragingEnabled<br>Set Function: RFmxNR\_SEMSetAveragingEnabled|
|**Values:**||

|RFMXNR\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE (1)|The SEM measurement uses the value of the RFMXNR\_ATTR\_SEM\_AVERAGING\_COUNT attribute as the number of acquisitions over which the SEM measurement is averaged. |


# **RFMXNR\_ATTR\_SEM\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXNR\_ATTR\_SEM\_AVERAGING\_ENABLED attribute to RFMXNR\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_SEMGetAveragingCount<br>Set Function: RFmxNR\_SEMSetAveragingCount|

# **RFMXNR\_ATTR\_SEM\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxNR\_SEMGetAveragingType<br>Set Function: RFmxNR\_SEMSetAveragingType|
|**Values:**||

|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXNR\_VAL\_SEM\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |


# FFT

# **RFMXNR\_ATTR\_SEM\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to be used to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxNR\_SEMGetFFTWindow<br>Set Function: RFmxNR\_SEMSetFFTWindow|
|**Values:**||

|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_NONE (0)|No spectral leakage. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_FLAT\_TOP (1)|Spectral leakage is reduced using flat top window type. |
|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_HANNING (2)|Spectral leakage is reduced using Hanning window type. |
|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_HAMMING (3)|Spectral leakage is reduced using Hamming window type. |
|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_GAUSSIAN (4)|Spectral leakage is reduced using Gaussian window type. |
|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_BLACKMAN (5)|Spectral leakage is reduced using Blackman window type. |
|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Spectral leakage is reduced using Blackman-Harris window type. |
|RFMXNR\_VAL\_SEM\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Spectral leakage is reduced using Kaiser-Bessel window type. |


# **RFMXNR\_ATTR\_SEM\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in measurements, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxNR\_SEMGetAmplitudeCorrectionType<br>Set Function: RFmxNR\_SEMSetAmplitudeCorrectionType|
|**Values:**||

|RFMXNR\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |


# **RFMXNR\_ATTR\_SEM\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_SEMGetAllTracesEnabled<br>Set Function: RFmxNR\_SEMSetAllTracesEnabled|

# **RFMXNR\_ATTR\_SEM\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the SEM measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_SEMGetNumberOfAnalysisThreads<br>Set Function: RFmxNR\_SEMSetNumberOfAnalysisThreads|

# Results

# **RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the subblocks. This value includes the power in the inter-carrier gap within a subblock, but it excludes power in the inter-subblock gaps. This value is expressed in dBm.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxNR\_SEMGetResultsTotalAggregatedPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeI32|
|**Description:**|Returns the overall measurement status based on the standard mask type that you configure in the RFMXNR\_ATTR\_SEM\_UPLINK\_MASK\_TYPE attribute.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxNR\_SEMGetResultsMeasurementStatus|
|**Values:**||

|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |


# **RFMXNR\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power measured over the RFMXNR\_ATTR\_SEM\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH attribute. This value is expressed in dBm.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsSubblockPower|

# SEM Results Component Carrier

# **RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power measured over the RFMXNR\_ATTR\_SEM\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsComponentCarrierAbsoluteIntegratedPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the component carrier power relative to RFMXNR\_ATTR\_SEM\_RESULTS\_SUBBLOCK\_POWER. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsComponentCarrierRelativeIntegratedPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the peak power in the component carrier. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsComponentCarrierAbsolutePeakPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_COMPONENT\_CARRIER\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the frequency at which peak power occurs in the component carrier. This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsComponentCarrierPeakFrequency|

# Lower Offset

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeI32|
|**Description:**|Returns the measurement status based on the spectrum emission limits defined by the standard mask type that you configure in the RFMXNR\_ATTR\_SEM\_UPLINK\_MASK\_TYPE attribute.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetMeasurementStatus|
|**Values:**||

|RFMXNR\_VAL\_SEM\_LOWER\_OFFSET\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_LOWER\_OFFSET\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |


# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the lower (negative) offset segment power. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetAbsoluteIntegratedPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power in the lower (negative) offset segment relative to RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER attribute. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetRelativeIntegratedPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the peak power in the lower (negative) offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetAbsolutePeakPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the peak power in the lower (negative) offset segment relative to RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER attribute. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetRelativePeakPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the lower (negative) offset segment. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetPeakFrequency|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the margin from the absolute limit mask for lower (negative) offset. Margin is defined as the minimum difference between the spectrum and the limit mask. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetMargin|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power at which the Margin occurs in the lower (negative) offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetMarginAbsolutePower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power at which the Margin occurs in the lower (negative) offset segment relative to RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER attribute. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetMarginRelativePower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_LOWER\_OFFSET\_MARGIN\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the frequency at which the Margin occurs in the lower (negative) offset. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsLowerOffsetMarginFrequency|

# Upper Offset

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeI32|
|**Description:**|Returns the measurement status based on the user-configured standard measurement limits. Spectrum emission limits can be defined by setting RFMXNR\_ATTR\_SEM\_UPLINK\_MASK\_TYPE attribute.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetMeasurementStatus|
|**Values:**||

|RFMXNR\_VAL\_SEM\_UPPER\_OFFSET\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXNR\_VAL\_SEM\_UPPER\_OFFSET\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |


# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the upper (positive) offset segment power. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetAbsoluteIntegratedPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_INTEGRATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power in the upper (positive) offset segment relative to RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER attribute. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the selector string to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetRelativeIntegratedPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the peak power in the upper (positive) offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetAbsolutePeakPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_PEAK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the peak power in the upper (positive) offset segment relative to RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER attribute. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetRelativePeakPower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the frequency at which the peak power occurs in the upper (positive)offset segment. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetPeakFrequency|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the margin from the absolute limit mask for upper (positive) offset. Margin is defined as the minimum difference between the spectrum and the limit mask. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetMargin|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power at which the Margin occurs in the upper (positive) offset segment. This value is expressed in dBm.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetMarginAbsolutePower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power at which the Margin occurs in the upper (positive) offset segment relative to RFMXNR\_ATTR\_SEM\_RESULTS\_TOTAL\_AGGREGATED\_POWER attribute. This value is expressed in dB.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetMarginRelativePower|

# **RFMXNR\_ATTR\_SEM\_RESULTS\_UPPER\_OFFSET\_MARGIN\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the frequency at which the Margin occurs in the upper (positive) offset. This value is expressed in Hz.<br><br>Use 'offset(k)' or 'subblock(n)' or 'subblock(n)/offset(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_SEMGetResultsUpperOffsetMarginFrequency|
